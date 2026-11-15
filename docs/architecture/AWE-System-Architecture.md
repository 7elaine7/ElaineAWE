# 系统架构设计说明书：Agentic Workflow Engine (AWE)
版本：v2.3 (画图终极定稿版)
核心理念：基于操作系统机制，以“绝对确定的引擎（Kernel）+ 静态约束配置（Playbook）”治理大模型（Worker）的随机性。

## 一、 架构哲学：机制与策略分离
- **Kernel（宪法）**：纯 Go 硬编码。负责状态机推进、调度、挂起恢复、物理拦截。绝对无大模型主导决策。
- **Playbook（法律）**：纯静态配置（YAML）。由人类 PM 定义节点序列、隔离规则、L1-L4 阈值、置信度阈值、熔断策略。
- **Skill（判例）**：静态资源（Prompt模板等）。
- **Worker（打工人）**：大模型唯一存在的地方。无流程决定权。

## 二、 核心模块交互
1. **Event Gateway**：验签、去重。接收 GitHub Issue、定时器、自动化回调、审批回调、追问回复等。
2. **Kernel（确定性调度内核）**：
   - **Router**：读取 Playbook，将事件路由为 TaskSeed。
   - **TaskSpecValidator**：对 TaskSeed 做 Schema 兜底；对 Orchestrator 的 TaskSpec 提案做权限与 Schema 双重校验。
   - **State Machine**：消费 StepEvent，按 Playbook 校验并推进状态。
   - **Scheduler**：读取 Ready 状态的 Task，处理依赖解锁，投递 Channel。不改写状态。
   - **Circuit Breaker Monitor**：订阅 EventLog，按 Playbook 阈值判定质量熔断和成本熔断。
   - **Permission Interceptor**：唯一外部副作用闸门。
3. **Worker Pool（大模型执行器）**：
   - **Orchestrator Worker**：负责讨论、追问、拆解，产出 DraftSpec / TaskSpec 提案。
   - **Execution Worker**：在冻结 Spec 下执行编码、测试、Review。不能直连 Tool Adapter，不能直写 TaskStore。
4. **Harness（基础设施层）**：
   - **Tool Adapter**：执行真实操作。内含 Model Gateway（子类）。
   - **Store**：包含 EventLog（事件溯源）、TaskStore（状态快照）、PendingInteractionStore（管理审批单与追问单）。

## 三、 核心机制与关键设计
1. **三层工作流与规格冻结**：
   - Discussion Task 状态机：Discussing → DraftReady → Locked / Abandoned。
   - 硬隔离：人审 Locked 后，才生成 Execution Task（初始 Pending）。生成后，Spec 冻结为只读。
   - 写权限闭环：Worker 写 StepEvent → State Machine 计算并更新状态 → Scheduler 根据状态投递。
2. **统一挂起与零执行器占用**：
   - 所有挂起（L4审批、需求追问、数据出境、熔断）统一归为 Suspended。
   - 触发时，保存检查点，销毁当前 Goroutine。
   - 恢复时，拉起新 Goroutine，做最小 Eval 校验（版本一致性 + 决策摘要匹配）。
   - 回退机制：由 Tool Adapter 执行 git 操作，范围受 TaskSpec 的 scope 字段约束。
3. **决策分级与 Inquiry 追问**：
   - L1-L4 被 Interceptor 物理拦截。L4 生成审批卡片。
   - Inquiry 追问：Worker 抛出 raise_inquiry → Kernel 生成 InquiryTask → 人回复产生 InquiryAnswered 事件恢复原 Task。
4. **Model Gateway 与数据治理**：
   - 模型调用=工具调用：路由决策作为 ToolCallRequest 提交 Interceptor。
5. **独立验证与输入隔离**：
   - 测试节点、Review 节点强制通过 input_scope 隔离输入。

## 四、 系统级硬约束（红线清单）
1. 禁止绕过拦截：Execution Worker 不能直连 Tool Adapter，必须过 Interceptor。
2. 禁止越权写入：Worker 不能直写 TaskStore 或生成 Task，只能写 StepEvent 和提交 TaskSpec 提案给 Validator。
3. 禁止内核执行：Kernel 不执行 Agent，不调用工具。
4. 禁止绕过模型网关：Agent 不能直连 Model Gateway，必须作为 ToolCall 过 Interceptor。
5. 信源隔离：EventLog 是唯一事件真相源；TaskStore 与 PendingInteractionStore 是状态投影；Channel 仅就绪通知。

## 五、 MVP 边界约束
1. 无大模型流程编排：流程节点序列 100% 由 Playbook + Kernel 决定。
2. 无复杂 DAG：仅支持线性推进。
3. 无重型依赖：SQLite 单进程。

## 附录：架构全景图

### 图 1：模块交互图与红线约束
![模块交互图](images/fig_01_module-Interaction.png)

### 图 2：Task 状态机图
![状态机图](images/fig_02_state-machine.png)

### 图 3：L4 挂起恢复时序图
![时序图](images/fig_03_sequence.png)

### 图 4：数据契约与实体关系
![数据契约图](images/fig_04_data-contract.png)