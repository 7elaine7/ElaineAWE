# AWE 引擎详细设计：空框架 + Playbook 注入 + 外部依赖

> 核心前提：**空引擎是一套没有策略的通用机制——模块都在，但空转；Playbook 是往这些空槽里填策略。**
> 版本：v2.4（2026-11-25 定稿）。以下为当前定稿状态，机制取舍的理由随文给出。

---

## 一、Playbook 盒子装什么（静态 YAML，人类定义）

### 1. 治理策略
| 项 | 作用 |
|---|---|
| L1-L4 分级 | 分级策略与审批通道（具体定级机制见第六节） |
| 验证机制 | 独立测试 / 冷启动 Review / Eval 门禁 |
| 熔断策略 | 迭代轮数、超时、成本上限、改动量阈值 |
| 异常处理 | 各类失败的处理路径与升级规则 |

### 2. 流转定义
| 项 | 作用 |
|---|---|
| 节点序列 | 一条 flow 有哪些节点、什么顺序（MVP 仅线性） |
| 事件映射表 | 事件类型 → 触发哪条 flow（如 story_created → refine_flow） |
| 状态转换 | 哪些 StepEvent 允许触发哪些状态迁移 |
| input_scope | 每个节点能读哪些数据（物理隔离的依据） |

**flow / task / step 三者的关系（11-25 定稿）**：

- **一条 flow 的一次实例化 = 一个 task**。flow 是 Playbook 里的静态定义，由"事件→流程映射表"触发（如 `story_created → refine_flow`）；Router 查表确定 flow，Validator 校验后物化成 task（分配全局唯一 `task_id`）。flow 是模板，task 是运行时的一条记录。
- **一个节点 = 一个 step**。节点序列定义在 Playbook（MVP 仅线性），worker 干完一个节点写一条 `step_completed`，状态机数这个事件的个数对照节点总数；taskstore 的 `step` 字段就是从 log 数出来的进度。节点数 = step 数。
- **执行按节点边界走，但不保证一口气线性走完**——三类情况会打断序列，且全部是人/引擎侧触发，不是模型自决：
  1. **挂起切段**：L3/L4 审批、追问、出境拦截时 worker 销毁、task 进 Suspended，序列冻结；人批/答完新 worker 从 checkpoint 续，接着走原节点——序列没变，执行被切成两截（中间可能隔几天）。
  2. **回退/跳转**：Playbook 可定义"验证不过回实现节点""执行发现歧义回 Discussion Task"，是人预写在流转规则里的偏离，不是模型临时改流程。MVP 仅线性，但架构留口。
  3. **依赖解锁、多 task 交错**：A task 完成写 StepEvent → 状态机发现 B 的依赖满足 → B 写 Ready → Scheduler 派 B。全局看多个 task 的节点交错推进，每个 task 内部仍有序。
- **节点内部才是模型自主区**：读哪些资料、调几次工具、要不要追问，模型自己定；但**节点边界是硬约束**——何时算完成（写 `step_completed`）、能否进下一个节点、写入过不过闸，全由引擎按 Playbook 判，模型说了不算。这是"人定义步骤、引擎推进、模型不决定流程"这条宪法在 flow 层的落地。

### 3. 边界约束
| 项 | 作用 |
|---|---|
| scope 白名单 | 节点允许改动的文件/路径范围 |
| 权限阈值 | L1-L4 判定的具体条件 |
| Gate 条件 | 什么算"通过"（客观可判，不靠模型自述） |
| readiness 判定规则 | Inquiry 推进只看模型自报的 `readiness` 三值（探索/确认/冻结），引擎按写死的规则表分流；`confidence` 只是辅助字段（帮人判断、附缺口），不推进流程。规则表按任务类型可配 |

### 4. 资产引用
| 项 | 作用 |
|---|---|
| Skill 引用 | 该节点加载哪个 Skill（how） |
| Model 策略 | 该节点用哪个模型/参数（强模型规划、廉价模型执行） |
| 回退策略 | git 回退的范围与触发条件 |
| 人机接口 | 挂起时走哪个审批/追问通道 |

### 5. Skill 资产库（独立于 Playbook，静态资源，按需加载）
Prompt 模板 / 黄金范例 / 检查清单 / 方法论。

**你列举之外必须补的**：事件映射表、状态转换、置信度阈值、Model 策略、回退策略、人机接口——缺这些引擎没有东西可填。

---

## 二、空引擎分层框架（类 OS 内核）

### 默认行为（关键设计）
**空转时默认最保守**：Interceptor 无分级则默认拦、Router 无映射表则不路由、Validator 无规则则拒绝、Breaker 无阈值则不熔断。  
这个"失败即安全"的默认，是它能当通用底座的前提——配错了不会乱跑，只会停住。

### 内核六大件：口语化命名 + OS 类比

| 模块（代码名） | 大白话叫法 | 它到底干嘛 | ≈ 操作系统的哪块 |
|---|---|---|---|
| Router | **派单员** | 这个事件该走哪条流程 | 中断分派 / 系统调用表 |
| TaskSpecValidator | **证件检查** | 这张任务单合不合法、有没有越权（一次性，建任务时查） | 系统调用的参数校验 |
| State Machine | **进度本** | 每个任务走到第几步，合法事件才翻页 | 进程状态（就绪/运行/阻塞） |
| Scheduler | **调度员** | 从"该干了"的队列挑一个给空闲工人 | 就绪队列 + 进程调度 |
| Permission Interceptor | **统一决策漏斗** | 三类请求都过这道门：读→scope 授权 / 写→L1-L4 分级 / 熔断→处置；高危扣下 | 系统调用门 + 权限检查（不是只会定级） |
| Circuit Breaker Monitor | **看门狗** | 烧太多钱/反复失败就拉闸交人 | Watchdog 定时器 |

**Validator vs Interceptor 的区别**（最易混）：  
- Validator 查"这个**任务提案**合不合法"——一次性，建任务时查（像入职审查）；
- Interceptor 查"这个**具体动作**能不能做"——每次 ToolCall 都查（像每道门的门禁刷卡）。
- 前者防"坏任务进来"，后者防"好任务在执行中做坏事"，缺一不可。

### OS 类比到什么程度（诚实边界）

| OS 里的东西 | AWE 有没有 | 说明 |
|---|---|---|
| 就绪队列 / 工作队列 / 等待队列 | **有** | 物理上就是 Go 的 `chan Task`（带缓冲管道） |
| 阻塞 / 唤醒 | **有** | 挂起时 goroutine 退出，审批回来重新拉起 = sleep/wakeup |
| 进程状态机 | **有** | Pending/Ready/Running/Suspended/Terminated |
| 权限门 / 系统调用 | **有** | Interceptor |
| Watchdog | **有** | Circuit Breaker |
| **抢占式调度（时钟中断强制切换）** | **没有** | 只有协作式让出：工人自己跑到闸门才停。大模型调用无法像进程那样被硬切走；强中断只能靠超时 context + 事后幂等重放 |

### 完整分层表

**分层判据（11-23 定死）**：一层该装什么，看它的依赖来自哪一侧。

- **Kernel = 引擎自身的纯机制**：纯 Go 硬编码、不调模型、不碰外部世界，只读写自己的存储。派单、校验、状态推进、调度、闸门、看门狗都在这里。它是神经中枢——确定性、可预测、无判断力。
- **Harness = 一切外来的东西**：模型、工具、人、外部存储，凡带外部依赖或不确定性的都是外来的，全归这层。三个 store 虽是引擎的记忆，但涉及落地（现在是本地文件，以后可能是外部数据库），按"外来产物"也留在这层。它是引擎和外界的界面。
- **Worker Pool = 独立的执行体层**：承载外部智能的一次性协程，带模型、可不确定、干完就退。它是手脚，既不进 Kernel（它不是机制），也不并入 Harness（它是执行体，不是界面）——保持独立一层。

| 层 | 模块 | 空转职责 | 设计目的 |
|---|---|---|---|
| 入口 | Event Gateway | 验签 / 去重 / 原始动作规范化为标准事件 | 统一入口，隔离外部系统差异 |
| Kernel | Router（派单员） | 事件 → TaskSeed（空表不路由） | 确定性派单，无模型判断 |
| Kernel | Validator（证件检查） | Schema + 权限校验（空规则拒绝） | 任务合法性兜底闸门 |
| Kernel | State Machine（进度本） | 消费 StepEvent 推进（空定义不迁移） | 状态推进的唯一执行者 |
| Kernel | Scheduler（调度员） | 读 Ready 投递 Channel，不改状态 | 解耦"决定谁跑"与"跑" |
| Kernel | Interceptor（统一漏斗） | 三类请求统一过闸：读授权 / 写分级 / 熔断处置（空规则默认拦） | 外来请求的唯一决策出口，不只管副作用 |
| Kernel | watchdog（看门狗） | 定时轮询 log 数系统指标（空阈值不熔断） | 系统级监测，留在 Kernel——引擎自身的健康，纯机制 |
| Worker Pool | Orchestrator / Intake | 讨论 / 追问 / 拆解 / 出提案 | 把模糊需求逼成精确规格 |
| Worker Pool | Execution | 冻结 Spec 下执行，工具过闸 | 唯一含大模型处，无流程决定权 |
| Worker Pool | **Policy Worker** | 干活途中给 Interceptor 定级（死规则→大模型）；异常后判熔断处置（死规则→大模型）。**只给判断，说了不算** | 把"判级"这类软判断集中，死规则能解决就不调大模型 |
| Harness | Model Gateway | 模型调用路由 | 对接模型——屏蔽模型差异，支持本地/云端 |
| Harness | Tool Adapter | 真实操作执行 | 对接工具——所有外部调用的集中出口 |
| Harness | **InteractionGateway**（交互管理层） | 建单 / 通知 / 销账——常驻协程监听状态机信号，读 log 拿判决结果、写 PendingInteractionStore、通知人、人答后销账 | 对接人——与 Model Gateway 同等地位，Harness 里的第三个对外界面 |
| Harness | **Model Monitor**（模型监测） | 随模型默认启用，读 log 里的模型产出序列判有无进展，写 `progress_stalled`（只报数、不带判决） | 对接外来模型的行为——随模型走，是 Model Gateway 之外的东西；内部算法可插拔 |
| Harness | EventLog | 只追加真相源 | 事件溯源，恢复依据（外来落地产物） |
| Harness | TaskStore | 状态投影 | 可查询的当前状态（外来落地产物） |
| Harness | PendingInteractionStore | 审批单 / 追问单 / 熔断处置单 | 挂起点的外部化，InteractionGateway 维护的表 |

---

## 三、Playbook 注入后每个模块变成什么（大白话版）

| 你在剧本里写了什么 | 引擎里那个部件因此会怎么干 |
|---|---|
| "来了新需求就走细化流程"（事件映射表） | 派单员不再发呆，照表见什么事件派什么活 |
| "先需求→实现→测试→验证"（节点序列 + 状态转换） | 进度本活了、调度员有事干：做完一步才翻页，才放下一步进队列 |
| "删库要开会，改名随便改"（分级 + 权限阈值） | 保安知道该拦谁了：L4 扣下、存档、等人批 |
| "测试只看需求，不看代码"（input_scope + 白名单） | 打包任务时直接把代码删掉，工人想看也没给 |
| "测试用独立的人，冷启动审"（验证机制 + Skill） | 工人按指定方法干活，换新人从头看，切断互相包庇 |
| "改 3 轮还不行就停，没把握就问人"（熔断 + 置信度） | 看门狗到点拉闸；Orchestrator 低置信度时反问人 |

**结论**：同一套空引擎，填不同 Playbook → 变成完全不同的业务系统。这就是"底座 + 剧本"的真正含义。

---

## 四、底层外部依赖

| 内部模块 | 外部系统 | 你的实际配置 |
|---|---|---|
| Event Gateway | 事件源 | GitHub Webhook / 定时器 / 审批回调 / Issue 变更 |
| Model Gateway | 模型 API | DeepSeek 付费（网页端常限额）、硅基流动免费额度、本地模型（OpenAI 兼容接口） |
| Tool Adapter | 执行环境 | git / 文件系统 / Shell / CI 测试 / HTTP API |
| Store 三件套 | 数据库 | MVP：SQLite 单文件；后期：PostgreSQL / Kafka |
| 人机接口 | 通道 | MVP：终端交互；后期：审批 UI / 飞书 / 钉钉 |

**红线**：所有外部调用只能经 Tool Adapter + Interceptor，Worker 不得直连。

**出站 / 入站是对立的两条路（11-21 钉死，别混）**：

| 方向 | 链路 | 谁触发 | 状态机参与? |
|---|---|---|---|
| **出站**（系统→外部工具） | Worker → Interceptor（ToolCall）→ 放行 → **Tool Adapter** → 外部 API（git/CI/HTTP） | Worker 执行循环里的同步一步 | **不参与**——任务仍是 Running，状态机只在迁移时动 |
| **入站**（外部→系统） | 外部回调（CI 完成 / 人批准 / webhook）→ **Event Gateway 外部口** → Router → 状态机 | 外部系统主动回调 | **参与**——读事件、查迁移表、改 state |

- **Worker 绝不直接调外部 API**——它只输出结构化指令，真正执行外部调用的是 Harness 层的 Tool Adapter。
- **出站必写 log（两笔）**：Interceptor 写 `tool_approved`（含 decision_source、幂等键）；Tool Adapter 执行完写 `tool_executed`（含结果、幂等键）。这是"自动放行可追溯"的落点，也是幂等的依据——恢复后遇同幂等键直接返回上次结果，不重复执行。
- **两组靠幂等键对上**：出站请求带幂等键，入站回调也带同一个键，系统据此知道"这个回调对应哪次调用"。
- 澄清疑问："外部事件怎么知道要干啥"——派活是出站（Tool Adapter 直接调，不经状态机）；回报是入站（Gateway 接，状态机推进）。不是一回事。

---

## 五、各模块实现要点（Go 机制 + 解决什么问题）

**统一答案：AWE 里所有的"队列"物理上就是 Go 的 `chan`（带缓冲管道，一端放一端取，自带并发安全）。** 为什么叫 channel 不叫 queue——Go 里这个内置类型就叫 channel，既当队列也当 goroutine 间通信。

| 队列 | 物理实现 | 谁放 / 谁取 |
|---|---|---|
| 待派单 | `chan Event` | Gateway 放 → Router 取 |
| 就绪 | `chan Task` | 派单员/进度本放 → 调度员取 |
| 执行 | `chan Task` | 调度员放 → 空闲工人取 |
| 等待（挂起） | SQLite 表 + 时间戳 | 保安放 → 回调唤醒 |

- **派单员**：一张 `map[事件类型]流程名`，查表派单，纯字典、无逻辑。
- **证件检查**：JSON Schema 校验 + scope 白名单比对。不合法就写一条"拒绝"事件进账本，任务不往下走。
- **进度本**：`map[任务ID]当前状态` + 迁移表（什么状态收到什么事件能变成什么）。每次迁移写一条账本事件。
- **调度员**：for-select 循环，从就绪 channel 取任务，看有没有空闲工人（带缓冲 channel 当"工位令牌"），有就投出去。**只搬砖，不改状态**。
- **保安（最难）**：所有 ToolCall 强制走同一个函数。查 risk_level：命中规则按级处理；判 L3/L4 就找人批（L4 另加会签），走四件事——① 状态序列化 JSON 存 SQLite；② 生成审批单；③ 给当前 goroutine 的 context 发取消信号让它主动 return（零消耗）；④ 返回"挂起"，绝不执行工具。恢复时：新 goroutine → 读快照 → 账本重放 → 带幂等键续跑。**难点是幂等键**：每个工具调用带"任务ID+步骤序号"算出的键，Tool Adapter 记住执行过的键，恢复后遇到同键直接返回上次结果，不重复做。
- **工人**：goroutine 循环从执行队列领任务，按节点引用的 Skill 拼 prompt，调 Model Gateway，结果写回 StepEvent。**全程不知道"下一步是什么"**。
- **账本**：SQLite 一张表，只有 INSERT，没有 UPDATE/DELETE，每条事件带序号。恢复时按顺序 SELECT 重放。
- **看门狗**：后台 goroutine **定时轮询**（不是事件订阅——它要抓的"停滞"恰恰是"没事件"），读 log 数指标（频率/时间戳/token），越界写 `anomaly_detected`（**只带指标数字，不带判决、不打包进 snapshot、不过闸**）。它只报数、不判案、不停 worker、不改状态。判决**统一走 Interceptor 漏斗**（状态机把异常转成处置动作过闸 → 死规则 → Policy Worker 出意见 → Interceptor 收口写 log，详见 9.7）；可自愈的走回滚/重试/降级、不挂起。**无 Diagnosing 态、无熔断专属诊断流程。**
- **input_scope = 能力令牌（11-24 定稿，预算字段已移除）**：worker 构造时由 Interceptor 按 Playbook 签发一张令牌：`{可读白名单, 只读}`，生命周期跟 worker、销毁即失效。**令牌不含预算**——预算/token 是 task 级运行时量，由 Model Monitor 按 task_id 累计监控（见 11.1），不绑在一次性 worker 上。**范围内反复读只做轻校验**（在不在白名单里），不重复定级、不写 decision_made、不找人；只有两种拦截：① 请求的资源超出白名单（scope 变了）→ 拒绝或重新申请；② 带了写操作 → 不在只读令牌范围内，走完整 L1-L4 分级。预算超顶归 Model Monitor 预警、死循环归它强停，都不进令牌（见 11.1 两种信号表）。这是读授权的"一次授权、范围内反复用、越界才拦"（业界叫 capability grant）。**不在 prompt 里写"请不要看"**——越权资源在授权层就拒绝，物理上不进上下文。read 工具的授权在 Interceptor 判定、Tool Adapter 按授权范围执行；"读不过闸"的旧说法作废。

**实现重心**：最难的不是一个队列也不是状态机，是保安那块的"挂起-快照-重放-幂等"闭环。这条通了引擎就活了，不通其他都是空架子。

---

## 六、风险分级机制（以 L1-L4 为例）

> 分级的具体档位是 Playbook 策略，本节以四档为例说明机制。定级不能只查工具名（覆盖不了语义），也不能每条都压给人（审批疲劳）；引擎只消费结构化的"级别 + 要不要挂起"。

### 6.1 核心矛盾与解法

- **矛盾**：初衷是"AI 判断、人只拍板"（因为人判断跟不上 AI 产出速度且会倦怠）；但"让 AI 输出 Level、Interceptor 照单全收"会让闸门变成"听 AI 指挥的保安"——同一操作昨天 L2 今天 L4，软约束灾难。
- **解法**：**把"判断"拆成两类**——
  - **判断一：这事该不该做 / 算几级** → 高频，**AI 做**（按策略判级），人做跟不上；
  - **判断二：这个例外要不要成为规则** → 低频，**人做**，一次性的。
- 人的判断从"每次执行"挪到"定策略"，AI 在策略内天天判级。**这才是"AI 判断、人只拍板"的正确落点**：人拍的是"该不该建这条规则"和"不可逆动作放不放行"，不是"这个操作算几级"。

### 6.2 四级定义（示例配置，可改）（示例配置，可改）

下面是一套**示例分级定义**（业务可改），它比"按可逆性一刀切"更贴近实际治理——**L3 是价值判断、方向原则，虽可逆也该人拍**，这正是纯可逆性分类解释不了的地方。

| 级别 | 含义 | 处理方式 |
|---|---|---|
| **L1** | 有先例、可回滚 | **AI 自动执行**，无需找人 |
| **L2** | 中等风险 | **AI 拍 + 人抽查**——AI 执行，人事后抽查账本，不逐次拦 |
| **L3** | 价值判断、方向原则 | **人拍**——挂起审批，等人定夺 |
| **L4** | 不可逆、影响面大 | **人 + 会签**——单人隔日冷静期审批，或冷启动二次确认 |

**谁要人批**：在这套配置下，后两档都要人批、都走挂起审批通道；区别在最高档多一层会签/冷静期（针对不可逆、影响面大的操作）。前两档不找人——低档直接干，中档干了之后抽查。人的注意力花在高档上，因为那几类才真正需要人的判断。

**分级可配置**：档位数量、各档含义与处理方式是**业务策略，写在 Playbook 里可按需求调整**——不是引擎机制的一部分。引擎只认"判出来的级别 + 要不要挂起"这个结构化结果。换一套分级（哪怕不是四档），改 Playbook 即可，Kernel 代码不动；没有分级需求的 flow 根本不走这套漏斗。

> "按可逆性一刀切、只有最高档人批"解释不了价值判断类操作，故本示例把可逆性与价值判断两个维度分开。别的 flow 可以选别的分法。

### 6.3 分层漏斗（谁判级、怎么收敛）

> 漏斗的三级结构（死规则 → Policy → 人兜底）是**写死的机制**；下面出现的 L3/L4 等档位名只是当前示例配置里的"需要人批的档"，换成别的分级定义，这一步照走，只是"哪几档要人批"换一组值。

1. **死规则兜底（Hard Rules）**：配置在 **Interceptor**，优先级最高，命中即定级，**AI 根本不被调用**。例如"调删库 API 一律最高档""碰生产配置一律禁"。死规则的具体条目是 Playbook 策略（红线部分宪法级不可配）；机制上死规则命中处 AI 不参与，不存在"AI 和死规则打架"。
2. **AI 评估灰色地带**：死规则没覆盖的模糊操作，Interceptor 转给 **Policy Worker**；Policy Worker 调大模型输出**建议等级 + 理由 + 给人的摘要**（选项+依据+风险，降低人的认知负担），但**只返回判断、不写 log、不执行**。
3. **人在"需要人批的档"出现**：弹到这类档位（示例中是 L3/L4）→ 挂起审批；人确认的那一刻顺手决定"仅本次"还是"这一类"。最高档另加会签（隔日冷静期/二次确认）。哪几档算"需要人批"由 Playbook 定。
4. **规则沉淀（Rule Persistence）**：人确认的决策写回规则表，存**结构化操作签名**（如 `{tool: delete_file, scope: tmp/} = L2`），不是自然语言原文。
5. **下次查表免检**：同类操作直接命中，不再调 AI，且绝对确定。

**确定性化闸门**：AI 建议 → （死规则兜底 / 人确认 / 默认保守）→ **Interceptor 收口执行**。**AI 评估不能直接等于拦截决策**——`destructiveHint` 这类标记只能升级、不能降级风险（"只读标记不能把级别调低"）。

### 6.3.1 分级结果由谁写 log（11-21 定稿）

一次分级判断的完整数据通路，三个角色严格分工：

> Worker 发 ToolCall → **Interceptor** 查死规则 → 未命中转 **Policy Worker** → Policy Worker 调大模型（`Policy Worker → Model Gateway → 模型 → 原路回 Policy Worker`）拿到建议等级 → **把判断结果返回给 Interceptor** → **Interceptor 统一收口**：写 log + 执行放行或挂起。

| 角色 | 写不写分级 log | 职责 |
|---|---|---|
| Model Gateway | **不写** | 只选模型后端 + 转发请求/响应。（成本/token 记账是另一回事，走 metric，不是分级事件） |
| Policy Worker | **不写** | 只负责"调大模型做判断"，把建议等级/理由**返回**给 Interceptor |
| **Permission Interceptor** | **统一写** | 拿到最终等级（死规则命中 or Policy 返回）后，写一条 log（放行或拦截事件，含 `decision_source=hard_rule\|policy`、`reason`、幂等键），再执行放行 or 通知 Worker 挂起 |

**为什么由 Interceptor 统一写**：不管 L1/L2 直接放行、还是 L3/L4 走人，都是"判断完的过筛事件"，出口只有一个——Interceptor 是所有副作用的唯一闸门，判断结果在它这里收口最自然。这样 log 里一次判断只有一条事件（不是 Policy 一条 + Interceptor 一条），状态机读增量时不会被重复判断淹没，可追溯链也最清晰（谁放行、凭什么、依据死规则还是模型建议，一条事件看全）。

**和熔断判决的关系（11-22 统一后）**：熔断**也走 Interceptor 这同一个漏斗**——只是输入不同：安检的输入是 Worker 的 ToolCall，熔断的输入是状态机从 `anomaly_detected` 转出的处置动作（`rollback`/`retry`/`degrade`/`escalate`）。所以熔断同样由 **Interceptor 统一收口写 log**（`decision_made`，含 `disposition`），Policy Worker 同样只给意见不写 log。判断者不写、执行者写——安检和熔断的执行者现在**都是 Interceptor**。（旧版"熔断由状态机收口、没有 ToolCall 过闸"的说法已作废，见 9.7。）

**L3/L4 挂起时 log 里是两条事件、不是一条（11-21 补，11-24 改为 L3/L4）**：Interceptor 命中 L3 或 L4 写 `decision_made(level=L3|L4)`（审批/挂起触发事件），Worker 收到 blocked 决定后另写 `checkpoint_saved`（带 AI 上下文）。状态机读这两条，才写出完整的 `state=Suspended` + `snapshot` 字段。**审批事件归 Interceptor、现场事件归 Worker**——只有 Worker 手里有推理上下文，Interceptor 打包不了。

**审批单的数据契约（写死，与"分几级"无关）**：`decision_made` 必须带被拦 ToolCall 的内容——凡是需要人批的档位不放行（示例中是 L3/L4），因而不会有 `tool_approved`/`tool_executed`；Worker 收到 blocked 后立即打包现场、销毁，被拦的那次 ToolCall 只存在于它的内存里。所以 `decision_made` 的 payload 除了判决字段（`level`、要不要挂起、`decision_source`、`reason`、幂等键），**还要带上被拦工具的内容**：`tool_name`、`params`、目标资源、幂等键。Interceptor 过闸时手里就有完整 ToolCall，写决策时顺手带上，零额外成本。**它是审批单的唯一数据源**——InteractionGateway 拿 id 读这一条，就同时得到"审什么"（工具内容）和"为什么审"（reason / level），不用再关联别的事件，也不新增独立 tool_call log。

**checkpoint 不当审批数据源**：`context_checkpoint` 是 Worker 打包的 AI 推理上下文，非结构化、体积大，职责单一——给新 Worker 恢复思路用。人判断批不批要看的是结构化的工具名和参数，不是 AI 的内心独白。审批单里放 `context_ref` 指向它即可，不把内容摊开给人看。

**停 worker 的信号来自谁（别和熔断混）**：L3/L4 审批时 Worker **同步阻塞在 Interceptor 的 ToolCall 上**，信号是 Interceptor 同步返回的 `blocked` + cancel context（返回值即信号，不绕状态机）；熔断/人工强杀时 Worker 在自由循环、不在任何闸门栈上，才由**状态机**读 log 后发取消信号。两者都是 Worker 自己在安全点 return（Go 不能强杀），差别只在信号走同步返回还是走状态机的 cancel context。

### 6.4 已知风险与补丁

- **AI 低估（最致命）**：AI 把高危操作判成 L2 → 自动放行，人看不到。补丁：① 死规则尽量兜住所有不可逆操作（主防线）；② L1/L2 全程留痕 + 独立 Review 事后抽查账本。
- **审批疲劳（approve everything = approve nothing）**：资料原话——一天 200 个相似请求，人会不看就批量点同意。业界五机制：
  1. **默认只读、逐个挣权限**：agent 启动时只读，每个写权限都要人显式授予（反过来先全开再收紧，永远收不紧）；
  2. **分级审批 + 批量**：低风险打包成一个"20 秒读完"的批量摘要，胜过 25 个没人看的弹窗（QUASAR 研究：批量可降 50%+ 打断）；
  3. **可回滚优先于事前审批**：可逆操作不设事前闸门，靠"撤销 + 事后审查"兜底，把人的判断从事前拦改成事后纠；
  4. **审批会过期 + "永远允许"延迟生效**：10 分钟没理的审批卡自动失效（状态可能变了）；点"总是允许"不立即生效，进下周评审（最累的人在最没注意力时点的不能算数）；
  5. **AI 判级只是输入、不是判决**：工具自述的 hint 只能升级风险不能降级。

### 6.5 收敛边界（诚实）

"规则会长大、问人会变少"有前提：**操作能结构化归类、同类会重复出现**。收敛靠三件事：① 存结构化签名而非自然语言；② 人确认时选"这一类"而非"这一次"；③ 高频规则升级为死规则。

**若每次都是全新且无法归类的操作 → 一直问人**。这不是机制坏了，是场景不适合 AWE——和之前定的适用边界一致（长周期 + 不可逆 + 多 Agent 协作才值得用）。

### 6.6 Intake：语义理解放在 Worker，不放在规则

自然语言（中文）的安全处理：**用大模型适配人类语言，用死代码治理结构化数据**。  
- 入口脏活交给 **Intake Agent**（即 Orchestrator）：拿预设 JSON Schema 对输入提取，信息不足就 Inquiry 反问人，直到规整成结构化数据才交给 Router/Validator 往下走。
- 分界线：**引擎层只处理收敛后的结构化对象（可写死、可强制）；开放的自然语言理解关在 Worker 内部（模型自由发挥），产物必须结构化才能出来。**
- Intake 的确定性化 = 人 Locked 冻结 Spec；Policy 的确定性化 = 人确认 + 规则沉淀。两者同模式：**AI 提议，人确认（低频/例外），机器执行。**

---

## 七、Go 落地建议（交给 ZCode 前的模块拆分）

```
awe/
  cmd/awe/              # 入口：启动引擎、加载 Playbook
  internal/
    gateway/            # Event Gateway：验签/去重/规范化 + Intake 触发
    kernel/
      router.go
      validator.go
      statemachine.go
      scheduler.go
      interceptor.go    # 分级查表 + 挂起/快照/幂等（核心）
      breaker.go
      policy.go         # Policy Worker 对接 + 规则沉淀
    worker/
      orchestrator.go   # 兼 Intake：讨论/追问/拆解
      execution.go
    harness/
      model/            # Model Gateway：OpenAI 兼容接口适配
      tool/             # Tool Adapter：git/fs/shell/CI + 幂等键记录
      store/            # EventLog / TaskStore / PendingStore（SQLite）
    payload/            # input_scope 物理裁剪（关键隔离点）
  pkg/types/            # 共享数据结构：EventEnvelope/TaskSpec/Checkpoint
  playbooks/            # 示例 Playbook YAML
  skills/               # Skill 资产（md）
```

**实现顺序建议**：Store 三件套 → EventLog 追加与重放 → 状态机 + Scheduler → Interceptor 挂起恢复闭环 → Worker + Model Gateway → 其余。先把"挂起恢复"这条最能演示的主线跑通。

---

## 八、与实验项目方法论的对应（初衷校验）

| 你的方法论原话 | 在 AWE 里的落点 |
|---|---|
| "人真正稀缺的是判断和授权设计" | Playbook 是授权设计的载体；人定策略、不定每条 |
| "验证税是核心矛盾" | Gate / 独立验证 / input_scope 隔离，全部做成节点强制机制 |
| "L1/L2 放给 AI，人处理 L3/L4" | 第六节分层漏斗：绿黄 AI 自干，红类人批，黑类不暴露 |
| "决策分级让人决策负担降到 40%" | 收敛机制：问人频率随规则库增长下降 |
| "半自动陷阱：人审核倦怠流于形式" | 6.4 审批疲劳五机制（批量/过期/默认只读） |
| "搭桥到拆桥：信任度提升则流程变薄" | 高频规则从"查表"升级为"死规则"；信任提升则审批级别动态调整 |
| "AI 能判对错，不能判该不该" | 两类判断分离：AI 判级（对错/风险），人判该不该（定策略/不可逆放行） |
| "状态外化、不信自述" | EventLog 唯一真相源 + TaskStore 投影 |

**结论**：该分级机制把"AI 判断、人只拍板"从原则落成了可实现的分层漏斗。

---

## 九、运行时机制定稿

> 这一节是把前八节的静态结构"接起来"的运行时视图。前面各轮讨论反复出错，根因是只用模块视角讲、缺连接性；本节统一按**场景**组织。

### 9.0 术语约定（强制统一，落代码/画图/文档都用它）

| 对象 | 统一叫法 | 禁止的混称 |
|---|---|---|
| EventLog | **log**；操作说"**写 log** / **读 log**" | 账本、事件流（指代存储时） |
| TaskStore | **taskstore**；操作说"**写 taskstore 的 X 字段** / **读 taskstore 的 X 字段**" | 白板、投影、恢复现场 |
| 状态规则 | **迁移表**（状态机模块里写死，不是数据） | — |
| 快照 | 只有"**taskstore 的 snapshot 字段**"这一种说法 | 裸用"快照""系统快照""上下文快照" |

taskstore 每个 task 一条记录，字段及其用途：

| 字段 | 存什么 | 谁算出来 / 用途 |
|---|---|---|
| `state` | Pending/Ready/Running/Suspended/Succeeded... | 状态机用迁移表算出；**状态只有这一套** |
| `snapshot` | `context_checkpoint`（AI 推理上下文） | Worker 打包写 log → 状态机搬进来；**仅续命型挂起有值，其余为空** |
| `step` / `elapsed` | 执行到第几步、耗时 | 从 log 数出来 |
| `last_event_id` | 最后处理的事件编号 | 恢复时的重放锚点 |

### 9.1 核心公式：状态是算出来的，不是存进去的

> **新 state = 迁移表（当前 taskstore 的 state 字段 + log 里的新事件）**

- **log 里没有状态**：只有事件类型（动词：dispatched / decision_made / task_created / raise_inquiry / approval_granted / inquiry_answered 等，完整清单见下方迁移全表），是输入、是事实。
- **taskstore 的 state 字段**：是结论、是当前状态（形容词：Running / Suspended），由公式算出。
- **迁移表**：是算法，写死在状态机模块里，永不变。
- **watchdog 没有 state**：它只有指标（数字），是传感器——读数、写事件、不持有状态。

**二维迁移表（11-25 定稿）——这才是状态机真正在查的东西，形如"当前 state + 事件 → 新 state"**：

表里没有的组合一律忽略（事件掉在地上），所以事件名必须先在 Gateway 登记成标准 `event_type`——这就是为什么图上不能写描述性中文。`Ready(Resume)` 不是第六个状态，就是 Ready，括号只标记"这条边是恢复路径"。

| 当前 state | 收到的事件（event_type + payload） | 新 state |
|---|---|---|
| Pending | task_created（校验通过） | Ready |
| Pending | cancelled | Cancelled |
| Ready | dispatched | Running |
| Ready | cancelled | Cancelled |
| Running | step_completed（未到末步） | Running（自环） |
| Running | step_completed（末步） | Succeeded |
| Running | decision_made(level=L3\|L4) | Suspended |
| Running | raise_inquiry | Suspended |
| Running | decision_made(disposition=escalate / egress 出境红线) | Suspended |
| Running | decision_made(disposition=none，误报放行) | Running（不变，判决期 task 全程 Running） |
| Running | decision_made(disposition=retry\|rollback\|degrade，熔断自愈) | Ready(Resume) |
| Running | cancelled | Cancelled |
| Suspended | approval_granted / inquiry_answered | Ready(Resume) |
| Suspended | 人决定继续（熔断挂起后，decision_made） | Ready(Resume) |
| Suspended | cancelled | Cancelled |
| Succeeded / Cancelled | — | 终态，不再迁出 |

**注意自愈那条边的起点是 Running 不是 Suspended**：熔断先暂停、判决期 task 保持 Running，判 retry/rollback/degrade 才写 Ready(Resume)，判 escalate 才进 Suspended（10.10）。图 2 曾把自愈画在 Suspended→Ready，那是错的，已修正。

**标签对照全表（图上每个标签都对应 log 里一条真实事件）**：

状态机只认 `event_type`（写进 log 的标准事件类型，引擎预置 + Playbook 可扩展，见《协作体系迁移对照》问题 1）+ 少量 payload 子字段（`level` / `disposition`）。状态机图上的标签必须能翻译成下表的某一行，翻译不了就是事件名没登记、写不进 log。

| 图上/口语标签（输入） | 真实写进 log 的 `event_type` | payload 限定 | 写者 | `taskstore.state`（输出） |
|---|---|---|---|---|
| story_created / story_scheduled | 同名标准事件 | — | Event Gateway 外部口（规范化后） | Pending |
| validated | `task_created` | 校验通过 | Validator | Ready |
| dispatched | 同名标准事件 | — | Scheduler | Running |
| step_completed（未到末步） | 同名标准事件 | 未到末步 | Worker | Running（自环） |
| decision_made(L3/L4) | `decision_made` | `level=L3\|L4` | Interceptor | Suspended |
| decision_made(escalate) / 人决定继续（熔断挂起） | `decision_made` | `disposition=escalate` | Interceptor | Suspended |
| raise_inquiry | 同名标准事件 | — | Worker | Suspended |
| 数据出境 / 出境拦截 | `decision_made` | 连接授权命中出境红线 | Interceptor | Suspended |
| 自愈(rollback/retry/degrade) | `decision_made` | `disposition=retry\|rollback\|degrade` | Interceptor | Ready(Resume) |
| approval_granted | 同名标准事件 | — | Event Gateway 外部口 | Ready(Resume) |
| inquiry_answered | 同名标准事件 | — | Event Gateway 外部口 | Ready(Resume) |
| cancelled / 人强杀 / 人终止 / 回滚 | `cancelled` | — | Event Gateway 外部口 | Cancelled |
| step_completed（末步） | 同名标准事件 | 末步 | Worker | Succeeded |

三类标签的性质：**① 标准 event_type**（dispatched / step_completed / task_created / raise_inquiry / approval_granted / inquiry_answered / cancelled / story_created / story_scheduled）——真写在 log 事件上的字段值；**② event_type 的 payload 子字段取值**（L3/L4 / escalate / retry / rollback / degrade）——是 `decision_made.level` 或 `decision_made.disposition` 的值，不是独立事件类型；**③ 纯描述性中文**（数据出境、人决定继续、人强杀、人终止、validated）——画图讲意可以，实现前必须翻译成前两类，不能当事件名写进 log。图上统一用①②类标签，③类只在注释里出现。

### 9.2 两条铁律 + 读写权限对照（谁写 log、谁写 taskstore、谁读）

**写侧铁律（收紧的方向不同）：**

1. **任何模块都不直接写 taskstore**——Worker、Interceptor、Scheduler、watchdog、人，统统只能**写 log**。
2. **只有状态机能写 taskstore**——它**读 log**、查迁移表、算出结论，**写 taskstore 的对应字段**。所以 taskstore 永远是 log 算出来的结果，不会出现第二个真相源。

**权限对照（11-25 定稿）：差异只在写侧，读侧两个 store 都开放。**

| | 写 | 读 |
|---|---|---|
| **EventLog** | **分散写**——各模块写各自的事件（Router/Validator、Worker、Interceptor、Gateway、Monitor…） | **开放读**——任何模块都能读，各取所需 |
| **taskstore** | **集中写**——只有状态机能写 | **开放读**——任何模块都能读当前投影 |

- **log 写入放宽、读取开放**：log 是唯一真相源、只追加，读它不会污染，所以对读不设限。
- **taskstore 写入收紧、读取开放**：它是 log 算出来的派生投影，掐断第二条状态产生路径即可；读它不会改变真相，所以同样不设限。

**"状态解释权"≠"读权限"**：迁移表只写死在状态机里，所以**只有状态机能从 log 算状态**。但别的模块读 log 不是为了算状态，而是各自的目的，与这条限制无关。绝不能据此说成"只有状态机能读 log"——"状态解释权"和"读权限"是两件事。

**读 log 的模块清单（各读各的）**：状态机（读事件算状态）、InteractionGateway（拿 id 读判决结果拼单）、Model Monitor（读模型产出序列判进展）、新 Worker（从 `last_event_id` 读增量恢复）、上下文装配器（重放账本装配本轮小包）、新 worker/检索侧（必要时按 ref 定点取原文）。注意这条线里 worker 装配上下文→调模型→写 StepEvent **整段不碰状态机**——若 log 真的只有状态机可读，这条线根本走不通。

推论：**"通知"只是唤醒信号**（带新事件编号），不是传事件内容；收到信号后自己去读 log。

### 9.3 状态机 vs watchdog：驱动方式各一种

- **状态机**：只做**事件驱动**（被信号叫醒），没有 timer 轮询。
- **watchdog**：只做**定时轮询**——因为它要抓的"停滞"恰恰是"没有新事件"，订阅推送抓不到。

**写 log 失败怎么办**（真实工程问题）：  
- 写 log 失败 = 动作不生效；工具执行与"写结果事件"是同一事务，log 没写成则靠幂等键重放重做。
- 重试 + 本地 WAL 缓冲补写。
- log 是唯一真相源，taskstore 与它不一致时以 log 为准。

### 9.4 事件的两个通道（都进 Gateway，源头不同）

| 通道 | 源头 | Gateway 做什么 |
|---|---|---|
| 外部口 | 人审批/追问回答、GitHub webhook、定时器、IM | 验签 + 去重 + 规范化（application/json → 标准 event_type） |
| 内部口 | Scheduler（dispatched）、Worker（StepEvent/快照）、Interceptor、watchdog | 赋流水号 + 去重（已是标准格式，不验外部身份） |

判断标准只有一条：**发起方在系统边界外还是内**。熔断算内部事件，但画成连 Gateway 也能工作——关键是给它去重和流水号。

### 9.5 队列与 channel（实现落点）

| 队列 | 物理实现 | 谁放 / 谁取 |
|---|---|---|
| 待派单 | `chan Event` | Gateway 放 → Router 取 |
| 就绪 | `chan Task` | 状态机放 → Scheduler 取 |
| 执行 | `chan Task` | Scheduler 放 → 空闲 Worker 取 |
| 等待（挂起） | SQLite 表 + 时间戳 | 生成处置单 → 回调唤醒 |

状态机把任务改成 Ready 后发信号进 ready channel；Scheduler 从中取活。**Scheduler 只搬砖不改状态。**

### 9.6 Worker、模型与快照

**Worker 本身就是循环代码 + 角色 Prompt，不绑定模型**。一次任务的循环：组装 prompt → 调 Model Gateway → 拿文本 → 解析 → 写 StepEvent → 重复。全部智能来自模型 API 那一格返回；模型无状态、无记忆。

- **结构化是模型 function calling 直出的**（`{"name":"git_commit","arguments":{...}}`），不是 Worker 拿正则猜中文；Worker 只判断 tool_use 还是文本。
- **调模型不过闸、模型输出的 tool_use 才过闸**：Worker 调 Model Gateway 是同步拿文本，不产生副作用、不过 Interceptor；模型返回后决定执行的动作（读/写）才是外来请求，过 Interceptor 漏斗。**读请求走 scope 授权、写请求走 L1-L4 分级**——Policy Worker 调模型同理（直连 Gateway），它若需上下文走自主读取 + 能力令牌，不用引擎预注入。旧表述"模型调用 = 一次 ToolCall 必经 Interceptor"作废。
- **模型返回原路**：模型 API → Model Gateway → Worker（代理进出都过它）。
- **model 名称**：Model Gateway 只选后端（本地/DeepSeek/硅基流动），与流程决策无关。

**taskstore 的 snapshot 字段（原"快照"）的正确理解**：

- 它不是另一套存储，就是 taskstore 里的一个字段；生灭各一次。
- **两类挂起**：
  - **续命型**（L3/L4 审批、Inquiry 追问）：有"正在推理、销毁后要接着想"的 Worker → Worker 销毁前必须把 `context_checkpoint` 写进 log，状态机再搬进 taskstore 的 snapshot 字段。**这是刚需**——不打包上下文真接不上。
  - **内部型**（熔断、人工强杀、资源不足）：不需要续命 → snapshot 字段留空，靠 log 重放重建进度即可。熔断尤其"不该"打包——它往往就是 Worker 走火入魔，恢复要的是回滚重来。
- **恢复**：新 Worker **读 taskstore 的 snapshot 字段** + 从 `last_event_id` 读 log 增量（补挂起期间其他事件）→ 带幂等键续跑 → 状态机随后清空 snapshot 字段。
- **MVP 简化**：第一版可不填 snapshot，直接重放 log 恢复；等事件量大/需要续 AI 上下文再加。

**goroutine 生命周期**：Go 没有强杀 goroutine 的 API。不是谁"销毁"，是 Worker 收到信号后**自己配合**——L4/审批是返回挂起决定 + 取消 context，Worker 自己存现场、自己退；熔断是收到**暂停信号**后在循环边界写 `paused` 事件、阻塞等待判决（见 9.7），判决要处置才退。两种都是协作式，不是强杀。

**worker 级只有三个物理事实（11-22 定稿）**：`running` / `paused` / `exited`。调用模型、等工具返回都是 running 的内部动作，不单列——引擎不会在那些点做任何决策。这三个是**描述性事实**，不进 taskstore、不查迁移表、不写 Playbook；读 log 就能推出来（最后一条是 `paused` 且无后续恢复事件 → 它暂停着）。**注意与 task 的五类治理状态区分**：task 状态有迁移表、可审计，worker 状态只是"这个 goroutine 现在跑着、停着、还是没了"。

**指标与快照严格分开（按两层监测拆分指标归属）**：

| 数据 | 存哪 | 谁写 | 谁读 | 用途 |
|---|---|---|---|---|
| **系统级指标**（队列长度/goroutine 存活/状态滞留时长/资源占用/log 写失败率） | log 的 `anomaly_detected` | **watchdog** | 状态机 → Interceptor 漏斗 | 报系统异常、判决、审计 |
| **业务级指标**（迭代数/耗时/token/改动量/每轮 diff） | log 的 `progress_stalled` | **Model Monitor** | 状态机 → Interceptor 漏斗 | 报任务停滞、判决、审计 |
| `snapshot` 字段 | taskstore | 状态机 | 新 Worker 恢复时读 | **只放恢复现场所需的 AI 上下文**，与指标无关 |

两类指标各写各的事件，**不混在一条里**——检测源不同、阈值来源不同，但消费路径相同（都交 Interceptor 漏斗）。指标**不进** snapshot——两者是独立数据，避免重复存储和不一致。snapshot 的唯一意义就是恢复现场。

**Worker 是一次性的 + 取消 ≠ 挂起（11-21 定稿）**：

- Worker 由 Scheduler 派单拉起，是**一次性 goroutine**——退出就真的没了，不存在"卡在那等"的常驻 worker。这正是"挂起零消耗"的实质。
- **Worker 的暂停 ≠ 任务的挂起（11-22 定稿）**。熔断触发后先**暂停** worker（worker 级 `paused` 事实、写 `paused` 事件、阻塞等待判决），不是立即销毁。判决结果分两条：
  - **放行（含误判/判定无异常）→ 唤醒原 worker 原样续跑**，零重建成本、思路和现场都没丢。task 状态全程 `Running`，不写 Suspended。
  - **需处置（自愈 `rollback`/`retry`/`degrade`，或挂起 `escalate`）→ 才 cancel 销毁**，新 worker 从 log 重放续跑（熔断 snapshot 留空，不带错误思路续命）。判出 `escalate` 才写 Suspended 找人；自愈三路不进 Suspended。
- **两种"退出恢复"共用一条路**：状态机写 `state=Ready` → Scheduler 新起 Worker → 读现场续跑（L3/L4 有 context_checkpoint，熔断靠 log 重放）。区别只在"等人批还是机器自愈"。**但熔断的放行分支不在这条路里**——它不退出、不重建，是原地唤醒。
- **暂停只在短判决窗口使用**：等的是系统判决（秒级、有硬超时），现场留在内存值得暂停；L4 等的是人（时长不可控），按"挂起零消耗"仍走销毁 + 现场外化，不用 paused。
- 没有"常驻类线程"——worker pool 里的 worker 都是按需拉起、用完即弃的 goroutine。激活方式分两种：新任务/恢复时由 Scheduler 拉起（此时无在跑 worker），运行中靠信号（取消/唤醒）。

### 9.7 熔断处置：统一走 Interceptor 漏斗

> **本次修订是架构回归宪法**：删掉 11-20 加的 `Diagnosing` 中间态和"熔断专属 Policy 诊断流程"。熔断不再是一套特殊机制——**它只是 Interceptor 统一漏斗的又一个输入源**，和干活途中的 ToolCall 安检共用同一套判断。状态回到你原图里的统一 `Suspended`，不多一个态。

早期"熔断直接挂起交人"会导致**审批洪水**（熔断阈值本就易触发），正是方法论里的验证税/审批疲劳，所以要过三层判断。但三层判断**不需要另起炉灶**——Interceptor 里本来就有「死规则 → Policy → 人兜底」这一套，熔断直接复用。

**（A）两个层次——检测归检测，判决归判决：**

| 环节 | 做什么 | 谁 | 写死在哪 | 产出 |
|---|---|---|---|---|
| **检测**（异常发现） | 「引擎自己是不是出故障了」——队列积压 / goroutine 超时未退 / 状态滞留 / 资源超限 / log 写失败率。业务指标（迭代/耗时/token/改动量）**不属 watchdog**，归 Model Monitor（见 10.5） | watchdog | watchdog 阈值（定时轮询 log 数系统指标，写死） | 写 log：`anomaly_detected`（**只带指标数字，不带判决、不过闸、不改状态**） |
| **判决**（怎么处置） | 「这个异常怎么处置」——回滚 / 重试 / 降级 / 找人 | **Interceptor**（统一漏斗） | 见下方（B） | 写 log：一条放行/挂起事件（含 decision_source、幂等键），再执行 |

**watchdog 从始至终只做检测**：数指标、写 `anomaly_detected`，不判案、不处置、不停 worker、不改状态。它写的是**事实**（"指标超了"），不是**判决**（"该回滚"）。这条事件**不过闸**——它没产生外部副作用，只是往账本记一笔。

**（B）判决 = Interceptor 的统一漏斗（和 ToolCall 安检同一套）：**

关键动作：状态机读到 `anomaly_detected`（或 `progress_stalled`）后，**先暂停 worker、再判决**（11-22 定稿），和 Worker 的 ToolCall 走完全相同的闸门：

1. **状态机读到异常事件 → 发暂停信号**（不是 cancel），同时起一个定时器。**worker 在循环边界收到信号 → 写 `paused` 事件 → 阻塞等待判决**，现场和思路留在内存。状态机读到 `paused` 才认定它真停了，任务态全程保持 `Running`（worker 级 `paused` 是物理事实，不进 taskstore、不改 task state）。
2. **定时器与重试写死不可配**（引擎自我保护机制，非业务阈值）：超时仍没收到 `paused` → 重试 3 次 → 仍无确认 → **升级为 cancel 强杀**，走 10.10 的兜底路径。
3. **宽限期内冻结副作用**：该 worker 名下所有 ToolCall 由 Interceptor 一律返回"暂缓"；卡在 model API 的调用由 Model Gateway 用 context 掐断。它在内存里停着，不产生新的不可逆操作。
4. **谁拿着处置请求去过闸——Scheduler 拉一个临时 worker**：状态机只读写 taskstore、不执行业务动作；原 worker 正阻塞在 paused channel 上等判决、自己不能过闸。所以状态机写一条**判决请求事件** → Scheduler 拉起一个**临时 worker** → 由它拿处置请求（本质是一个 ToolCall：`rollback` / `retry` / `degrade` / `escalate`，外加"放行/无异常"）**过 Interceptor**。判决期间有两个执行体并存：暂停中的原 worker（等判决）+ 跑判决的临时 worker（过闸）。临时 worker 用完即销毁。
5. Interceptor **死规则先判**：命中红线（不可逆）→ 挂起；命中快速道（如"队列积压→降级""Worker 超时未退→重启"）→ 处置；判定误报/无异常 → **放行唤醒原 worker**，**都不调大模型**。
6. 未命中 → 转 **Policy Worker** 调大模型（直连 Model Gateway、不过闸）出**处置意见**（action + level + reason + confidence）→ **返回给 Interceptor**。
7. **Interceptor 统一收口**：写一条 log（`decision_made`，含 `decision_source=hard_rule|policy`、`disposition`、幂等键），再执行唤醒 / 处置 / 挂起。

**为什么这样统一**：判决主体从"熔断专属的 Policy 诊断"改成 Interceptor，是因为死规则、Policy、人兜底这三样在安检里已经齐了，熔断没有理由再造一套。区别只在**输入源和驱动者**：安检的输入是 Worker 自己的 ToolCall、由那个 worker 驱动过闸；熔断的输入是状态机从 anomaly 转出的处置请求、由 **Scheduler 另起的临时 worker** 驱动过闸（原 worker 已阻塞，驱动不了）。**漏斗是同一个，进去的东西和拿它进去的人不同。**

**三层执行体别混**（11-23 补）：① **原 worker**——暂停、等判决、判决放行则原样唤醒续跑；② **临时 worker**——Scheduler 拉起，拿处置请求过闸，用完即毁；③ **Policy Worker**——临时 worker 在 Interceptor 函数体内起的**同步副手**，调大模型出意见后返回，**不算独立 worker、不经 Scheduler**。前两个是执行体，第三个是函数内的策略调用。

**（C）判决后的出路（11-22 暂停优先版，分两大类）：**

**第一类：放行 → 唤醒原 worker（零重建成本）**

- 判决为**无异常/误报**（`disposition=none`，死规则复核或 Policy 判定"其实没问题"）→ Interceptor 收口写放行 → 解除 ToolCall 暂缓 → 向 `paused` 的那个 channel 发唤醒信号 → **原 worker 从阻塞点原样续跑**，思路和现场都没丢，task 状态全程 Running。
- 这一步**不经过 Scheduler、不新起 worker**——原执行体还活着，这正是暂停优先要省下的成本。同时把这次记成 `false_positive` 标记写进 log，攒多了回头调 watchdog/Monitor 阈值。

**第二类：需处置 → cancel 销毁 + 重建**

- **① 自愈**（`rollback` / `retry` / `degrade`）→ 先 cancel 掉暂停中的 worker → Tool Adapter 执行处置动作（真实外部副作用，必须过闸）→ 写事件 → 状态机写 `state=Ready(Resume)` → Scheduler 新起 Worker → **不挂起、不消耗人**。
- **② 挂起找人**（`escalate` / 判不了 / 低置信 / 判不了 unusable）→ cancel 掉暂停中的 worker → Interceptor 收口写挂起事件 → 状态机写 `state=Suspended` → 交互管理层生成熔断处置单进 PendingInteractionStore。
- **③ 人决策** → 决策事件写 log（经 Gateway 外部口）→ 状态机 → 走与 L3/L4 审批**完全相同**的恢复通道。

第二类的 worker 都是**新起的**——原 worker 在 cancel 时退出了，靠 log 重放恢复进度、snapshot 留空不带错误思路。第一类则原样续跑，这是两条路的根本区别。

**硬边界**：自愈动作必须**可逆 + 可追溯 + 可回滚**；不可逆动作（删数据、对外发布）永远走人——判断错了也不灾难。这样"模型判断"不退化成软约束。

**（D）和安检的关系（一句话）**：安检是"干活途中每次 ToolCall 过闸"，熔断是"异常之后状态机转出的处置动作过闸"——**同一个 Interceptor、同一个漏斗、同一个写 log 规则**，只是触发时机和输入来源不同。不再有 Diagnosing 态、不再有熔断专属诊断流程。


### 9.8 自动放行的三条硬约束（必须同时满足）

任何**自动放行**（不论分级怎么配置、自愈等场景）都必须具备——这是引擎安全底线，不随 Playbook 分级策略改变：

1. **可回滚**：有检查点，回滚路径可用且范围受 scope 白名单约束；
2. **可追溯**：放行决策与动作都写了 log，事后能查"谁何时凭什么放行"；
3. **可逆**：动作本身可逆（回滚/重试/降级），不可逆动作一律进人批的红类。

缺任何一条 → 不得自动放行。这是"AI 判断人兜底"不滑向软约束的底线。

### 9.9 场景驱动速查（详见配套文档）

| 场景 | 走法 |
|---|---|
| 正常业务流 | Gateway → Router → Validator → 状态机(Ready) → Scheduler → 状态机(Running) → Worker →（构造时 Interceptor 签发读令牌）→ 调 Model GW 拿文本（不过闸）→ 模型按需自主读背景（令牌内轻校验）→ 返回 tool_use → **过 Interceptor 漏斗**（读授权/写分级）→ 放行则 Tool Adapter 执行 → Worker 写 StepEvent → 状态机推进 → 循环 |
| L3/L4 审批挂起 | 上面走到 Interceptor 命中 L3 或 L4 → Worker 打包 context_checkpoint 写 log → 状态机写 state=Suspended + snapshot 字段 → 审批单 → 人批（L4 另加会签/冷静期）→ approval_granted 写 log → 状态机写 Ready(Resume) → Scheduler 派新 Worker → 读 snapshot + 重放 → 幂等续跑 |
| 熔断（11-22 暂停优先版，watchdog 只管系统级） | watchdog 阈值命中（系统指标）→ 写 log:anomaly_detected（不过闸）→ 状态机读到 → **发暂停信号 + 起定时器**（不是 cancel）→ Worker 在循环边界写 `paused` 事件 → 阻塞等待判决、现场留内存（task 全程 Running）→ 宽限期内闸门暂缓其 ToolCall、Gateway 掐断卡住的 API 调用 → 状态机写判决请求事件 → **Scheduler 拉临时 worker**（原 worker 阻塞着，驱动不了）→ 由它拿**处置请求**过 **Interceptor 统一漏斗**：死规则先判 / 判不了在闸门体内起 Policy Worker（同步副手，非独立 worker）出意见 → **Interceptor 收口写 decision_made**，临时 worker 用完销毁 → 状态机读 decision_made → ① 放行/误报 → 解除暂缓、唤醒**原 worker 原样续跑**（零重建、记 false_positive）；② 需处置 → cancel 暂停中的 worker → 自愈(Tool Adapter 执行 → Ready(Resume) 新 Worker) 或 挂起(escalate → 处置单)。**超时未确认 → 重试 3 次 → cancel 强杀**（详见 9.7 / 10.10）。业务停滞走同构链路，触发源换成 Model Monitor 的 progress_stalled |
| 追问 Inquiry | 构造时签读令牌 → Orchestrator 调模型（按需自主读背景、令牌内轻校验）→ 模型每轮填 `readiness`（探索/确认/冻结）+ confidence（辅助）→ `still_exploring`：写 raise_inquiry（**原文问题+猜测+缺口，无选项**）→ Suspended + snapshot → 追问单 → 人答 → inquiry_answered → Resume → 新 worker 重签令牌、把回答并入本次需求重新装配上下文续问；`ready_to_confirm`：切选项单（options[]+理由+推荐）；`ready_to_freeze`：写 DraftSpec → 人明确 yes → Locked（**模型不能自己冻结**）。**每轮问答一次完整挂起-恢复，挂起时不拉新 worker**（详见 11.2a / 图集图 20） |
| 依赖解锁 | A 完成写 StepEvent → 状态机发现 B 依赖满足 → 写 B 的 state=Ready → Scheduler 派 B |

### 9.10 内外事件在 log 处统一（11-20 晚定稿）

**Gateway 的"内/外两个口"只在入口那一刻有区别**：外部口（webhook、人审批）验签 + 去重 + 规范化；内部口（`emitInternal()`，状态机/watchdog/Worker 自己产生）只去重 + 编号、不验签。区分靠**从哪个口进来**，不靠事件自带的标签（否则外部伪造 `source=internal` 就能绕过验签）。

**一旦写进 log，内外事件完全统一**——都是一条平平无奇的事件记录。状态机**只盯 log 一处**，不存在"内部流 + 外部流两股要对齐"的问题。所以：

- 派活与事件内外**无关**，只看状态机算出的 state 有没有变成 Ready。
- 正常业务流里 Worker 写的 StepEvent（内部）同样触发派活，根本不需外部事件。

### 9.11 主链中 Validator 与状态机之间隔着 log（11-20 晚定稿）

`Gateway → Router → Validator → 状态机` 这条主链**方向没错，但箭头不是直接函数调用**：

1. Router 查表定流程 → 写 log（`route_decided`）——MVP 可合并进下一条
2. Validator 校验出合法 Task 提案 → 写 log（`task_created` / 校验失败写拒绝事件）
3. **状态机从 log 读到这些事件** → 查迁移表 → 写 taskstore 的 state

即 Router/Validator 是"写信的"，log 是"邮箱"，状态机是"取信算状态的那个读者"。**这里的"取信"专指算状态这条用途，不是说只有状态机能读这个邮箱——装配器、Monitor、InteractionGateway、恢复的新 worker 都从同一个邮箱取信，只是干各自的活（见 9.2 读 log 清单）。** 这样守住铁律——**只有状态机能写 taskstore**，多一个直接调用入口就多一条无法审计的状态路径。MVP 简化可只写 Validator 那条、Router 不单独写，但原理上两者都该在 log 留痕。

### 9.12 状态变化的信号机制：三方案 + 开放问题

**背景**：状态机改完 taskstore 的 state 后，怎么让下游模块（Scheduler / 交互管理层 / Policy Worker）知道？有三种候选思路：

| 方案 | 做法 | 优点 | 缺点 | 定位 |
|---|---|---|---|---|
| **A 状态机主动发信号** | 改完 state → 点对点 channel 通知特定模块（Ready→Scheduler、Suspended→交互层） | 好写（写死 if 组合）、意图明确、无竞态 | 状态机要"认识"所有下游，耦合高 | **MVP 推荐** |
| **B 各模块订阅状态机** | 所有模块订阅状态变化广播，自己判断"这变化我管不管" | 解耦最彻底 | 噪音大（人人都收全部）、多模块同时响应会**静态竞争/竞态**、"谁执行"不明确 | 不采纳 |
| **C 写 `state_changed` 事件到 log** | 状态机改完 state → 写一条 state_changed 进 log，各模块订阅 log 按 new_state 过滤 | 统一信源（全是 log）、可审计可重放、状态机不认识下游 | 多一层事件、量大 | **演进方向** |

**关键澄清**：  
- 方案 B 你已自行判定"静态竞争不成立"——对。多个订阅者收到同一个变化却都要执行，谁执行、顺序如何无法保证；且纯"改 state 不通知"会导致系统没人动。
- 方案 C 本质就是"把 A 的信号从内存 channel 改走 log"——信号带上了持久化和审计。它和你说的 **message 信息流**（服务持续收发带状态的 message、订阅者解析取所需）是同一类思想，只是触发方式从"持续流"收敛为"有变动才发"，避免空转。

**开放问题**：**状态变化的 signal 量大，是否该单独拎出来、不和普通 log 混？是否让 taskstore 自己发信号（像 log 一样各家订阅）？** 初步判断：  
- taskstore 发信号"好像也不适合"——它是投影、是被动结果，让它主动广播会把它变成第二个消息源，和 log 双源冲突；先记着。
- 单独拎出来（独立 topic / 独立 channel）与方案 C（写进 log 但用 `state_changed` 类型区分）的取舍，取决于实现时信号量实测——量大就分主题，量小就混在 log 用类型过滤。
- **结论**：MVP 用 A（写死 if，最省事）；C 作为演进方向；B 排除。开放问题留待实现阶段验证。

**交互管理层定名 InteractionGateway（11-23）**：它是 **Harness 层对接人的界面**，与 Model Gateway（对接模型）、Tool Adapter（对接工具）、Event Gateway（对接外部系统）同等地位。它维护的表是 PendingInteractionStore，不叫 PendingMonitor——"Monitor"一词已归 watchdog 和 Model Monitor 两家，且它不做监测，只做建单、通知、销账。

**代码实质：一条常驻 goroutine（11-23 定）**。它不是 worker——不经 Scheduler 拉起、不随 task 生灭、不调模型，进程启动就跑起来停在 select 上等信号。状态机写完 `state=Suspended` 后往它的 channel 塞一条信号（带 task_id、request_id、触发挂起的事件 id），它醒来后在同一条协程里顺序做四步：拿 id 回 EventLog 读判决结果（`decision_made` / `raise_inquiry` 等）→ 拼成单据 → 按 request_id 幂等写进 PendingInteractionStore → 发通知给人 → 回到 select 等下一个信号。判决结果不由它产生，它只是把 log 里已落成事实的结构化事件投影成人能读的单据；单据内容必须能从 log 重建，这样才不会出现"单上写的和 log 记的对不上"。若单据量大、通知是慢 IO，可做成固定大小的常驻协程池，本质不变——都是常驻的，不是按 task 临时拉的。

**审批单/追问单的生成链路（落到具体模块，别泛指 Kernel）**：状态机写 `state=Suspended` → **主动发信号给 InteractionGateway** → InteractionGateway 往 PendingInteractionStore 写单据 → 同时发通知给人。状态机自己不写单据（它只写 taskstore），只负责发信号；执行写入的是 InteractionGateway。

**审批单字段构成与"只放引用"原则（11-24 定稿）**：InteractionGateway 拿 id 读到的那条 `decision_made`（L4）已经是审批单的唯一数据源——它同时带"审什么"（被拦 ToolCall 的 tool_name / params / 目标）和"为什么审"（level / reason / decision_source / 幂等键）。单据本身是**薄投影，只放引用不放内容**：身份定位（task_id、request_id）、分类（request_type=approval|inquiry、risk_level）、两份引用（`tool_call_ref` 指向审什么、`context_ref` 指向恢复现场）、理由摘要（reason 的简述）、幂等键（idempotency_key）、时间（requested_at）。数据契约 `ApprovalRequest` 现字段在此基础上补 `tool_call_ref` 与 `reason` 两层。人看到单据，顺着 `tool_call_ref` 从 log 读出具体工具内容即可判断；现场 checkpoint 只服务恢复、不当审批数据源。**为什么只放引用**：真相源始终在 log，单据不复制内容，就不会出现"单上写的和 log 对不上"，也避免把 AI 推理上下文摊开给人看。

**审批后：写 log 与销账分工（11-21 补）**：人点批准 → 审批系统发回调 → **Event Gateway 外部口验签 + 按 `approval_request_id` 去重 → 写 `approval_granted` 进 log**（人/外部系统不直接写 log，Gateway 代落事实）→ 状态机读到 → 写 `state=Ready(Resume)` + **发销账信号**给交互管理层 → 交互管理层按 request_id 把单据 `pending → approved` 销账 → Scheduler 派新 Worker。

**为什么销账在写 log 之后、且与写 log 分离**：单据是投影、log 是真相源——先把决定落成不可改的事实，状态机据此翻状态，最后才投影改单。反序（先改单再补 log）会出现"单显示已批、系统没收到决定"的不一致。`approval_request_id` 贯穿全程：Gateway 按它去重、交互层按它幂等销账 → 重复点/回调重发都不会重复审批或重复恢复。追问单、熔断处置单的答复走同一模式。

**分级判断写几条 log（已定稿，见 6.3.1）**：Policy Worker **不写 log**，只把判断返回给 Interceptor；由 **Interceptor 统一写一条**（放行/拦截事件，含 `decision_source`、`reason`、幂等键）。所以一次分级只有一条事件，不存在"两条 log 压垮状态机"的问题。熔断场景（11-22 统一后）同样由 Interceptor 收口写 log——状态机把异常转成处置动作过闸，执行者也是 Interceptor（见 9.7）。

---

### 9.13 闸门内检查什么：系统级不可配 vs 业务级可配

**Interceptor 的定位**：它是**统一决策漏斗**——外来请求必须从这里过，但按类型走不同规则：

| 请求类型 | 来源 | 判什么 | 授权方式 |
|---|---|---|---|
| **连接授权**（11-25 新增） | worker 构造、准备连模型时 | worker 合法性 + 模型后端 + **scope 数据能否发给该后端（出境红线）** | 一次性过闸，查完通道打通、此后聊天不过闸；令牌内容不可更改（见 11.1） |
| **读请求** | 模型输出的 `read` tool_use | scope 授权：这个资源在不在令牌白名单内（单一确认型 yes/no） | **能力令牌**：worker 构造时一次签发，范围内反复读只做轻校验（见 11.1） |
| **写请求** | 模型输出的动作型 tool_use | L1-L4 风险分级：找不找人（见 6.2） | 每次过闸，逐次判级 |
| **熔断处置** | 状态机从 anomaly/progress_stalled 转出的处置请求 | 怎么收场：retry/rollback/degrade/escalate（见 9.7） | 统一漏斗的死规则→Policy→人兜底 |

**调模型本身不是一类请求**：它无副作用（文字进、文字出），走 Model Gateway、不走状态机、不过闸；过闸的是模型输出的 `tool_use`（上表后三类）。连接授权管的是"能不能连、连哪个后端"，不是"这次模型调用该不该放"。

四类里连接授权与读请求**统一写 decision_made**（连接那次写一条、读的越界/放行按 11.1 的轻校验口径——范围内反复读不写、越界写）；写请求与熔断处置按各自规则写。"过闸"始终是 Worker 在自己的调用栈上**同步调 Interceptor 这个函数**，不是写事件绕状态机——"外来"不等于"要跨执行体"。模型输出的读请求也必须过闸，不能直送 Tool Adapter；"读不过闸"的旧说法作废。

**下面是针对"写请求"的四类实质检查**（与上表的"四类请求"是两个维度，别混）——Interceptor 对每个写 ToolCall 查四项，分两个层级：

| 检查 | 查什么 | 层级 | 谁定 |
|---|---|---|---|
| **① 合法性** | 幂等键在不在、schema 对不对、工具名在不在允许清单里 | 系统级 · **不可配** | Go 代码写死 |
| **② 物理隔离** | `resource` 是否落在 `task.scope` 白名单内，越界直接拒 | 系统级 · **不可配**（白名单字段本身来自 Playbook，但"必查"这个动作写死） | "必查"写死，具体 scope 可配 |
| **③ 风险定级** | `resource / action / env / cost` 查红线表 → L1-L4 | 业务级 · **可配** | Playbook 规则表 |
| **④ 出境 / 成本** | 私有代码能否发云端（红线）、单次 token 阈值 | 红线**不可配** + 阈值**可配** | 红线写死，阈值 Playbook |

**一句话分层**：①②是**系统不变量**——不管你跑什么业务都必须查，配掉了系统就不成立；③④是**业务策略**——企业的规矩，随业务变，写进 Playbook。

**四类检查完 → 三个出口**：放行 → Tool Adapter 执行；拦截 → 拒绝（写拒绝事件）；L3/L4/escalate → 挂起审批。

### 9.14 死规则从哪来、怎么下下来的

Interceptor 里的死规则分两类，来源不同（承接 9.13）：

- **策略级（可配）**：删库=L4、成本超 10 倍=回滚、推生产分支=强制审批……企业的规矩，人写进 Playbook。
- **宪法级（不可配）**：工具调用必须过闸、幂等键必填、只读标记不准降级风险（`destructiveHint` 只能升不能降）……系统不变量，写死在 Interceptor 的 Go 代码里，compile 时就定了。**能配掉的红线就不叫红线。**

**加载链（策略级）**：

1. 人写 Playbook YAML（规则内容：`resource 含 production_db → L4`）
2. Kernel 启动时读 Playbook → 校验格式 → 编译成一张匹配表
3. 表装进 Interceptor 内存，运行时拿结构化 ToolCall 字段去查——命中即定处置，不命中才转 Policy Worker

**这就是"机制与策略分离"最直接的一处**：配的是规则**内容**；怎么查表、命中即执行、红线不可覆盖——**机制**写死在 Go 里。改行为只改 YAML，不动引擎代码。

**生效时机**：MVP 启动时加载一次，改 Playbook 要重启。热加载（运行中改规则立即生效）是后续特性，且它本身就该算一次 L4 变更——改系统的规则，必须走审批（否则等于给攻击者一个"改规则绕过闸门"的口子）。

### 9.15 语言化与结构化的边界：控制力从哪来

一个核心问题："为什么没有一种统一语言用于模型、所有层面都用这个语言搭？纯让模型按语言描述做，怎么保证遵守？"

**答案分两半**：

**1. 那种"统一语言"是存在的，但它就是编程本身。** 如果所有层面都用一种精确、无歧义、可验证的语言搭，那就是代码——图灵完备、确定、可控，但**表达成本极高**：你得把"删缓存"写成带类型、带错误处理的函数。这正是大模型出现前软件工程的形态。大模型 value 恰恰在它能吃**模糊的自然语言**：一句话、一段中文描述就能干活。强行把它统一成结构化语言，等于放弃它最大的优势。所以这条路是"可控但不方便"，不是没人想到，是代价不对。

**2. 纯语言定规矩保证不了遵守——因为语言是概率解释的。** 你在 Prompt 里写"不许删库"，模型大概率遵守，但它是"理解后倾向于遵守"，不是"物理上做不到"。同一个禁令换个说法、上下文一稀释、目标一冲突，就可能被"创造性解释"掉。你自己实验里的原话已经验证：**"规则管不住它，权限闸门（CI/Hook/Scope）才管得住。"** 语言约束是软的，靠模型愿意配合；软约束在顺境下看着都好，压力之下才暴露。

**AWE 的取值 = 两者各占一半，边界在"跨节点"处：**

| 位置 | 用什么 | 为什么 |
|---|---|---|
| Worker 节点**内部** | **语言化**——大模型自由思考、生成代码、写追问 | 这里是模型的主场，让它用最擅长的方式干活 |
| 跨节点的**边界** | **结构化**——StepEvent / ToolCall / decision 都是 schema 对象 | 控制只能落在可查表、可校验、可去重的东西上 |

**控制力恰恰来自"跨边界时强制收敛成结构化"这一步**：你没法对一句中文"帮我删下缓存"做 scope 白名单比对、做幂等去重、做风险查表——换个说法就对不上；但收敛成 `{action: delete, resource: tmp/cache, idempotency_key: ...}` 之后，闸门查表、账本去重、watchdog 数指标就都有了确定抓手。

**和"直接用大模型做引擎"的分水岭**：那条路全程停在语言层，控制只能靠 Prompt（软）；AWE 在节点边界上强行插入一层结构化契约，用 function calling 让模型输出时就落在 schema 里（不是事后拿正则猜中文），于是控制变成硬的。**不是不用语言，是不让语言穿过边界。** 这就回答了"语言定规矩怎么保证遵守"——不靠语言本身保证，靠"语言只在内部自由、出边界必须变成结构化、结构化才被允许产生副作用"这条物理机制保证。

---

## 十、三层剥离、引擎有限集与两层监测（11-22 晚定稿）

> 本节来自 11-22 下午的多轮讨论。核心是把此前混在一起的"业务层"和"引擎层"拆开，并据此定死引擎的语言边界。凡与前文冲突处，以本节为准，并在对应位置留了批注。

### 10.1 问题起点：业务层和引擎层此前混在一起

此前设计熔断时，用的是"大模型一直写了好久""一个问题重试好多遍"这类描述。仔细看，这两句话描述的是**业务层的症状**——"写函数"这件事内部经历了什么，引擎其实一概看不见。而 watchdog 在直觉里是"监控系统层面"的东西。两者被放进了同一个词里，就产生了两个说不通的地方：

第一，任务本身有复杂度差异。有的函数就是要改十遍，有的改两遍就该停。拿一个固定的"任务跑了 30 分钟"或"迭代 > 3"去判所有任务，复杂任务会被误杀，简单任务却在磨蹭时被放过。注意这里说的是**任务跑多久**（业务），不是**引擎卡住多久**（系统）——后者才有统一阈值，归 watchdog；前者必须按任务类型配，归 Model Monitor。

第二，更是根本性的——**大模型干活的时候根本不写 log**。它在生成内容的那段时间是纯黑盒，内部推理、反复改写，引擎看不见也收不到通知。真正往 log 里写东西的是引擎这边的模块：Model Gateway 在模型返回后记下调用了什么、烧了多少 token；Tool Adapter 在工具执行后记下结果；Worker 在拿到返回后写 StepEvent。换句话说，模型本身不会写 log，是引擎替它写。

这两个问题合起来说明：**用系统层的监测机制去判业务层的"卡住了"，判据不成立**。必须先把层拆开，再分别给判据。

### 10.2 完整分层视图：三层加一层

剥离之后的完整图景是四层，从外到内：

**第一层，业务执行层（Worker 内部）**。这是语言化、无限、引擎完全看不见的部分。"写一个函数"在这里展开成：读需求、想函数签名、写实现、跑测试、看报错、查文档、改三遍、换写法、再跑。这些都是模型内部的语言活动，引擎既不理解也不干预。业务层里"卡住了"是一种症状描述，不是引擎能读的信号。

**第二层，结构化边界**。这是强制收敛点。StepEvent、ToolCall、decision 全都是 schema 对象。任何东西要跨出 Worker 内部，必须先变成这个集里的结构化对象；变不成，就不是引擎的语言，引擎不认。这一层是控制力的真正来源，与 9.15 说的是同一件事。

**第三层，引擎机制层（Kernel）**。结构化、有限、写死。它只做一件事：读事件、查迁移表、改状态、拉 Worker、过闸。它不理解"写一个函数"是什么意思，也不需要理解。

**第四层，策略配置层（Playbook）**。阈值、规则内容、节点序列，可配。换它不用改引擎代码。它给上面三层提供参数，本身不是引擎。

层间关系：业务层的活动通过结构化边界溢出成事件；引擎层读事件；Playbook 给引擎层提供判据参数。两个监测分处两层——**watchdog 在 Kernel**，数的是引擎自己溢出到 log 的系统数字；**Model Monitor 在 Harness**，盯的是外来模型产出的序列。两者都只写事件、不带判决，消费方同为状态机与 Interceptor 漏斗（见 10.5）。

### 10.3 引擎的词汇表：三个有限集

既然引擎不理解业务，那它能做的事就是一个很小的封闭集合。把它列出来，就是引擎的全部 vocabulary：

**状态集，5 类**：Pending、Ready、Running、Suspended、Succeeded（Terminated 归入终态）。任务的整个生命周期只会在这五个值之间移动，没有第六个。

**熔断处置集，4 种**：retry（重试）、rollback（回滚）、degrade（降级）、escalate（找人）。前三种自愈，不消耗人；第四种挂起交给交互管理层。**没有第五种**——这个有限性正是 10.4 能成立的前提。

**Worker 类型集，3 类**：Orchestrator（梳理、追问、出提案）、Execution（在冻结 Spec 下干活）、Policy（只判断、说了不算）。三者都是一次性 goroutine，退出即销毁。

除此之外还有有限种事件类型（dispatched、step_completed、tool_approved、tool_executed、decision_made、anomaly_detected、progress_stalled 等）。**引擎的全部能力就是这张表，不多不少**。

### 10.4 结构化收敛的最终落点：翻译不了就 escalate

把 10.3 反过来用，就得到了困扰很久的"结构化怎么处理"的答案。

此前纠结的是"大模型给出的处置建议千奇百怪，怎么预判所有情况"。换个方向就不纠结了：**预判的对象不是外部输入，而是自己系统的有限集**。不管人或大模型想出什么主意，要求它给出的结果必须能翻译成引擎词汇表里的一个值——具体说，`action` 字段只能填那 4 个处置词之一，配合状态集和放行/拦截的取值。翻译得出来就执行，翻译不出来就直接 `escalate` 挂起交人，不是"让它再想想"。

这一条把"无限"和"有限"接了起来：模型可以天马行空地诊断（diagnosis 字段自由写），但处方必须来自我们的药典。四个补充约束：

- **参数也要受限，不只是动词**。选了 `retry` 但 `max_retries=100000` 照样把系统搞死。所以参数要有类型、白名单键、数值上限。
- **用受限生成，不是事后校验**。理想做法是在解码阶段就用 schema/grammar 限制输出，让模型根本生不出非法动作；事后 parse 失败再报错是次选。
- **沙箱跑通不等于能合并**。补丁在沙箱里测试通过之后，仍要满足 9.8 的三硬约束（可回滚、可追溯、可逆）才允许合并。沙箱证明的是"测试通过"，不是"语义正确"。
- **escalate 可能是首轮判决，不是兜底**。死规则命中"改核心文件""碰权限边界"就直接挂起（L3/L4 级），不用等大模型，更不用试三次。

### 10.5 两层监测：watchdog 与 Model Monitor 分开

**命名与归层先钉死（11-23）**：`watchdog` 专指系统级内部监测，留在 **Kernel**；大模型行为监听叫 **Model Monitor（模型监测）**，归 **Harness**——因为它随模型走、是 Model Gateway 之外的东西，带外来依赖，不是引擎自身的机制。名字用"模型"点明对象、不预设判据（"有没有进展"只是它的一种判据）；早期叫 Progress Monitor 因过于宽泛而废弃。两者是不同的东西，不再混用 watchdog 一词指代模型监测。

**watchdog（系统级 · Kernel）**：监测引擎自身健康——某个 goroutine 死了没有、状态机是不是卡在某个状态不动、事件队列是不是没人消费、资源是不是超限。它判的是"死没死"，不是"干得好不好"。所以它的阈值跟任务复杂度无关：连接断了就是断了，跟这个任务本来要跑多久没关系。这一层是确定性的、写死的、可立刻实现的。

**Model Monitor（模型侧 · Harness）**：监测模型负责的任务有没有在往前推进。它判的是"有没有进展"，而不是绝对时间或绝对次数——这正是 10.1 两个误杀问题的解法。

**协程实现（11-23 定）：一条常驻协程读 log，不是每模型调用一条。** 多个 Worker 同时在调模型，不等于要多个监测协程——所有模型产出都由 Model Gateway 写成带 `task_id` 的事件落进 log，Model Monitor 只需一条常驻协程消费 log，用 `map[taskID]` 给每个任务存一份滚动状态（最近几轮的产出、token 累计、diff 摘要等），来一条事件更新对应任务那份。多个模型并发在 log 里只是多条不同 task_id 的事件，一个消费者顺序处理不会乱。量大时按 `task_id` 哈希分片起固定几条协程、每条管一段任务——协程数跟分片数走，不跟并发模型调用数走。内存里这份 map 不违反事件溯源：它是可从 log 重放的派生状态，崩了重放即回（与 worker 的 paused 现场不同，后者不可重建才必须外化）。

**默认随模型启用（11-22 晚定稿）**：Model Monitor 不是可选插件——**只要这个任务会调用大模型，Monitor 就默认开启**。理由：模型一启用，token 就在烧、黑盒就开始转，此时"预算盯梢"和"进展盯梢"是必需的安全带，不该让人去决定装不装。真正**可插拔的是它的内部判据算法**（换算法不动引擎代码），不是 Monitor 本身。空引擎里没有模型调用，Monitor 自然也不启用。

Model Monitor 目前**只定位置和接口，内部算法留待专题研究**。已确定的接口契约：

- **输入**：log 里的模型产出序列——调用轮次、token 消耗、每轮产出的 diff、测试结果、工具调用记录。
- **输出**：一条 `progress_stalled` 事件，带指标数字，**不带判决、不过闸、不改状态**（和 `anomaly_detected` 完全对称）。
- **消费方**：状态机读到后走和熔断相同的路径——转成处置动作交 Interceptor 统一漏斗。
- **可插拔**：内部判据实现体可换，换它不动引擎代码（见上，Monitor 本身随模型默认启用）。

三条候选实现路径记在这里，标注**待研究、不要当成已定稿**：

1. **预算监控（预警优先，不是一到顶就停）**：步数、token、成本、时长的阈值，**全部是 Playbook 可配参数**——例如"单次任务不超过 5 万 token"，按任务类型配。预算是 **task 级**的：Model Gateway 每次调用写带 task_id 的 token 事件，Model Monitor 按 task_id 累计，原 worker 和它起的 Policy 烧的都算同一个 task。**越过阈值先预警、不硬停**——问题可能还没讨论完，一刀切停是误伤；持续超或到硬顶才 `pause and report` 交人。**与死循环区分**：预算只是"用了多少"，超了预警；死循环是"没进展"，才强制熔断（见第二条）。两者都归 Model Monitor、不归 watchdog，也都不进 worker 令牌（11-24 定稿，见 11.1）。
2. **摊平黑盒做无进展检测**：要求每轮模型调用后写一个结构化事件（本轮做了什么、产出 diff、测试结果、token），于是"改了五遍"在 log 里就是五条事件。判据从"次数超没超"变成"状态有没有变化"——连续几轮 diff 为空或高度相似、同一错误反复出现，才叫卡住。这个判据与任务复杂度无关，是更合理的主判据。
3. **监督模型**：语义层面的"改了但改得更差了"规则判不出来时，用一个独立的小模型读这串产出判断是不是原地打转。本质是 LLM-as-judge，但要警惕判断本身也可能出错，不能无限递归。

**业界参考做法**（非本引擎定稿）：AgentOps 领域已把监测分成 liveness（活没活）和 progress（有没有进展）两层；心跳用 dead-man switch（成功完成才报平安，沉默即失败），单纯"还在流式吐字"只证明连接没断、不足以判活；无进展检测器用状态哈希或语义相似度（常见阈值 0.85）判重复；硬顶的五项标配是最大步数、token、时长、成本、递归 spawn 深度；熔断器本身用三态（closed → open → half-open）加指数退避；失败按根因分四类——协议失败靠 schema 强制、语义失败靠输出校验、行为失败（死循环）靠硬顶、供应链失败靠沙箱和网络白名单。这些是 Model Monitor 专题研究时的现成素材。

**关键澄清：watchdog 退回系统层，不等于"它判不了就没人管"。** 这里要分清两种"判不了"：

- **watchdog 的职责边界**只在"检测"——它判断的是"引擎是不是出故障了"，这个判断它全能做完（数字比大小，没有灰色地带）。它不需要上升，因为它本来就不判处置。
- **真正需要上升大模型和人的，是处置判决环节**。异常事件（无论来自 watchdog 的 `anomaly_detected` 还是 Monitor 的 `progress_stalled`）进了 Interceptor 漏斗后：死规则能判的就地判（红线→挂起、快速道→放行）；判不了的灰色地带转 **Policy Worker** 调大模型权衡（在有限处置集里选 action + level + reason + confidence）；Policy 低置信/判不了/不可逆的，最后 **escalate 挂起交人**。

所以链路是完整的：**watchdog 只管检测系统故障 → 所有处置判决统一走漏斗 → 漏斗内部按难度分级上升到大模型、再到人**。watchdog 的"退"是职责收窄，不是链路断掉——它退出的那部分能力，恰好由 Interceptor 漏斗承接。三层兜底（死规则 → Policy → 人）一个都不少。

### 10.6 EventLog 是唯一的跨执行体交互场所

此前的统一疑问是"找 Policy Worker 要不要也走一遍写 log → 状态机 → Scheduler 拉 worker"。判据只有一条：

**当前 worker 体内能同步完成的事，就近做，不写事件；要用到另一个执行体的事，一律写 EventLog，由状态机找 Scheduler 拉起。**

熔断判决是判决链路的内嵌步骤，要同步拿结果决定继续还是挂起，所以它属于"体内"——这是 Policy Worker 可以留在 Interceptor 体内起的理由。而长耗时、独立生命周期的 Execution Worker、独立验证 Worker，才走 EventLog → Scheduler。强行把所有策略调用都改成异步两段式，代价是判决链路变重、判决期间"保持 Running"更难管。

顺带明确 EventLog 和敏捷 Backlog 的差别：两者都是"只管请求记录，不管谁来做"，但 Backlog 是可随手改、删、重排的业务资产，EventLog 是**只追加的事实源**——错了只能用补偿事件覆盖，不能改。这个差别正是"可审计、可重放"成立的前提。

### 10.7 Policy Worker 归属：Interceptor 体内的同步策略执行单元

Policy Worker 的"壳"不是进程，是契约。它装的是五样东西：input_scope 输入边界、可替换的策略后端（LLM / 规则 / 人工 / 缓存）、结构化 decision 输出契约、不变量约束（不改 state、不调工具、不决定流程）、统一审计点与失败隔离。

物理形态随意——可以在 Interceptor 体内 `go` 一个临时协程，甚至退化成一个带契约的同步函数调用。但那五样一样都不能少。**把壳去掉直接裸调大模型 API，不是省掉一层，是把这五样摊开写进了 Interceptor**，让 Kernel 的关键路径挂上一条不确定、可能超时、可能吐脏数据的外部调用。

结果返回的链路也要钉死：即使同步调用，决策也不能只在内存里传个指针。正确做法是**壳返回结构化 decision → Interceptor 写成 `decision_made` 事件 → 状态机从事件里读**。这样判决才有审计轨迹、才能回放。

**判决期间的 worker 归属（暂停优先）**：状态机发的是**暂停信号，不是 cancel**——原 worker 在循环边界写 `paused` 事件后阻塞等待判决，**它自己还活着**（详见 10.10）。任务态全程保持 `Running`，不写 Suspended（Suspended 的语义是"挂起等人"，判决期间等的是系统内部判决，没等人）。只有判出 `escalate` 真要找人时才写 Suspended、并 cancel 掉暂停中的 worker。**早期"原 worker 已退出、靠临时 worker 在跑来论证 Running"的说法作废**——那个论证把控制层的判决当成任务的干活，是错的；正确理由是"任务在等什么"：判决期间没在等人。

### 10.8 熔断判决链的四处权力边界

用四句话记住谁干什么，谁越界谁就把确定性 Kernel 变成不确定性泥潭：

- **watchdog 只检测**：数指标、写 `anomaly_detected`（带 rule_hit / metrics / last_event_id，不带 action），不生成 ESCALATE，不判案。
- **Interceptor 只建议**：写 `decision_made`，不改 state、不打补丁，不直接返回"挂起"当状态用。
- **状态机只迁移**：读事件、查迁移表、写 state。它是唯一能改 taskstore 的模块。
- **Worker 只执行**：在沙箱里试，结果回写 log。

判决必须过漏斗：死规则 → Policy → Interceptor 收口。把 anomaly 直接连到挂起、跳过漏斗，等于让 watchdog 一家独大，是此前明确否掉的方案。

### 10.9 引擎语言和点对点架构的定位

两条对外说明用的定位：

**中心编排 vs 点对点**。AWE 属于"中心编排 + 一次性执行体"，工业界的对应物是 Temporal 的 durable execution（事件溯源 + 工作流状态机 + 可销毁恢复的 worker）和 Serverless 工作流。点对点（Kafka 事件驱动、Actor 模型）更快但链路隐式、依赖成网；中心编排多了落盘和路由的延迟，换来可审计、可恢复、统一卡口、请求方与执行方解耦。操作系统也选了中心化——系统调用做唯一入口、调度器统一分发、进程上下文保存现场、内核态隔离地址空间，理由同为资源仲裁、隔离、公平、可追责；OS 同时保留 fast path（vDSO、io_uring），对应 AWE 的"体内直调"例外。

**系统动作的收敛是业界共识**。Kubernetes 里 Pod 挂了的处置就是重启、销毁重建、节点腾挪三招，和本引擎的 retry / rollback / degrade 本质相同。系统只负责把状态恢复到一个"干净、可再执行的起点"，回滚之后的新业务由下一次 Worker 执行——这句话准确描述了引擎的职责边界，可作为文档中的定稿表述。

### 10.10 熔断暂停优先：worker 的暂停、确认与销毁兜底（11-22 定稿）

> 本节是熔断机制的最终版，取代此前所有"读到异常立即 cancel"的表述。核心决策：**先暂停，判决后再决定唤醒还是销毁。**

**为什么改成暂停优先**：原方案一读到异常就 cancel 销毁，误报时白白杀死一个干得好好的 worker，只能从 log 重建、丢掉没写成事件的在途思路。暂停优先把"要不要销毁"的决定推迟到判决之后——**误报零成本**（原 worker 原样唤醒续跑），真异常仍然销毁重建。这是针对"watchdog/Monitor 可能误判"这一真实问题的解法。

**完整链路**（与 9.7 配套，9.7 写判决漏斗，本节写 worker 侧的暂停/销毁）：

1. 状态机读到异常事件（`anomaly_detected` 或 `progress_stalled`）→ 发**暂停信号**（不是 cancel），同时起定时器。
2. worker 在循环边界检查到信号 → 写 `paused` 事件 → 阻塞在 channel 上等待判决。栈和局部变量留在内存、思路不丢、不烧 token。
3. 状态机读到 `paused` 事件才认定"真停了"——**确认依据是 log 里的事件，不是 worker 嘴上说停**。task 状态全程 Running。
4. 宽限期内：Interceptor 对该 worker 名下所有 ToolCall 返回"暂缓"；Model Gateway 用 context 掐断它卡住的 API 调用。它停在原地，不产生新的不可逆副作用。
5. **谁驱动判决——Scheduler 拉一个临时 worker**（11-23 补，此前文档真空）：原 worker 阻塞在 paused channel 上、自己不能过闸；状态机只读写 taskstore、不执行。所以状态机写一条**判决请求事件** → Scheduler 拉起**临时 worker** → 由它拿处置请求过 Interceptor 漏斗（死规则 → Policy → 收口），用完销毁。**判决期间两个执行体并存**：暂停中的原 worker（等判决）+ 临时 worker（跑判决）。临时 worker 的判决结果写成 `decision_made`，状态机读它再决定唤醒还是销毁原 worker。
6. Interceptor 漏斗判决结果：
   - **放行/无异常（误报）**→ 解除暂缓 → 向 channel 发唤醒 → **原 worker 从阻塞点原样续跑**，不重建。记 `false_positive` 用于阈值调优。
   - **需处置（自愈或 escalate）**→ cancel 掉暂停中的 worker → 按 9.7 的第二类出路执行（Tool Adapter 处置 + Ready(Resume) 新 worker，或 Suspended + 处置单）。
7. **超时兜底**：定时器到仍没收到 `paused` 事件 → 重试 3 次 → 仍无确认 → 升级 cancel 强杀。判定"不配合"（卡在不可中断调用、或死循环里不看信号），走重建路径。

**判决链路的三层执行体（11-23 定稿，别混）**：① **原 worker**——暂停、等判决、放行则原样唤醒续跑；② **临时 worker**——Scheduler 拉起、驱动过闸、用完即毁；③ **Policy Worker**——临时 worker 在 Interceptor 函数体内起的**同步副手**（`go func`），调大模型出意见后返回，**不算独立 worker、不经 Scheduler**。只有前两个是执行体，第三个是函数内的策略调用。这也解释了判决期间 task 为何保持 Running：确实有临时 worker 在干活，且没在等人。

**定时器时长与重试次数写死、不可配**：这是引擎的自我保护机制，属于宪法级，不进 Playbook。可配的是业务阈值（如单次 5 万 token），两者严格区分。

**worker 级只有三个物理事实**：`running` / `paused` / `exited`。调用模型、等工具都是 running 的内部动作，不单列——引擎不在那些点做任何决策。这三个不进 taskstore、不查迁移表、无状态机；读 log 即可推出（最后一条是 `paused` 且无后续恢复事件 → 停在暂停）。**与 task 的五类治理状态严格区分**：后者有迁移表、可审计；前者只是"这个 goroutine 跑着、停着、还是没了"。

**paused 只用于短判决窗口**：等的是系统判决（秒级、有硬超时），现场留内存值得暂停。**L3/L4 等人不用 paused**——时长不可控（L4 更是隔日冷静期），按"挂起零消耗"销毁 worker、现场外化到 `context_checkpoint`，将来新 worker 读它续跑。两者区别在"等多久、现场放哪"，不在"都停了"。

**和操作系统阻塞队列的对应**（这是方案的背书）：OS 里线程等事件时调用阻塞原语，内核把寄存器/栈指针存进线程控制块，把它从运行队列挪进**等待队列**——线程没被销毁、现场还在内存、不占 CPU。事件到了挪回就绪队列，恢复上下文从下一条指令原样继续。AWE 的 paused 就是这件事：阻塞在 channel、现场在内存、唤醒原样续。`paused` 事件对应 OS 存上下文那个动作；强杀对应 SIGKILL。**注意 OS 有两个队列**：等待队列（还活着的原 worker 在等判决）和就绪队列（新任务/重建任务在等调度），别混——唤醒走前者，重建走后者。

**为什么 Go 不做"任意点冻结"**：OS 能在任意指令处冻结是因为它拥有硬件上下文（拍下寄存器、地址空间不动）。Go 的 goroutine 栈由 runtime 管理、跑在共享线程上，应用层没有 API 拍下它的栈再装回去；C 语言同样做不到（堆、文件描述符、锁、进行中的系统调用无法安全冻结；Linux 的 CRIU 能做进程级快照，但代价是整进程内存，不是轻量 goroutine）。**但我们不需要任意点冻结**——worker 本来分轮循环，每轮结束就是天然安全点，在那里用 channel 阻塞暂停，Go 做得很好。语言选择不是瓶颈。

**摊平黑盒是个权衡旋钮，不是越细越好**：让模型每轮交付都落 log，既服务 Monitor 的进展判断，也服务销毁后的恢复（落得越细，恢复越接近原样、丢的在途思路越少）。但拆到每个 token、每次内部尝试都记就是过度管理——打断连贯性、增延迟、污染上下文。合适粒度是"模型自然的交付边界"（一次调用返回、一次工具结果）。**冷知识**：暂停优先降低了"恢复"对这个粒度的要求（多数情况不销毁、不重建），所以摊平深度可以按 Monitor 的实际需要往下调，不必为了恢复而过度记录。这条是 10.5 候选判据的补充约束，仍属待研究范围。

---

### 10.11 协程的三条判据与辅助执行体归类（11-23 定稿）

这一节回答一个反复冒出来的问题：某个辅助功能该做成常驻协程、一次性协程，还是带模型的协程？判据只有三条，按职责对号入座即可。

**判据一：要持续监听就常驻。** 状态机（听 log）、Scheduler（听 Ready）、watchdog（听 timer）、Model Monitor（听模型产出事件）、InteractionGateway（听单据信号）都是常驻协程——它们的信号源什么时候来不确定，必须一直醒着。常驻不等于浪费：goroutine 阻塞在 select 上时只有几 KB 栈、不占 CPU。

**判据二：干一次活就一次性。** Execution / Orchestrator Worker、判决用的临时 worker 都是拉起、干活、退出。它们随任务生灭，不常驻。

**判据三：要跨"语言 → 结构化"的边界就带模型。** 这是最容易被忽略的一条：**Intake Agent 和 Policy Worker 是同一种东西**——都是带模型的、一次性的"翻译协程"。Intake 站在入口，把人的模糊需求翻成冻结的 TaskSpec；Policy 站在闸门内，把灰色判断翻成结构化的 decision。都只输出结构化结果、都不自己改状态、都干完就退。差别只在站的位置：一个在流程入口，一个在 Interceptor 体内。**架构规律：凡是要跨语言层到结构化层的边界，就需要一个带模型的执行体**——入口一个、闸门一个，别的位置不需要。

**InteractionGateway 的归类**：它同时符合判据一（常驻监听），但不符合判据三（不带模型、不翻译，只投影）——所以它是纯记账的常驻协程，不是 Worker，也不带模型。它管的是 PendingInteractionStore 这一整张表的生命周期（建单、通知、销账、去重），不是"写一次单据"的临时工，所以不采用一次性协程；真要做成一次性，就得另有一个常驻角色来听信号并拉它，等于把常驻层挪了个位置，没省掉。

**一句话收口**：持续监听 → 常驻协程；干一次活 → 一次性协程；跨语言到结构化 → 带模型协程。三条判据覆盖全部辅助执行体，不必逐个争论。

---

## 十一、上下文、读授权与业界对标（11-24 定稿）

### 11.1 能力令牌：读授权一次签发、范围内反复用

承接 9.13 的读请求规则。`input_scope` 在**读**这条线上的落地形态是**能力令牌**（capability grant）：

- **签发**：worker 构造时 Interceptor 按 Playbook 的 input_scope 签一张令牌 `{可读白名单, 只读}`，生命周期跟 worker、销毁即失效。**令牌内容签发时定死，worker 只有使用权、不可修改**（11-25 补）——它是 Interceptor 签的只读凭证，worker 拿不到改它的权力。**令牌里不带预算**（11-24 修正）——预算是 task 级的运行时状态，不是 worker 的授权属性；把它塞进令牌会导致"问题还没讨论完就被单 worker 的预算硬停"，属于误伤。
- **放行**：范围内反复读（read(A)、read(B)、再 read(A)）只做一句轻校验——"资源在不在白名单里"。不重新定级、不写 decision_made、不找人。模型"没看清反复读"属于这类，完全不拦。
- **两种拦截**：① scope 变了（请求资源超出白名单）→ 拒绝或重新申请；② 带了写操作（不在只读令牌范围内）→ 走完整 L1-L4 分级。**预算不属于令牌的拦截项**，归 Model Monitor（下段）。

**读侧的两类检查必须分开（11-25 定稿）**：

| | 构造时连接授权（一次性） | 每次读文件的范围校验（反复） |
|---|---|---|
| 何时 | worker 连模型之前，只过一次 | 每次 read tool_use 请求 |
| 查什么 | worker 合法性、模型后端、**scope 数据能否发给该后端（出境红线）** | 目标资源在不在令牌白名单里 |
| 结果 | 通道打通，此后聊天不再过闸；令牌内容不可更改 | 范围内轻校验放行，越界才拦 |
| 危险在哪 | 危险不在"连模型"这个动作本身，在**连的时候带出去什么数据**——私有代码 × 云端模型才是要判的组合；scope 全是本地、连本地模型则零风险可直接放 | 越权读到不该看的内容 |

**为什么这样分**：把"能不能连、能连哪个后端"的判断前置到构造时一次做完，之后通道内的往返不再过闸——相当于一次握手、反复通信。而读文件的范围校验是每笔独立的，因为每次请求的目标资源不同。两者不是同一套检查的不同时点，是两套不同的问题：前者管**数据出境**，后者管**越权读取**。

**明确边界**：调模型本身无副作用（文字进、文字出），走 Model Gateway、**不走状态机**；模型输出的 `tool_use` 才过闸——读请求过令牌校验、写请求走 L1-L4 分级。**读请求本身不写 log**（只在内存里走函数调用），写进 log 的是"读到了什么、得出什么结论"这些事实（见 11.3a 跨 worker 复用）。过闸始终是 worker 在调用栈上同步调 Interceptor，不是写事件绕状态机（见 9.13）。**工具/写操作那一块暂不展开**，Execution Worker 职责保持"编码 / 测试 / 执行"。


**为什么预算不进令牌**：预算/token 是 **task 级**的运行时量——Model Gateway 每次调用写带 task_id 的 token 事件，Model Monitor 按 task_id 累计，原 worker 和它起的各个 Policy 烧的 token 全记在同一个 task 账上。worker 是一次性、会反复重建的（每轮问答一个新 worker），把预算绑在 worker 上，账本就散了；绑在 task 上才能管住总量。

**预算与死循环是两种信号，都由 Model Monitor 处理（11-24 定稿）**：

| 信号 | 判据 | 动作 | 理由 |
|---|---|---|---|
| **超预算** | task 累计 token / 步数 / 成本 / 时长越过阈值（Playbook 可配） | **预警**，不硬停——写事件提醒，可继续跑；持续超或到硬顶才 `pause and report` 交人 | 问题可能还没讨论完，一刀切停是误伤 |
| **死循环** | 连续几轮无实质进展（diff 空/高度相似、同一错误反复） | **强制停**——熔断，交人 | 这是真的卡住，多等无益 |

两者都归 Model Monitor，不归 watchdog（watchdog 只管引擎自身健康），也不进 Interceptor 令牌。硬顶阈值 Playbook 可配，但"超预算预警、死循环强停"这条处置逻辑是机制。

**为什么令牌机制本身成立**：如果每次读都过完整闸门，成本不可接受；能力令牌把 Interceptor 从"每次审"缩成"发令牌 + 越界时拦"，安全边界不丢、开销近零。这是业界 capability-based security 的标准思路。

### 11.2 模型自主读取：引擎不预组装大包

**三类 worker 统一**：Orchestrator / Execution / Policy 拿到的都是"**本次硬性需求 + 可用资源索引**"，大背景留在 Harness 的存储里（EventLog、Playbook、架构文档、代码库），模型按需自己读。

**为什么不让引擎组装好塞进去**（"注入式"不采用）：  
- 裁剪本身就是**有损的信息变换**——引擎猜着塞，丢的正是模型判断需要的东西；
- 每次组装 + 传递一堆上下文是**纯冗余成本**；
- 模型光靠一点信息做不了判断——人看那么点也会一头雾水，凭什么要求模型做。

**Policy 的上下文也走这条路**：它是 Interceptor 体内的一次性同步副手，调模型不过闸（走 Model Gateway）；若需背景，用自己那张读令牌按 11.1 自主读，不由 Interceptor 预注入。**代价**：一旦允许自主读，Policy 从"调一次就返回"的工具循环体，生命周期变长——靠 11.1 的预算上限兜底，读太多轮熔断交人。

**"外来"不等于"跨执行体"**：模型输出是外来的、不可信，必须过 Interceptor——但过闸是 Worker 在栈上**同步调函数**，不是写事件让状态机转发。只有需要另一个执行体的事才走 EventLog→Scheduler（见 10.9 判据）。

**一次模型调用的信息包里有什么**（回答"光给一个需求怎么做判断"）：四块——① 本次硬性需求；② 可用资源索引（有哪些文档/代码库/知识库、路径或 ID）；③ Playbook 里的角色规矩和分级规则；④ 续问时才有的 checkpoint 原思路 + 人的回答。稳定不变的部分（系统指令、工具定义）放请求最前走 prompt 缓存，大背景留 Harness 存储不动，模型按需自己读（见 11.3 引用式传递）。

### 11.2a raise_inquiry 的字段契约（追问单数据源）

**适用范围**：下面这套"讨论 → 追问 → DraftSpec → 冻结"是 **Playbook 里定义的一条 flow**（Discussion Task 的节点序列），不是所有任务必经——没有讨论节点的 flow 根本不走这套。readiness 三值与三阶段是这条 flow 内的规则：进了追问才强制填、引擎查写死映射表分流；换条 flow 可以有别的推进方式，引擎机制不变。

和 6.3 的 `decision_made` 对称，`raise_inquiry` 是**追问单的唯一数据源**——Worker 销毁前必须把"问什么"落成事件，否则 InteractionGateway 无从拼单。

**两个字段分开**：推进只看 `readiness`（枚举状态），置信度 `confidence` 退为辅助——它对人有用（判断信不信、要不要附缺口）、对模型给结论有用，但**不决定往下走哪条路**。

| 字段 | 作用 |
|---|---|
| **`readiness`** | **推进依据**。三值枚举：`still_exploring`（还在探索）/ `ready_to_confirm`（可以给选项了）/ `ready_to_freeze`（可以写规范草案了）。模型每轮讨论结束必须填，引擎按它分流 |
| `confidence` | 模型自报的置信度，**辅助字段**：附在单据上帮人判断、低时附"还缺什么"，但不推进流程 |
| `content` | **原文主体，一字不改删减**——探索期是模型的一句猜测/缺口说明、人的一句大白话回答；填在字段里，全文进 log |
| `options[]` | **仅 `ready_to_confirm` 时有**。候选项列表，每项含 `label`（选项文字）+ `reason`（理由）。探索期（`still_exploring`）此字段为空 |
| `recommended` | `options[]` 里模型推荐项，`ready_to_confirm` 时有，人不必须采纳 |
| `request_id` / `idempotency_key` | 幂等键，防重复建单、防重复执行 |
| `task_id` + `resource_refs` | 定位任务 + 背景引用（真相源在 log，单据只放引用） |

**外壳与信箱**：单据是一层薄结构外壳（request_id / task_id / request_type / readiness）+ 原文主体；传输一律走 EventLog 这个信箱——模型的问题原文写进 `raise_inquiry`，人的回答原文经 Gateway 外部口写进 `inquiry_answered`，新 worker 读 log 续。不修改删减原文，也不存在绕过 log 的人模型私聊。

**readiness 怎么来、引擎怎么用（"衡量"机制的落点）**：

- **模型侧**：每轮讨论结束在输出 schema 里**强制填 `readiness` 三选一**，填不出=没定型。它内部怎么衡量是黑盒，但 interview-me 给了一个可检验的自评测试可用：**"我能不能预测人对我接下来三个问题的反应？"**——能预测说明懂了，不能说明还缺根本性的东西。这是行为测试，比自报数字靠谱；interview-me 还要求多轮仍预测不了就退一步、不硬磨。
- **引擎侧**：读 `readiness` 查**写死的规则表**分流——`still_exploring` → 继续原文往返（一次一个开放问题 + 附猜测，不给选项）；`ready_to_confirm` → 切选项模式建确认单（选项 + 理由 + 推荐）；`ready_to_freeze` → 写 DraftSpec 交人。
- **为什么模型填状态不算"决定流程"**：这和置信度是同一个套路——模型自报一个值，引擎拿它查硬编码规则决定下一步。模型只是填字段、不执行动作，跟"模型报这段 ToolCall 是 L4、Interceptor 决定拦不拦"同理。宪法（模型不决定流程）没破。

**三阶段交互（调和"选项 vs 开放式"的冲突）**：

1. **探索期**（`still_exploring`）：一次一个开放式问题、附模型的猜测和缺口说明，**传原文、不给选项**——此时人还不知道自己要什么，列选项是在扩大搜索，提问才是在收窄（业界 interview-me skill 的判据）。
2. **权衡期**（`ready_to_confirm`）：人已在几个方向间取舍、或人说"你看着办"，才给**选项 + 每项理由 + 推荐项**，人做选择题。
3. **定型期**（`ready_to_freeze`）：模型复述意图成 DraftSpec，**人明确 yes 才 Locked**——'sounds good'、'whatever you think is best'、沉默后一句'行吧'都不算。模型填 `ready_to_freeze` 只是"请把草案给人看"，**不是模型自己冻结**。这条修正了旧表述"高于高阈值→模型自决直接推进"的越界——高阈值只让模型能推进到产出草案，**最后定型权永远在人**。

**续命型挂起的收尾**：Worker 写完 `raise_inquiry` 还要写 `checkpoint_saved`（context_checkpoint），恢复要接回原思路；人的回答以 `inquiry_answered` 经 Gateway 进 log，新 worker 读它并入本次需求重新装配上下文——不是"接上次的对话"（模型无状态）。

### 11.3 上下文四来源与引用式传递

一次模型调用能拿到的上下文有四个来源：

| 来源 | 内容 | 位置 |
|---|---|---|
| ① Playbook / Skill | 角色、规矩、L1-L4 分级规则 | 已有 |
| ② EventLog 重放 | 任务走过哪、之前定过什么 | 已有 |
| ③ taskstore | 冻结 Spec、续命型 context_checkpoint | 已有 |
| ④ **按需检索** | 代码库、项目文档、知识库 | 两块补齐：对外的**检索适配器** + 对内的**上下文装配器**（见 11.3a）；两者都只给索引不给全文 |

**引用式传递**：账本存全量、喂模型的是索引（task id / 当前节点 / event id / 文件路径），模型需要细节时自己用 `read` 工具取。配合三招省钱：**稳定前缀**（系统指令、工具定义）走 prompt 缓存；**长历史压摘要**只留近期原文；**原文按需取**。全量只存一次，传输的永远是小包——"存储量爆炸"的担心不成立。

**双轨保真**：任何信息都走两条轨——**结构化轨道**（窄、确定：level / 幂等键 / tool_name，给机器读）+ **原文轨道**（宽、完整：人的原话、模型完整产出，一字不漏进 log，给人看和恢复）。信息丢失只发生在"抽取"那一步，但原文一直在，所以没真丢。真正要防的是三点：字段抽太宽、单据藏原文、摊平拆太碎（见 10.10 摊平是权衡旋钮）。

### 11.3a 两个上下文组件：上下文装配器与检索适配器（11-25 定稿）

11.2 / 11.3 里"上下文从哪来、怎么拼"是隐含的，拆成两个 Harness 组件显式化。**两者遵守同一个模式：给目录不给全文**——只给模型索引和少量信息，全文让模型按需自己取；这是"传索引不传全文"（11.3）在两个方向的落地，不退回被作废的注入式。

**一、两块的区别在来源和时序，不在模式**：

| | 上下文装配器 | 检索适配器 |
|---|---|---|
| 归属 | Harness | Harness（Tool Adapter 的一种） |
| 时序 | **调用模型之前**——喂给模型第一口 | **调用模型之后**——模型说"我要查"才触发 |
| 来源 | 本 task 账本：EventLog 重放 / taskstore 快照 / Playbook 规则 | 外部海量库：代码库 / 项目文档 / 向量库 |
| 干什么 | 重放提取已知结论、长历史压摘要、稳定前缀走缓存，拼成这一轮的小包 | 按本次需求**动态召回**候选索引（文件/段落引用 + 一句摘要），不是全文 |
| 产出给谁 | 需求 + 已知结论 + 引用索引 → 模型 | 候选索引 → 模型；模型挑出要读的，走读令牌取全文 |
| 解决什么 | **跨轮复用**：不让下一个 worker 重读、重推理 | **按需补查**：不让模型在海量库里瞎翻、一次读海量 |

**命名理由**：装配器叫"装配"是因为它确实在做组装（重放 + 压缩 + 缓存 + 拼包），产物里的目录只是其中一部分，叫"索引"反而盖不住它干的活；检索适配器产物就是一份索引目录，叫"索引适配器 / 检索适配器"都对，呈现层命名不重要。

**二、一次 worker 里的时序**（模型在一个 worker 内被反复调用，不是一次）：

1. worker 起来 → **上下文装配器**从账本装配小包 → 模型第 1 次调用，看到"已知什么 + 需求 + 引用"；
2. 模型发现不够 → 输出"我要查 XX 资料" → **检索适配器**从外部库召回候选索引 → 回喂模型；
3. 模型第 2 次调用，看候选挑出"读这几份" → 走 11.1 读令牌校验 → 取全文回喂；
4. 循环直到模型出结论，或触发挂起/熔断。

**装配器在调用前铺底，检索适配器在调用中补给**——一个管"进来时已知什么"，一个管"过程中要补查什么"，不冲突。

**三、跨 worker 复用（回答"每轮新 worker 会不会每次重读同一份文件"）**：

- **知识不在 worker 里，在账本里**。worker 读过什么、得出什么结论，写成 log 事件（读事件 + 结论摘要 + 原文引用 ref）。新 worker 起来重放 log，拿到的是"已积累的上下文"——结论直接用，不重读原文、不重复推理；只有需要确切措辞时才按 ref 定点取那一段。
- **三层省法**：① 结论进 log → 消除重复推理；② 原文留 Harness 存储、log 只存引用 → 消除重复传输；③ 稳定前缀（系统指令 / 角色规矩 / 工具定义）走 Model Gateway 的 prompt cache → 消除重复编码（这层的开销不在工具调用，在模型每次重新处理那几万 token 前缀）。
- **每次讨论都是新 worker + 全新模型调用（模型无状态）**：这是 AWE 与"同一个对话窗口连续聊"最容易被混的一点，必须分清——**这种类比不成立**。在 AWE 里，人和模型的一轮讨论走完就 `raise_inquiry` + checkpoint 挂起、worker 自己 return 销毁；人答回来，Scheduler 拉**新 worker**、构造时重签令牌、装配器从账本重放重新拼包，**再调一次全新的模型**——不是接上次的对话（模型无状态，没有跨调用的记忆），这是 11.2a 第 902 行、场景四第 11/14 步已定的口径。所以"轮次"在 AWE 里不是"同一 worker 内你一言我一语"，而是"挂起—恢复—新 worker"的一次完整往返。worker 唯一不换的例外是**熔断判决窗口**（10.10：原 worker 只在 paused 上阻塞等判决，误判唤醒原样续跑）；其余跨轮必重建。
- **那为什么还不重读**：正因为连续性不靠 worker 存活、也不靠模型记忆，全靠上面两条——结论进 log（新 worker 重放直接拿结论）、原文留 ref（要确切措辞才定点取）。**"每次都重启"恰恰是这三层的存在理由**，不是反例：模型每轮失忆，才必须把知识外置到账本；worker 每轮重建，才必须把结论写进 log。谁要是把上下文只存在 worker 内存或模型会话里，一挂起就全丢了。

**四、边界（守住宪法）**：

- **归属 Harness**：装配器压历史要调模型，走 Model Gateway；Kernel 纯机制不能干这类活。检索适配器是 Tool Adapter 的一种，对接外部存储。
- **执行形态：worker 栈上的同步函数调用，不是协程**（11-25 补）。用 10.11 三条判据套：都不持续监听（非 10.11 常驻协程）；都不独立调度、不写事件、不跨执行体（非一次性协程）；装配器即使调模型也只是经 Model Gateway 取摘要文本，不是"语言→结构化"翻译（非带模型协程）。所以两者都由 worker 主动发起、同步等待返回，跟 worker 调 Interceptor 过闸、调 read 工具是同一种调用方式——不需要自己的执行体，也不写 log（log 记的是"读过什么、得出什么结论"这些事实，不是"调过一次装配函数"这个动作）。**图里的 `log → CA`、`RET → MG` 是数据流箭头，不代表起了新协程**——别看见箭头就以为是新 worker。
- **两者都不写 decision_made、不决定流程**——只决定"给模型看什么"。一旦它们开始判断"这一步该不该走"，就突破了 Kernel 的权力边界（见 10.8 四处权力边界）。
- **两块不合并**：虽同是"给目录"，但一个对内的账本、一个对外的库，数据源和生命周期都不同；合并会让一个组件背两套数据源，边界糊掉。
- **与能力令牌是上下游**：令牌定"这个 worker 能读哪些库"（大边界），检索在边界内召回候选（精定位），取全文时再过一次令牌轻校验（11.1）。
- **检索后端可按规模替换**：背景就几份固定文档时，静态索引 + grep 就够，不必上向量库；规模上来再换成向量库 + 重排。检索适配器是接口，换后端不动自主读取那套——所以它不是现在必须实现的，但**接口要预留**。

### 11.4 业界对标与 A/B 两层定位

**为什么这套设计不是"退化"**：把 AWE 和市面工具放在同一层对比，机制是**同构**的——

| AWE 的叫法 | 市面对应物 |
|---|---|
| EventLog 只追加 + 重放 + 幂等键 | Temporal 的 History 重放；LangGraph 要求副作用幂等 |
| 挂起零消耗（等人就销毁 worker、现场外化） | Temporal 的 wait_condition 等 Signal（等待持久化，不占进程） |
| decision_made + 审批单投影 | LangGraph 的 interrupt() + Command(resume)；n8n 的 Wait + resume URL |
| Playbook YAML 定义节点序列 | Dify 的 DAG + YAML DSL |
| 状态机 + 迁移表，模型不决定流程 | 业界主流 "Workflow 定骨架、Agent 管局部决策" |

三种工具的定位：**Dify / n8n** 做步骤编排（快、轻，适合 A 层）；**LangGraph** 做有状态的图 + 人工介入；**Temporal** 做 durable execution（崩溃重放、长流程等待，OpenAI Codex 用它跑等审批好几天的 agent）。

**A/B 两层定位**（回答"为什么要自己做 A"）：  
- **A 层 = 步骤编排**：人定步骤、引擎按步走。有现成工具，自己做是为了推演理解 + 获得讲述权（无代码成本），不是重复造轮子的错误。
- **B 层 = 模型不可信时的治理**：闸门、分级、物理隔离、可审计、可恢复——这是 AWE 的原创贡献，现成工具只提供原语（interrupt / wait_condition），不替你决定"什么时候卡、审什么、谁判断"。

**判断是不是弯路的唯一标准**：跟业界验证过的做法是同构 / 特化 / 相反。同构（如 EventLog≈History）和特化（B 层治理）都不算落后；只有"相反且说不出为什么反过来更好"才是真弯路。**对新设计的纪律**：每块心里要有个业界对照物的名字；说不出名字的（如暂停重试 3 次、Policy 壳第五项契约、四类挂起现场分类）标成"自创待实现验证"，不当定稿讲——面试时说"为解决某问题暂时这么设计，方案都是暂定"即可。

**Model Gateway 定位**：所有模型使用的统一入口（选后端 + 调用），动作型、文本型调用都走它。**调模型不过闸 ≠ 不过 Gateway**——两者是两回事。
