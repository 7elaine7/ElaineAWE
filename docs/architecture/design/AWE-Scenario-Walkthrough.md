# AWE 场景全流程详解

> 用途：按**业务场景**从头到尾走一遍，每一步谁输入、谁输出、具体干什么都列清楚，直接照着画流程图。
> 术语：操作 EventLog 一律写"写 log / 读 log"；操作 TaskStore 一律写"写/读 taskstore 的 X 字段"；规则叫"迁移表"。

## 通用约定（所有场景共用，先记住这三条）

1. **任何模块都不直接写 taskstore**，只能写 log。
2. **只有状态机能写 taskstore**：它读 log → 查迁移表 → 写对应字段。
3. **状态是算出来的**：新 state = 迁移表(当前 state + 新事件)。log 里没有状态，只有事件（动词）；taskstore 的 state 字段才是状态（形容词）。

taskstore 每条记录的字段：`state`、`snapshot`、`step`、`elapsed`、`last_event_id`。

4. **InteractionGateway（交互管理层）是 Harness 里对接人的常驻协程**，维护 PendingInteractionStore。凡场景里出现"状态机发信号 → 建单/销账"，执行写入的都是它——状态机只写 taskstore、只发信号，自己不写单据。它的实质是一条常驻 goroutine：收到信号 → 拿 id 回 log 读判决结果 → 按 request_id 幂等写单据 → 通知人 → 销账，全程不带模型、不翻译、只投影。不叫 PendingMonitor（Monitor 一词归 watchdog 和 Model Monitor）。

**分层与协程判据（11-23）**：Kernel = 纯机制（watchdog 在此）；Harness = 一切外来的东西（Model Gateway / Tool Adapter / InteractionGateway / Model Monitor / 三个 store）；Worker Pool 独立层。持续监听 → 常驻协程，干一次活 → 一次性协程，跨语言到结构化 → 带模型协程（Intake 与 Policy 同类）。

---

## 场景一：正常业务流（一句话需求 → 写代码 → 返回结果，全程不挂起）

| 步 | 模块 | 输入 | 输出 | 具体动作 |
|---|---|---|---|---|
| 1 | **Event Gateway** | 原始事件（GitHub webhook / 定时器 / 审批回调 / 一句话需求） | 标准事件写进 log | 外部口：验签、去重（查同 identity_key）、规范化成标准 event_type；非结构化输入先转 Intake Agent 提取成结构化。内部口：赋流水号、去重 |
| 2 | **Router** | 读 log 里的新事件 | TaskSeed（任务种子） | 查 Playbook 的事件→流程映射表（纯查表，无模型），确定触发哪条 flow |
| 3 | **Validator** | TaskSeed | 合法 TaskSpec → 写 log:task_created → 状态机据此物化成 Execution Task（分配全局唯一 task_id） | 一次性校验：schema 字段齐不齐、引用的 Skill 存不存在、scope 有没有越界。不合法 → 写拒绝事件进 log，任务不往下走 |
| 4 | **状态机** | 读 log 里的"任务创建"事件 | 状态迁移决策 | 查迁移表：Pending → Ready。写 taskstore 的 state=Ready |
| 5 | **Scheduler** | 被"有 Ready 任务"信号叫醒；读 taskstore 找 state=Ready 的任务 | 任务投进 ready channel / 执行 channel | 从就绪队列取任务，看有没有空闲工位（带缓冲 channel 当令牌），投出去。**只搬砖，不改状态**。写 log：dispatched |
| 6 | **状态机** | 读 log 里的 dispatched | — | 查迁移表：Ready → Running。写 taskstore 的 state=Running |
| 7 | **Worker** | 从执行 channel 领到任务；构造时 Interceptor 签发读令牌 `{可读白名单, 只读}`（不含预算）；加载节点引用的 Skill | 本次需求 + 可用资源索引（不是预组装的大包） | goroutine 循环开始。**模型自主读取**（11-24）：大背景留在 Harness，模型按需读；令牌内反复读只轻校验，越界（scope 变了/带写）才拦。"越权字段在序列化前就删掉"——物理隔离，不在 prompt 里写"请不要看"。预算由 Model Monitor 按 task 级监控，不进令牌 |
| 8 | **Interceptor** | Worker 的 ToolCall（调模型也算一次） | 放行 / 拦截 + 写 log:decision_made | 查分级：① 死规则命中即定级（不调模型）；② 灰色地带转 Policy Worker，它调大模型把建议等级**返回给 Interceptor**（Policy 不写 log、不执行）；③ **Interceptor 统一写 log**：decision_made（含 level / decision_source=hard_rule\|policy / reason / 幂等键）；④ L3/L4 扣下走挂起，其余放行。**Model Gateway 只选模型不写分级 log** |
| 9 | **Model Gateway → 模型 API** | 放行后的调用 | 模型返回的文本 | Gateway 按策略选后端（本地小模型省钱 / 云端大模型保质量 / 敏感只准本地）。模型推理吐文本（function calling 直出结构化 tool_use）。**原路返回**：模型 API → Gateway → Worker（代理进出都过它） |
| 10 | **Worker（解析回写）** | 模型返回的文本 | StepEvent 或新的 tool_use | 判断返回类型：是 tool_use → 再过 Interceptor 走 Tool Adapter 执行；是结果 → 写 log：step_completed（含 task_id、step、result、tokens、files_changed）。**Worker 不写 taskstore** |
| 11 | **状态机** | 读 log 里的 step_completed | — | 查迁移表：Running + step_completed → 推进下一步或 Succeeded。写 taskstore 的 state 和 step 字段 |
| 12 | **回到第 5 步** | — | — | 还有下一个节点 → Scheduler 再派；Succeeded → 经 Tool Adapter 回写业务层（如 Backlog 标记 Done），任务结束 |

**三条收敛口**：① 只有状态机改 taskstore；② 只有 Worker 调模型且必经 Interceptor；③ 所有模块都写 log，但没人对 log 做 UPDATE/DELETE。

---

## 场景二：L3/L4 审批挂起 → 恢复（最核心的演示主线）

前半段和场景一的 1~7 步完全相同，从第 8 步分叉：

| 步 | 模块 | 输入 | 输出 | 具体动作 |
|---|---|---|---|---|
| 8' | **Interceptor** | Worker 要调 `git_push`（L3/L4） | 写 log:decision_made + 返回 blocked + 取消 context | 死规则命中 L3/L4：① **写 log：`decision_made`（level=L3/L4, decision_source=hard_rule, reason, 幂等键；**11-24 定稿**还要带被拦 ToolCall 的 tool_name / params / 目标 / 幂等键）——这条既是审批/挂起触发事件，也是 log 里唯一记录"审什么"的事件，是审批单的唯一数据源**；② 不执行工具（所以没有 tool_approved/tool_executed）；③ **同步返回 `blocked` + 取消 context 给 Worker**（Worker 就阻塞在这次 ToolCall 上，这就是停下的信号，**不绕状态机**） |
| 9' | **Worker（销毁前）** | 收到的 blocked 决定 | 写 log:checkpoint_saved | 把自己当前的推理上下文、执行到哪一步、幂等键、last_event_id 打包成 context_checkpoint，**写成独立一条 `checkpoint_saved` 事件进 log**。这是续命型挂起的刚需——不打包恢复就接不上。**审批事件(8')和现场事件(9')是两条 log，不是一个** |
| 10' | **Worker** | 收到的取消 context | goroutine 退出 | 存完现场后**自己 return 退出**（Go 无法强杀 goroutine，Interceptor 只能发信号，Worker 自己退）。零算力/零 token 占用 |
| 11' | **状态机** | 读 log 里的 decision_made(L3/L4) + checkpoint_saved 两条 | — | 查迁移表 → 写 taskstore 的 state=Suspended；把 checkpoint_saved 里的 context_checkpoint 搬进 snapshot 字段；step/elapsed/last_event_id 各写各的。**分字段写，不是揉成一个大字段**。状态机是异步读 log 的记账者，**不直接给 worker 发信号** |
| 12' | **InteractionGateway** | 状态机发来的 Suspended 信号（带 decision_made 的 id） | 审批单 | 拿 id 读 log 里那条 `decision_made`，从里面同时取出"审什么"（tool_name / params / 目标）和"为什么审"（level / reason / decision_source），拼成审批单写进 PendingInteractionStore + 通知人（人在这里看到"要推送代码，批不批？"）。**单据只放引用不放内容**：tool_call_ref / context_ref / idempotency_key，真相源在 log。状态机只发信号、不自己写单据 |
| 13' | **人（系统外）** | 读审批界面呈现的审批单 | 点"批准"这个动作 | 人在系统边界外，**不直接写 log、也不直接改单据**。点批准 → 审批系统发回调给 Event Gateway（顺手可沉淀规则："这类操作算 L3"→ 写回 Playbook 分级表） |
| 13a' | **Event Gateway** | 审批回调（外部口） | 写 log:approval_granted | **外部口验签**（确认来源合法）+ **按 approval_request_id 去重**（重复回调只处理一次）+ 规范化 → 写 `approval_granted` 进 log。**写 log 的是 Gateway**，代人落成事实 |
| 14' | **状态机** | 读 log 里的 approval_granted | — | 查迁移表 → 写 taskstore 的 state=Ready(Resume) → **再发一个销账信号**给交互管理层（含 approval_request_id） |
| 14a' | **交互管理层** | 状态机发来的销账信号 | 审批单销账 | 按 approval_request_id 找到那张单，把 PendingInteractionStore 里的状态 `pending → approved`（归档）。**这是写 log 之后单独一步，不是 Gateway 写 log 时顺手改的** |
| 15' | **Scheduler** | 被唤醒 | 任务投给**新 Worker** | 从就绪队列取任务派发（原来的 goroutine 早销毁了） |
| 16' | **新 Worker** | 读 taskstore 的 snapshot 字段 + 从 last_event_id 读 log 增量 | 恢复的执行现场 | 读 snapshot 知道从哪续；重放增量补齐挂起期间的其他事件；带幂等键重新执行 git_push |
| 17' | **Tool Adapter** | 幂等键 | 跳过重复执行 | 认出幂等键已存在 → 直接返回上次结果，不重复 push。**幂等键 = task_id + step_seq** |
| 18' | 接场景一第 10 步 | — | — | 写 StepEvent，继续往后 |

**要点**：挂起和恢复走同一个机制；恢复不是"直接唤醒旧 worker"，而是**决策事件重新进 log → 状态机改状态 → Scheduler 派新 worker**。四种挂起（L3/L4/追问/出境/熔断）共用这条恢复通道，只是"等人看什么、恢复事件叫什么"不同。

**⚠ 停 worker 的信号来自谁（L3/L4 审批 vs 熔断，别混）**：

| 场景 | worker 当时在干嘛 | 信号谁发、发什么 |
|---|---|---|
| **L3/L4 审批**（ToolCall 过闸） | **同步阻塞在 Interceptor 的这次 ToolCall 上** | **Interceptor 直接返回 `blocked` + cancel context**——worker 本来就在这次调用的栈上等结果，返回值即信号，**不绕状态机**。等人不可控，直接销毁 |
| **熔断**（worker 自由跑） | 在循环里干活，不在任何闸门调用栈上 | **状态机**读 log → 发**暂停信号** → worker 写 paused 阻塞等判决 → 放行唤醒原 worker / 需处置才 cancel 销毁（11-22 暂停优先） |
| **人工强杀** | 在循环里干活 | 状态机发 cancel → worker 在安全点 return |

三场景都是 worker **自己配合**（Go 不能强杀 goroutine），差别在信号内容与路径：过闸走**同步返回值**（直接销毁），熔断走**状态机的暂停信号**（先停后判），人工强杀走**状态机的 cancel**。状态机永远是**异步读 log 的记账者**，L3/L4 审批时不直接给 worker 发信号。

**⚠ 审批后：写 log 与销账是两件事、有先后（11-21 补）**：

| | 谁做 | 什么时候 | 改什么 |
|---|---|---|---|
| 写 log | **Event Gateway**（外部口） | 审批回调进来那一刻 | log 追加 `approval_granted` |
| 销审批单 | **交互管理层** | 状态机**之后**发销账信号才做 | PendingInteractionStore 里 `pending → approved` |

人（系统外）**既不直接写 log、也不直接改单据**——点批准只是发一个回调。Gateway 验签+按 `approval_request_id` 去重后写 log（代人落成事实）；状态机读到后改 `Ready` + 发销账信号；交互管理层按 request_id 幂等销账；Scheduler 最后派新 Worker。

**为什么不先改单再补 log**：单据是投影、log 是真相源。先把决定落成不可改的事实，状态机据此翻状态，最后才投影到单据——反序会出现"单子显示已批、系统却没收到决定"的不一致。`approval_request_id` 贯穿全程，Gateway 按它去重、交互层按它幂等销账，所以重复点批准也不会重复审批或重复恢复。

---

## 场景三：熔断 → 暂停 worker → Interceptor 漏斗 → 唤醒或销毁（11-22 暂停优先版）

> **架构回归宪法**：熔断不再是专属机制，判决复用 Interceptor 那一个漏斗（和场景一的 ToolCall 安检同一套），无 Diagnosing 态。
> **11-22 定稿暂停优先**：先暂停 worker、判决后再决定——放行/误报就唤醒原 worker 原样续跑（零重建），需处置才 cancel 销毁、新 worker 从 log 重放。task 全程 Running，不进 Suspended。详见引擎文档 10.10。

| 步 | 模块 | 输入 | 输出 | 具体动作 |
|---|---|---|---|---|
| 1 | **watchdog（系统级）** | 周期性读 log | 系统指标（队列长度、goroutine 存活、状态滞留时长、资源占用、log 写失败率） | **定时轮询**（不是订阅——要抓的"停滞"恰恰是没事件）。业务指标（迭代/token/耗时/改动量）归场景七的 Model Monitor。它只有指标，没有状态 |
| 2 | **watchdog（检测层：触发阈值）** | 系统指标超阈值（如队列积压、状态滞留超时） | 写 log：**anomaly_detected**（带指标，**不带判决、不过闸**） | 阈值写死在 watchdog 内，命中=确认异常。**只报数、不判案、不暂停、不改状态**；写的是事实不是判决，没有外部副作用所以不过闸 |
| 3 | **状态机** | 读 log 里的 anomaly_detected | 暂停信号 + 处置请求 | 查迁移表 → **发暂停信号**（不是 cancel）+ **起定时器**（写死不可配）；把异常转成处置请求过漏斗。task 状态全程 Running，不写 Suspended |
| 4 | **Worker（原）** | 收到暂停信号 | 写 log: `paused` | **在循环边界写 paused 事件后阻塞等待判决**——现场与思路留内存、不烧 token。状态机读到 paused 才认定真停了（确认靠 log 事件，不靠嘴说）。Go 不能强杀 goroutine，这是协作式暂停 |
| 4.5 | **状态机 → Scheduler → 临时 worker**（11-23 补，此前文档真空） | 状态机读到 paused 确认 | 临时 worker 驱动判决 | 原 worker 阻塞着、过不了闸；状态机只读写 taskstore、不执行。所以状态机写**判决请求事件** → Scheduler 拉**临时 worker** → 由它拿处置请求去过 Interceptor 漏斗，**用完即毁**。判决期间两执行体并存：暂停的原 worker + 跑判决的临时 worker |
| 5 | **Interceptor（统一漏斗 · 死规则层）** | 处置请求的结构化字段（临时 worker 带来） | 放行 / 挂起 or 往下传 | **死规则先判**：命中红线（不可逆）→ 挂起；命中快速道（如队列积压→降级、Worker 超时未退→重启）→ 处置；判无异常 → 放行唤醒原 worker。**都不调大模型** |
| 6 | **Interceptor → Policy Worker（大模型层）** | 死规则未命中的灰色地带 | 处置意见：action + level + reason + confidence | 死规则没解决才转 Policy Worker——直连 Model Gateway（不过闸、不派单）。**只给意见、把结果返回 Interceptor，不写 log** |
| 7 | **Interceptor（收口）** | 死规则命中 or Policy 返回 | 写 log：**decision_made**（含 decision_source=hard_rule\|policy、disposition、幂等键）+ 执行 | **Interceptor 统一写一条**，和场景一的分级完全同构；再据此放行或挂起 |
| 8-0 | **分叉 0：放行/误报**（disposition=none） | Interceptor 判定无异常 | 唤醒原 worker | **解除 ToolCall 暂缓 → 向 paused 的 channel 发唤醒 → 原 worker 从阻塞点原样续跑**，零重建、思路不丢、不经过 Scheduler。记 `false_positive` 供阈值调优 |
| 8A | **分叉 A：自愈**（rollback/retry/degrade） | Interceptor 判自愈 | Tool Adapter 执行 → 状态机写 Ready(Resume) | **先 cancel 掉暂停中的 worker** → 回滚/重试/降级是真实外部副作用（调 git/模型），必须过闸；由 Tool Adapter 执行 → 状态机写 `state=Ready(Resume)` → Scheduler **新起 Worker** → **不消耗人** |
| 8B | **分叉 B：挂起找人**（escalate / 判不了 / 低置信 / 不可逆） | Interceptor 挂起 | 处置单 | **先 cancel 掉暂停中的 worker** → 状态机写 `state=Suspended` → 交互管理层生成熔断处置单进 PendingInteractionStore |
| 8C | **分叉 C：暂停超时兜底** | 定时器到仍未收到 paused | cancel 强杀 | 重试 3 次仍无确认 → 判定"不配合"（卡在不可中断调用/死循环不看信号）→ 升级 cancel 强杀 → 新 worker 从 log 重放。**时长与次数写死不可配** |
| 9B | **人** | 读处置单 | 继续 / 回滚 / 终止 | 决策事件写 log（经 Gateway 外部口） |
| 10B | **状态机 → Scheduler** | 读 log 里的决策事件 | — | 走和场景二 14'~18' 完全相同的恢复通道 |

**漏斗统一**：判决主体从"熔断专属 Policy 诊断"改成 **Interceptor**——死规则、Policy、人兜底这三样安检里本来就有，熔断直接复用，不另起炉灶。区别在**输入源和驱动者**：安检输入是 Worker 自己的 ToolCall、由那个 worker 驱动；熔断输入是状态机转出的处置请求、由 **Scheduler 另起的临时 worker** 驱动。**漏斗同一个，进去的东西和拿它进去的人不同**。

**三层执行体别混（11-23 补）**：① 原 worker——暂停、等判决、放行则原样唤醒续跑；② 临时 worker——Scheduler 拉起、驱动过闸、用完即毁；③ Policy Worker——临时 worker 在 Interceptor 体内起的**同步副手**（go func），调大模型出意见后返回，不算独立 worker、不经 Scheduler。只有前两个是执行体，第三个是函数内的策略调用。

**为什么要有 Policy 这一层**：熔断阈值本就易触发，每次都找人 = 审批洪水 = 验证税。死规则解决大部分，Policy 过滤灰色地带，只把真正需要人的送上去。

**硬边界**：自愈动作必须可逆 + 可追溯 + 可回滚；不可逆动作（删数据、对外发布）永远走人——判断错了也不灾难。

**暂停触发链（11-22 暂停优先定稿）**：watchdog 只写事件（不过闸）→ 状态机发**暂停信号** + 起定时器 → Worker 写 `paused` 事件后阻塞等判决 → 放行则唤醒原 worker 原样续跑、需处置才 cancel 销毁 → 超时未确认重试 3 次后强杀。**task 全程 Running**；worker 级 paused 是物理事实（不进 taskstore、无状态机）。watchdog 既不停 worker 也不改状态。

**宽限期内的副作用冻结**：暂停期间该 worker 名下所有 ToolCall 由 Interceptor 返回"暂缓"，卡住的 model API 由 Gateway 用 context 掐断——它停在原地不产生新的不可逆操作。这是 OS 等待队列思路：现场在内存、唤醒后原样续，代价是这段内存占用（短、有硬超时）。

**worker 三状态**：`running` / `paused` / `exited`，物理事实，不进 taskstore、无迁移表；读 log 可推（最后一条 paused 且无恢复事件 → 停着）。paused 只用于短判决窗口；L3/L4 等人仍走销毁 + 现场外化，不用 paused。

**watchdog 退回系统层后谁还管**：watchdog 的检测全是数字比大小、没有灰色地带，不需要上升；真正上升大模型（Policy 权衡处置）和人（escalate 挂起）的是**漏斗的判决环节**——死规则→Policy→人三层兜底一个不少。业务指标（迭代/token/耗时/改动量）和预算顶由场景七的 Model Monitor 负责，不用 watchdog 误判。

**不采用**：`Diagnosing` 中间态 + Policy Worker 专属两级诊断。它把判决又拆出一套专属流程，违背机制复用；判决统一到 Interceptor。

---

## 场景四：需求追问 Inquiry → 冻结 Spec

| 步 | 模块 | 输入 | 输出 | 具体动作 |
|---|---|---|---|---|
| 1 | **Scheduler → Orchestrator Worker** | 讨论节点 + 本次需求 + 资源索引 | — | 拉起 worker；同时 **Interceptor 在构造时签发读令牌** `{可读白名单, 只读}`（不含预算），生命周期跟 worker |
| 2 | **Worker → Model Gateway** | 需求 + 索引 + Playbook 规则 | 模型的 tool_use: read(file) | 联网调模型（不过闸）；模型判断信息不足，申请读项目文档 |
| 3 | **Interceptor → Tool Adapter** | 读请求 read(file) | 白名单内的文档内容 | 过闸：令牌轻校验——在白名单+只读就放行，范围内反复读**不重复定级**；越界两种（scope 变了/带写）才拦：拒绝或转写分级。Tool Adapter 按授权范围只返回允许的内容。预算不在此处——Model Monitor 按 task 级监控，超预算预警、死循环才熔断 |
| 4 | **Model Gateway → Worker** | 读到的文档 + 需求 | 每轮输出 | 模型每轮强制填 **`readiness` 三选一**（`still_exploring` 还在探索 / `ready_to_confirm` 可给选项 / `ready_to_freeze` 可写草案）+ `confidence`（**辅助**，帮人判断和附缺口，不推进流程）+ 原文。引擎读 readiness 查写死规则分流；模型填的是自报状态、不是决定流程 |
| 5 | **Worker** | readiness 结论 | 写 log：raise_inquiry + checkpoint_saved | 按阶段写：`still_exploring` → 原文问题 + 猜测 + 缺口说明（**options[] 为空**，一次只问一个）；`ready_to_confirm` → options[](label+reason) + recommended；`ready_to_freeze` → DraftSpec。通用字段：readiness / confidence / content(原文一字不改) / 幂等键 / request_id / task_id+资源引用。checkpoint_saved 带 context_checkpoint（续命型） |
| 6 | **Worker** | 写完两条 log | — | 自己在安全点 return（挂起零消耗）。**挂起时不拉新 worker**——等人时间不可控，不能占着协程 |
| 7 | **状态机** | 读 log 的 raise_inquiry + checkpoint_saved | — | 写 taskstore 的 state=Suspended；snapshot 填 context_checkpoint |
| 8 | **InteractionGateway** | 状态机的 Suspended 信号 | 追问单 | 拿 id 回 log 读 raise_inquiry（这次问什么）→ 按 request_id 幂等写追问单进 PendingInteractionStore（pending）→ 通知人。单据=薄外壳+原文主体一字不改；**探索期呈现原文问题+猜测+缺口，权衡期才呈现选项+理由+推荐** |
| 9 | **人** | 读追问单，回答"POST /submit" | 写 log：inquiry_answered | 经 Gateway 外部口验签+去重后写 log；人不直接写 log 或单据 |
| 10 | **状态机 → Scheduler** | 读 log 的 inquiry_answered | — | state=Ready(Resume) → 发销账信号（单据 pending 改 answered）→ **这时才**拉新 **Orchestrator Worker**（续问属 Discussion Task） |
| 11 | **新 Orchestrator Worker** | 读 snapshot + log 增量（含人的回答） | 继续追问 | 构造时**重签一张读令牌**；把人的回答并入本次需求、重新装配上下文再调模型——**不是接上次的对话**（模型无状态）。按 readiness 循环：探索→确认→`ready_to_freeze` 产出 DraftSpec |
| 12 | **人（Locked）** | DraftSpec | 冻结 Spec | 模型填 `ready_to_freeze` 只是"请把草案给人看"，**人明确 yes 才 Locked**（sounds good/放权/沉默都不算）→ 规格冻结只读，写 log（经 Gateway 验签）。**模型不能自己冻结**。后续 Execution Task 只能按冻结 Spec 干活 |

> **时序图**：见《AWE-Mermaid图集.md》图 20（完整时序，含读授权/令牌/越界拦截，参与者含 actor 人、Interceptor、Tool Adapter、InteractionGateway、Event Gateway）。**每一轮问答都走完整挂起-恢复**——人回答的时间不可控，worker 不能空等；且人在系统外，回答必须经 Event Gateway 外部口变成事件进 log。不存在"AI 和人讨论完再一次性返回"，因为人不是 worker 能直接调的函数（11-24 定稿）。
>
> **本场景的读授权（11-24）**：Orchestrator 和续问的新 Worker 若需项目背景（代码库、文档），走**能力令牌自主读**——worker 构造时 Interceptor 签发 `{可读白名单, 只读}`（不含预算），范围内反复读只做轻校验，不重复定级；越界（scope 变了/带写）才拦，判断在 Interceptor、执行范围限制在 Tool Adapter。**预算归 Model Monitor 按 task_id 累计**（原 worker 及其起的 Policy 烧的都算同一 task）——超预算只预警、死循环才熔断（见引擎文档 11.1 / 11.2）。不是引擎提前组装好塞进去。
>
> **人的回答怎么传回模型**：不是"续上上次的对话"——模型无状态。新 worker 读 checkpoint（原思路）+ log 增量（人的回答），把回答并入本次硬性需求重新装配上下文，再走一遍"调模型→按需读→出结论"的循环。授权随新 worker 自动重签，人不用再介入。
>
> **三阶段交互（11-24 定稿，见引擎 11.2a）**：推进只看模型每轮强制填的 `readiness` 三值，`confidence` 只是辅助字段（帮人判断、附缺口），不推进流程。① **探索期** `still_exploring`：一次一个开放问题+猜测+缺口，**传原文不给选项**——人还不知道自己要什么时列选项=扩大搜索（业界 interview-me skill 判据）；② **权衡期** `ready_to_confirm`：人已在几个方向取舍、或说"你看着办"，才给选项+理由+推荐；③ **定型期** `ready_to_freeze`：DraftSpec 要**人明确 yes 才 Locked**，模型不能自己冻结——修正了旧"高置信度模型自决"的越界。模型填 readiness 不算决定流程：它自报状态、引擎查写死规则分流，和置信度同一个套路。单据一律=薄结构外壳+原文主体一字不改，走 EventLog 信箱。

---

## 场景五：跨任务依赖解锁（A 完成 → B 就绪）

| 步 | 模块 | 输入 | 输出 | 具体动作 |
|---|---|---|---|---|
| 1 | **Worker（任务 A）** | 干完一步 | 写 log：step_completed / A Succeeded | 结果写进 log |
| 2 | **状态机** | 读 log | — | 算 A 的 state=Succeeded；同时检查 Playbook 里 B 的依赖条件（"A 完成后 B 可跑"）是否满足 |
| 3 | **状态机** | 依赖满足 | — | 写 taskstore 里 B 记录的 state=Waiting → Ready（**靠 task_id 定位是哪条记录**） |
| 4 | **Scheduler** | 被 Ready 信号叫醒 | 派 B | 从就绪队列取 B 派发 |

**多任务靠 task_id 隔离**：log 里每条事件带 task_id，taskstore 每个 task 一条记录（按 task_id 索引）。task_id 全局唯一、**永不复用**——因为幂等键 = task_id + step_seq，复用会导致历史事件混淆和幂等误杀。

---

## 场景六：存储增长与归档（不是事件流，是运维规则）

| 存储 | 增长 | 处理 |
|---|---|---|
| log | 一直涨，不能删（真相源） | 分层：在线库留活跃窗口（近期 N 天），老的归档冷存储，需要时再查 |
| taskstore | 只存活跃 + 近期任务 | 完成很久的当前态归档 |
| snapshot 字段 | **不累积** | 挂起时填、恢复时读、读完状态机清空 |

---

## 场景七：模型监测（Model Monitor）—— 接口定稿，内部判据待研究

> **内部判据未定稿，接口与归层已定稿**。11-23 定：Model Monitor 归 Harness（随模型走、是 Model Gateway 之外的东西），watchdog 留 Kernel。内部判据（怎么判"没进展"）留待专题研究，详见《AWE-引擎详细设计.md》10.5。

**为什么单独占一个场景**：场景三的熔断判的是"系统/资源异常"，由 watchdog 数 log 里的指标触发。但"模型在黑盒里反复改、原地打转"是业务层的症状——任务本身有复杂度差异，不能用固定的时间/次数判，否则误杀。而且模型干活时不写 log，是 Model Gateway / Tool Adapter 在它返回后写。所以这一层不能靠 watchdog，需要一个独立的、可插拔的监听单元。

**已确定的接口契约**：

| 项 | 定稿内容 |
|---|---|
| 名字 | **Model Monitor（模型监测）**，归 Harness；watchdog 是系统级监测、留 Kernel，两者严格分开。旧名 Progress Monitor 因过于宽泛已废弃 |
| 归层 | **Harness**——随模型走、带外来依赖，不是引擎自身的机制 |
| 协程实现 | **一条常驻协程读 log**，用 `map[taskID]` 按任务分桶存滚动状态，不是每个模型调用一条协程；量大按 task_id 分片，协程数随分片数不随并发数 |
| 启用条件 | **任务调用模型即默认开启**——不是可选插件。用模型就有 token 在烧、黑盒在转，预算和进展盯梢是自带的安全带。空引擎不调模型，Monitor 不启用 |
| 输入 | log 里的模型产出序列：调用轮次、token、每轮 diff、测试结果、工具调用（每条都带 task_id） |
| 输出 | `progress_stalled` 事件，**带指标、不带判决、不过闸、不改状态**（与 anomaly_detected 对称） |
| 消费方 | 状态机读到后，**走和场景三完全相同的一条路**：转成处置动作交 Interceptor 统一漏斗 |
| 可插拔 | **内部判据算法**可换（换它不动引擎代码）；Monitor 本身随模型默认启用，不可选 |
| 预算阈值 | **Playbook 可配**，不写死在代码里——如"单次任务不超过 5 万 token"，按任务类型分别配置 |

**链路骨架**（与场景三对称，只是触发源不同）：

1. 模型在 Worker 内部干活 → Model Gateway / Tool Adapter 把产出落到 log（模型本身不写 log）
2. Model Monitor 读产出序列 → 判"没有实质进展" → 写 `progress_stalled`（只报数，不判案）
3. 状态机读到 → **发暂停信号 + 起定时器**（同场景三的暂停优先）→ Worker 写 paused 阻塞等判决，task 全程 Running
4. 状态机转成处置请求 → **Interceptor 统一漏斗**（死规则 → Policy Worker → 收口写 decision_made）
5. 放行/误报 → 唤醒原 worker 原样续跑；自愈（retry/rollback/degrade）→ cancel 暂停中的 worker → Tool Adapter 执行 → Ready(Resume) → 新 Worker；挂起（escalate）→ cancel → Suspended → 处置单 → 人决策；超时未确认 → 重试 3 次 → 强杀重建

**待研究时再填的三条候选判据**（不要当定稿）：① 预算监控——步数/token/成本/时长阈值，**Playbook 可配**（如单次≤5万token），**按 task 级累计**；越过阈值**先预警不硬停**（问题可能没讨论完），持续超或到硬顶才 `pause and report` 交人；归 Model Monitor、不归 watchdog、**不进 worker 令牌**；② 摊平黑盒做无进展检测——每轮写结构化事件，用状态哈希或相似度判重复，判据与任务复杂度无关，连续无进展=死循环→**强制熔断**（与超预算的预警分开）；③ 监督模型——小模型 LLM-as-judge 判语义退化，但不能无限递归。业界 AgentOps 的做法（liveness vs progress 分层、dead-man switch 心跳、三态熔断、失败四分类）作为素材记在引擎文档 10.5，非本引擎定稿。

---

## 画图检查清单

- [ ] 有没有画出"**只有状态机写 taskstore**"这条收敛口？
- [ ] 挂起场景有没有体现"Worker 自己退出、新 Worker 读 snapshot 续跑"？
- [ ] 恢复是不是画成"**决策事件重新进 log → 状态机 → Scheduler → 新 Worker**"，而不是直接唤醒旧 worker？
- [ ] **Interceptor 是不是画成统一漏斗（三类请求）**：读请求→scope 授权、写请求→L1-L4 分级、熔断→处置，统一写 decision_made？而不是只会定级的保安？（11-24 定稿，见引擎 9.13）
- [ ] **读请求有没有过闸**：模型发的 read 是不是先过 Interceptor 判授权、再由 Tool Adapter 按范围执行？有没有画成模型直接读 Tool Adapter（错）？"调模型不过闸"和"模型输出的读请求要过闸"是不是分开了？
- [ ] **能力令牌**有没有体现：worker 构造时一次签发 `{可读白名单, 只读}`（不含预算），范围内反复读只轻校验、不重复定级，只有 scope 变了/带写操作才拦？（11-24 第十五次更新，预算已移出，见引擎 11.1）
- [ ] 预算是不是 task 级归 Model Monitor、**超预算预警不硬停**、死循环才强制熔断？（不要画成"到预算就停"，会误伤未讨论完的问题）
- [ ] watchdog 是不是定时轮询（虚线 timer）+ 写 log：**anomaly_detected**，只带**系统级指标**（队列/goroutine/状态滞留/资源），不带业务指标（迭代/token/耗时/改动量，那些归 Monitor）？且不直接找人、不暂停、不改状态？
- [ ] **暂停优先链**有没有画出：状态机发**暂停信号**+起定时器 → Worker 写 `paused` 事件后阻塞 → 放行则唤醒原 worker 原样续跑、需处置才 cancel 销毁 → 超时重试 3 次强杀？（11-22 定稿，见 10.10；不是发取消信号直接销毁，task 全程 Running 不写 Suspended）
- [ ] watchdog 是不是**只检测**（写 anomaly_detected、不过闸、不判案），判决交给 Interceptor？**watchdog 与 Model Monitor 是否分开画成两个源**，没有把"模型原地打转"也算到 watchdog 头上？
- [ ] 熔断有没有画出"状态机把异常转成**处置动作**过 Interceptor 统一漏斗"，和场景一的安检用同一个闸门？
- [ ] 闸门内死规则先判、没命中才转 Policy Worker 出意见、"死规则能解决就不找大模型"有没有体现？
- [ ] Interceptor 是不是统一收口写 decision_made（含 disposition）？Policy Worker 是不是只给意见不写 log？
- [ ] Policy Worker 是不是"顾问咨询"（直连 Model Gateway、不过闸、只给意见不写 log），不是 Scheduler 派单？它若需上下文是不是用自己的读令牌自主读，而不是引擎预注入？（11-24，见引擎 11.2）
- [ ] 上下文是不是"模型自主读"：传的是本次需求 + 资源索引，大背景留在 Harness？有没有画成引擎组装大包塞给模型（注入式，不采用）？
- [ ] 自愈（rollback/retry/degrade）是不是画成过闸后 Tool Adapter 执行 → Ready(Resume) 新 Worker；挂起（escalate）走处置单？
- [ ] 指标是不是只在 log 的 anomaly_detected 里（没打包进 snapshot）？snapshot 是不是只放 AI 上下文？
- [ ] Worker 是不是画成一次性的：退出即销毁，恢复统一由 Scheduler 新起？取消 ≠ 挂起（熔断 snapshot 留空）？
- [ ] 所有"指向状态机的线"是不是标注了"经 log 触发"（而不是直连调用）？
- [ ] 对内对外事件是不是都进了 Gateway 的两个通道？
- [ ] 审批单/追问单是不是"状态机发信号 → InteractionGateway 写入 PendingInteractionStore → 通知人"，而不是状态机自己写单据？
- [ ] L3/L4 的 decision_made 是不是**既带判决又带被拦 ToolCall 内容**（tool_name/params/目标/幂等键）——它是 log 里唯一记录"审什么"的事件、审批单的唯一数据源？审批单是不是只放引用（tool_call_ref/context_ref/幂等键）不复制内容？
- [ ] 审批后是不是 Gateway 写 approval_granted、状态机发销账信号、交互管理层改单 pending→approved 三分开？有没有画成人直接写 log 或直接改单据（错）？
- [ ] 同一调用栈内的放行/拦截走"函数返回值"（不画信号线）；只有跨栈/跨时间的挂起恢复才画状态机信号线？

## 快速记忆：一个公式 + 两条铁律 + 三条收敛口

- **公式**：新 state = 迁移表(当前 state + 新事件)
- **铁律1**：任何模块只写 log，不直接写 taskstore
- **铁律2**：只有状态机读 log、写 taskstore
- **收敛口1**：只有状态机改状态
- **收敛口2**：只有 Worker 调模型，调模型本身不过闸（走 Model Gateway）；模型输出的请求才过 Interceptor——读走 scope 令牌授权、写走 L1-L4 分级（11-24 修正）
- **收敛口3**：所有模块写 log，但没人对 log 做 UPDATE/DELETE
- **有限集（11-22）**：状态 5 / 处置 4 / Worker 3——引擎的全部词汇表，翻译不了的输入一律 escalate
- **熔断暂停优先（11-22）**：先暂停不先销毁——放行/误报唤醒原 worker 原样续跑（零重建），需处置才 cancel 重建；超时重试 3 次强杀（机制写死不可配）
- **worker 三状态（11-22）**：running / paused / exited 是物理事实，不进 taskstore、无状态机；paused 只用于短判决窗口，L3/L4 等人仍走销毁
- **状态看"在等什么"（11-22）**：Suspended = 等人；判决期间等系统内部判决 → 保持 Running。task 状态与 worker 存活是两回事
- **两层监测（11-23 定名归层）**：watchdog 管系统级内部监测、留 Kernel；Model Monitor 管模型行为、归 Harness，随模型默认启用、阈值 Playbook 可配；一条常驻协程读 log 按 task_id 分桶，都只报数不判案，共用 Interceptor 漏斗
- **分层判据（11-23）**：Kernel = 纯机制 · Harness = 一切外来的东西（含三个 store）· Worker Pool 独立层
- **三条协程判据（11-23）**：持续监听 → 常驻 · 干一次活 → 一次性 · 跨语言到结构化 → 带模型（Intake 与 Policy 同类）
- **InteractionGateway（11-23）**：Harness 对接人的常驻协程，维护 PendingInteractionStore；收信号 → 读 log → 幂等写单据 → 通知 → 销账，不带模型
- **decision_made 是审批单唯一数据源（11-24）**：L3/L4 时它既带判决（level/reason/幂等键）又带被拦 ToolCall 内容（tool_name/params/目标）——不放行就没有 tool_approved/executed，Worker 立即销毁，不带上就没人知道"审什么"。单据只放引用、真相源在 log；checkpoint 只服务恢复
- **L1-L4 分级（11-24 回归原始定义）**：L1 有先例可回滚→AI 自动执行；L2 中等风险→AI 拍+人抽查；L3 价值判断/方向原则→人拍；L4 不可逆/影响面大→人+会签（隔日冷静期/二次确认）。**L3/L4 都要人批**；分级是 Playbook 可配策略，引擎只认"判几级、要不要挂起"
- **判不了往上升（11-22）**：watchdog 检测无灰色地带；上升大模型（Policy）和人（escalate）发生在漏斗的判决环节，死规则→Policy→人三层兜底
- **权力边界（11-22）**：watchdog 只检测 · Interceptor 只建议 · 状态机只迁移 · Worker 只执行
- **Interceptor 统一漏斗（11-24）**：三类请求同一个门——读→scope 授权 / 写→L1-L4 分级 / 熔断→处置，统一写 decision_made。不是只会定级的保安；过闸是栈上同步调函数，不绕状态机
- **能力令牌（11-24，第十五次更新移除预算）**：读授权一次签发 `{可读白名单, 只读}`，范围内反复读只轻校验；只有 scope 变了 / 带写操作才拦（业界叫 capability grant）。**三类 worker 都带**（含 Execution），构造时由 Interceptor 按 Playbook 的 input_scope 按角色分别签——Policy 例外：它在闸门体内同步起、不经 Scheduler
- **预算不在令牌（11-24）**：预算/token 是 **task 级**（Model Gateway 按 task_id 记、Monitor 按 task_id 累计，原 worker 及其 Policy 同一账）；**超预算预警不硬停**、死循环才强制熔断，都归 Model Monitor，不进令牌不归 watchdog
- **推进看 readiness 不是置信度（11-24 十六次更新）**：模型每轮强制填 `readiness` 三值（探索/确认/冻结），引擎查写死规则分流；`confidence` 降为辅助（帮人判断+附缺口，不推进）。三阶段：探索期传原文+猜测、**不给选项**（此时选项=扩大搜索）；权衡期给选项+理由+推荐；定型期 DraftSpec 要**人明确 yes 才 Locked**，模型不能自己冻结。单据=薄外壳+原文一字不改，走 EventLog 信箱。续问拉**新 Orchestrator worker**
- **模型自主读取（11-24）**：传本次需求 + 资源索引，大背景留 Harness，模型按需读；不采用注入式（引擎猜好塞进去）——裁剪有损、传递冗余、一点信息做不了判断
- **双轨保真**：窄字段给机器（level/幂等键）+ 宽原文进 log（一字不漏）；丢失只在抽取那一步，原文一直在
- **业界对标（11-24）**：同构 / 特化 / 相反三分法——同构和特化不算落后，只有"相反且说不出理由"是弯路；没对照物的深度细节标"待实现验证"，不作为定稿讲。A 层（步骤编排）有现成工具，B 层（模型不可信时的治理）是原创贡献
