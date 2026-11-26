# 系统架构设计说明书：Agentic Workflow Engine (AWE)

版本：v2.4（对齐 11-25 定稿，替换 v2.3「画图终极定稿版」）  
核心理念：基于操作系统机制，以 **绝对确定的引擎（Kernel）+ 静态约束配置（Playbook）** 治理大模型（Worker）的随机性。引擎不理解业务，只提供机制；业务以配置注入；模型只在一次性的 worker 里干活，没有流程决定权。

---

## 一、架构哲学：机制与策略分离

| 层 | 定位 | 内容 | 能不能调模型 |
|---|---|---|---|
| **Kernel**（宪法） | 纯机制，硬编码 | 状态机、Router、Validator、Scheduler、Interceptor、watchdog。读事件、查迁移表、改状态、拉 worker、过闸 | **不调模型、不碰外界** |
| **Playbook**（法律） | 静态配置（YAML） | 节点序列、分级决策、readiness 分流规则、熔断策略、input_scope、Scope白名单、约束、Skill 引用 | 否 |
| **Worker Pool**（执行体） | 一次性 goroutine | Orchestrator（讨论/追问/出提案）、Execution（干活 执行）、Policy（闸门咨询顾问，只判不执行） | **模型唯一存在的地方** |
| **Harness**（基础设施） | 一切外来的东西 | Model Gateway、Tool Adapter、InteractionGateway、Model Monitor、上下文装配器、三个 store | 对接模型与工具 |

四条红线：**Kernel 不调模型**；**模型不决定流程**（只自报 readiness、只建议 decision，引擎查写死规则分流）；**worker 一次性**（退出即销毁，跨轮重建）；**EventLog 是唯一真相源**。

## 二、核心模块交互

**入口层**：Event Gateway——验签、去重、规范化（原始动作 → 标准 `event_type`），分外部口（人审批/追问回答/webhook/定时器）与内部口（Scheduler/worker/Interceptor/watchdog）。

**Kernel**：  
- **Router**：`map[事件类型]流程名` 纯字典，查表派 flow。
- **TaskSpecValidator**：Schema 兜底 + 权限校验，产出合法 TaskSpec 写 `task_created`。
- **State Machine**：读 log、查**写死的迁移表**、写 taskstore 的 state/snapshot/step 字段。唯一的 taskstore 写入者。
- **Scheduler**：扫 `state=Ready` 的 task，处理依赖解锁，投递 channel；不改写状态。
- **Interceptor**：**统一决策漏斗**——读授权、写分级、熔断处置三类请求进同一个门，统一写 `decision_made`。

**Worker Pool**：Orchestrator / Execution / Policy 三类；Policy 是 Interceptor 体内起的同步咨询副手（`go func`），不经 Scheduler、不算独立执行体。

**Harness**：  
- **Model Gateway** 与 **Tool Adapter 并列**（非包含关系）：前者对接模型（路由、缓存、记账），后者对接工具与检索，**内含检索适配**（索引，非全文）。
- **InteractionGateway**：对PendingInteractionStore的日常维护，对接人，常驻协程监听状态机信号→读 log→幂等写单据→通知→销账。
- **Model Monitor**：对大模型的实时监控，读 log 里模型产出序列判有无进展，写 `progress_stalled`（只报症状、不判决）。
- **上下文装配器**：worker 调模型前，从本 task 账本装配「需求 + 已知结论 + 引用索引」小包。
- **三个 store**：EventLog（只追加真相源，信息中转站，**分散写、开放读**）、taskstore（状态投影，**只有状态机写、开放读**）、PendingInteractionStore（审批/追问/处置单）。

**两层监测，命名严格区分**：  
**watchdog** 在 Kernel，定时轮询 log 的**系统级指标**（队列长度、goroutine 存活、状态滞留、资源占用），写 `anomaly_detected`（只带指标、不判决）。  
**Model Monitor** 在 Harness，管**模型行为**（无进展、反复失败、烧钱），写 `progress_stalled`。两者都只检测，判决统一交 Interceptor 闸门。

## 三、核心机制与关键设计

> **机制与策略**：引擎提供的是通用机制（状态机与迁移表、挂起恢复、Interceptor 统一漏斗、幂等与审计）；而"一条 flow 有哪些节点、分几级、各级怎么处理、阈值多少"都是 **Playbook 里的静态策略**，可随时改，引擎机制不依赖其具体内容。下面标【机制】的是写死的，标【策略】的是可配置的。

**1.【机制】全系统只有一套 5 类状态**：Pending / Ready / Running / Suspended / Succeeded（Cancelled 归终态）。讨论、追问只是 `task_type` 不同，走同一套状态机；不再有 Discussion Task / Inquiry Task 各自的状态。一条 flow 的一次实例化 = 一个 task；一个节点 = 一个 step（worker 写 `step_completed`，状态机数事件对照节点数，未到末步保持 Running 自环、到末步迁 Succeeded）。

**2.【策略】规格冻结与三层推进**：以 **Playbook 配置的一条颗粒度为Story的 flow为例**（节点序列 + Gate 条件）—— 引擎提供通用的讨论节点、挂起恢复和 Gate 校验能力，"要不要先讨论、分几个阶段、什么条件算冻结"都是业务配置。举例：Discussion 节点讨论出 DraftSpec → **人明确 yes 才 Locked**（sounds good / 放权 / 沉默都不算）→ 才生成 Execution Task，Spec 冻结只读。追问的 readiness 三态与三阶段是这条 flow 里的做法：探索期一次一个开放问题、传原文不给选项；权衡期给选项+理由+推荐；定型期 DraftSpec 交人确认。其中**三值枚举与"值→分流"的映射表写死在引擎**（保证模型只自报状态、不决定流程），但阶段怎么划分、用不用这条 flow 属策略。`confidence` 只是辅助字段，不推进流程。

**3.【机制】统一挂起与零消耗**：人工审批、追问、出境拦截、熔断 escalate 都归 Suspended。触发时 worker 把 `context_checkpoint` 写 log、安全点 return、销毁 goroutine；状态机写 Suspended + snapshot。**人答/批完后拉新 worker**（重签令牌、从账本重放重新装配上下文、再调一次全新模型——不是接上次的对话，模型无状态）。

**4.【策略】决策分级**：**分级类别与各级含义是 Playbook 里的可配策略**，可随时增删改，引擎机制不依赖具体分了几级——引擎只认结构化结果（`level` + 要不要挂起），不认 "L1/L2/L3/L4" 这几个词本身。一种典型配置：L1 有先例可回滚→AI 自动执行；L2 中等风险→AI 拍+人抽查；L3 价值判断→人拍；L4 不可逆/影响面大→人+会签/冷静期（L3/L4 都要人批）。

**5.【机制】统一漏斗与审批单数据契约**：任何写操作必须过 Interceptor、按判决结果决定放不放行、统一写 `decision_made`进Eventlog。`decision_made` 携带被拦 ToolCall 内容（tool_name/params/目标/幂等键），是审批单唯一数据源；checkpoint 只服务恢复。自动放行的三条底线（可回滚、可追溯、可逆）也是引擎安全底线，不随分级策略改变。

**6.【机制 + 策略】权限：连接授权 + 能力令牌（两套检查，不要混）**：闸门机制写死（必须过闸、令牌不可改）；出境红线是不可配的宪法级规则，具体 scope 白名单是 Playbook 可配。  
- **构造时连接授权**（一次性）：查 worker 合法性、模型后端、**scope 数据能否发给该后端（出境红线）**；查完通道打通，此后聊天不过闸。
- **每次读文件的范围校验**：worker 构造时 Interceptor 签能力令牌 `{可读白名单, 只读}`（签发时定死、不可修改、生命周期随 worker）；范围内反复读只轻校验、不重新定级；scope 变了或带其他非读操作才拦截。
- **调模型本身不过闸**（无副作用，走 Model Gateway）；过闸的是模型输出的 `tool_use`。

**7.【机制 + 策略】熔断暂停优先**：watchdog 写 `anomaly_detected` → 状态机发**暂停信号**（非 cancel）+ 起定时器 → worker 写 `paused` 事件、阻塞等判决，task 全程保持 Running。判决放行/误报→唤醒原 worker 原样续跑（零重建）；自愈（retry/rollback/degrade）→cancel 销毁、新 worker 重放；挂起（escalate）→Suspended + 处置单交人。**暂停优先、定时器与重试 3 次写死不可配**（宪法级机制）；具体熔断阈值（迭代轮数、成本上限）是 Playbook 可配策略。

**8.【机制】双轨上下文**：窄结构字段给机器（可查表可校验），原文宽轨一字不漏进 log。上下文装配器（调用前铺底）+ 检索适配器（调用中补给），都只给目录不给全文，都只决定「给模型看什么」、不决定流程。知识落 log 而非 worker 内存，跨 worker 复用靠重放拿结论、不重读原文。

## 四、系统级硬约束（红线清单）

1. **禁止绕过闸门**：worker 的 tool_use 必须过 Interceptor；只有读令牌范围内的读是轻校验。
2. **禁止越权写入**：worker 不能直写 taskstore，只能写 log；taskstore 只有状态机能写。
3. **禁止内核执行**：Kernel 不执行 agent、不调工具、不调模型。
4. **禁止绕开日志的信源**：EventLog 唯一真相源；单据只放引用，原文在 log；没有绕过 log 的人模型私聊。
5. **模型不决定流程**：readiness/decision 都是自报或建议，分流与判决由引擎查写死规则。

## 五、MVP 边界约束

1. 无大模型流程编排：节点序列 100% 由 Playbook + Kernel 决定。
2. 无复杂 DAG：仅线性推进（架构预留回退/跳转与依赖解锁的口子）。
3. 无重型依赖：SQLite 单进程。

## 附录：架构图

> 图文件按 `fig_NN_英文连字符.png` 命名，与仓库 `docs/architecture/images/` 对齐。

### 图 1：模块交互图与红线约束
![模块交互图](images/fig_01_module-interaction.png)

### 图 2：Task 状态机图（全系统只有这一套 state）
![状态机图](images/fig_02_state-machine.png)

### 图 3：L3/L4 审批挂起 → 恢复时序图
![审批时序图](images/fig_03_approval-sequence.png)

### 图 4：需求追问 Inquiry → 冻结 Spec 时序图
![追问时序图](images/fig_04_inquiry-sequence.png)

### 图 5：熔断处置流程图（暂停优先）
![熔断流程图](images/fig_05_circuit-breaker.png)

---

> **相对 v2.3 的修订**：Interceptor 从「唯一副作用闸门」改为统一决策漏斗；watchdog 与 Model Monitor 分层并归位；Model Gateway 与 Tool Adapter 改为并列；调模型不过闸（过闸的是 tool_use）；Discussion/Inquiry 各自状态机作废，统一 5 类状态；L4 挂起扩展为 L3/L4；InquiryTask 作废，续问拉新 Orchestrator Worker；置信度双阈值改为 readiness 三态推进；新增连接授权与出境红线、能力令牌、两个上下文组件、两层监测、熔断暂停优先、双轨上下文；图由 4 张增至 5 张并统一命名。详细的机制推演见《AWE-引擎详细设计.md》，完整时序见《AWE-Mermaid图集.md》。
