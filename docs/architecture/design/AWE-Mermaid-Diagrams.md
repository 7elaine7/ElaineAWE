# AWE Mermaid 图集

> 用法：把下面每段代码原样粘到 <https://mermaid.live> ，或贴进 Typora / GitHub / 任意支持 Mermaid 的笔记工具即可渲染。  
> 术语统一：**log** = EventLog（只追加的事实流）；**taskstore** = TaskStore（按 task_id 索引，含 state / snapshot 等字段）；**迁移表** = 状态机模块里写死的规则，不是数据。  
> 三条铁律：① 任何人只写 log；② 只有状态机写 taskstore；③ 所有挂起恢复都走同一条主链。

---

## 图 1：架构全景（对应你正在画的那张总图）

```mermaid
flowchart TB
    %% ===== 系统边界外 =====
    EXT["外部事件来源<br/>GitHub Issue · 定时器 · 回调"]
    HUMAN["人 / 审批界面<br/>（系统边界外）"]
    API["外部模型 API<br/>本地 · DeepSeek · 硅基流动"]
    OS["外部工具<br/>git · CI · Jira · 文件系统"]

    %% ===== Playbook =====
    subgraph PB["Playbook · 静态配置（人定规则）"]
        direction LR
        M1["事件→流程映射表"]
        M2["节点序列 / 流转规则"]
        M3["L1-L4 分级阈值"]
        M4["input_scope 白名单"]
        M5["熔断 / 置信度阈值"]
        M6["Skill 引用 / 人机接口"]
    end

    %% ===== 入口 =====
    subgraph ENTRY["入口层"]
        INTAKE["Intake Agent<br/>脏输入 → 标准事件"]
        GW["Event Gateway<br/>验签 · 去重 · 规范化"]
    end

    %% ===== Kernel =====
    subgraph KERNEL["Kernel · 纯 Go 硬编码（零大模型决策）"]
        direction TB
        R["Router<br/>查表派单"]
        V["TaskSpecValidator<br/>校验任务提案"]
        SM["State Machine<br/>读 log → 查迁移表 → 写 taskstore"]
        SC["Scheduler<br/>扫 Ready · 派活"]
        PI["Permission Interceptor<br/>统一决策漏斗：读授权 / 写分级 / 熔断处置<br/>一次签发读令牌 · 统一写 decision_made"]
        WD["watchdog<br/>定时数 log 的系统指标<br/>（系统级监测 · 纯机制）"]
    end

    %% ===== Worker Pool：独立层级，不并入 Harness =====
    subgraph POOL["Worker Pool · 独立执行体层（一次性协程）"]
        direction LR
        OW["Orchestrator / Intake Worker<br/>语言 → 结构化（入口）"]
        EW["Execution Worker"]
        PW["Policy Worker<br/>语言 → 结构化（闸门内）<br/>只判断 · 不写 log · 不执行"]
        TMP["临时 worker<br/>Scheduler 拉起 · 驱动判决过闸"]
        SB1["沙箱（执行环境）"]
    end

    %% ===== Harness = 一切外来的东西 =====
    subgraph HARN["Harness · 外来的东西（模型 / 工具 / 人 / 存储）"]
        direction LR
        TA["Tool Adapter<br/>对接工具"]
        RET["检索适配（TA 内的功能）<br/>召回候选索引 · 非全文"]
        CA["上下文装配器<br/>调用模型前 · 从本 task 账本装配小包<br/>重放 / 压缩 / 缓存 → 需求 + 已知结论 + 引用"]
        MG["Model Gateway<br/>对接模型"]
        IG["InteractionGateway<br/>对接人 · 常驻协程<br/>建单 / 通知 / 销账"]
        MM["Model Monitor<br/>对接模型行为 · 常驻协程<br/>读产出序列 → progress_stalled"]
        LOG[("EventLog / log<br/>只追加的事实流（外来落地）")]
        TS[("TaskStore / taskstore<br/>state · snapshot 等字段（外来落地）")]
        PIS[("PendingInteractionStore<br/>审批单 · 追问单 · 处置单<br/>InteractionGateway 维护")]
        SB2["沙箱（工具隔离环境）"]
    end

    %% --- 入口路由 ---
    EXT -->|原始事件| GW
    GW -->|脏输入去| INTAKE
    INTAKE -->|标准事件回| GW
    GW -->|标准事件| R
    M1 -.->|读映射表| R

    %% --- 内核主链 ---
    R -->|TaskSeed| V
    V -->|正式 Task| SM
    SM -->|Ready 信号| SC
    SC -->|派活 · 任务 channel| OW

    %% --- Worker 干活 ---
    EW -->|ToolCall 请求| PI
    PI -->|灰色地带转定级| PW
    PW -->|建议等级返回| PI
    PW -->|定级推理 · 直连不过闸 · 不写 log| MG
    PI -->|放行模型调用| MG
    PI -->|放行工具调用 · 写 tool_approved| TA
    MG -->|请求| API
    API -->|响应| MG
    TA -->|执行外部调用 · 写 tool_executed| OS
    OS -.->|入站回调 · 经 Gateway 外部口| GW

    %% --- 上下文装配与检索（11-25 新增） ---
    LOG -.->|重放 · 提取已知结论| CA
    TS -.->|读快照| CA
    CA -->|装配好的小包喂模型| MG
    RET -.->|候选索引回喂模型| MG
    TA --- RET

    %% --- 记账与监控 ---
    OW -->|写 log：StepEvent / checkpoint| LOG
    SC -->|写 log：dispatched| LOG
    PI -->|写 log：decision_made（分级结果统一收口，L3/L4 即挂起触发）| LOG
    PI -->|同步返回 blocked + cancel context| EW
    LOG -.->|读增量 · 信号唤醒| SM
    SM -->|写字段：state / snapshot| TS
    WD -->|定时读系统指标| LOG
    WD -->|写 log：anomaly_detected（只带指标 · 不过闸）| GW
    MM -->|读模型产出序列| LOG
    MM -->|写 log：progress_stalled（只带指标 · 不过闸）| GW

    %% --- 挂起恢复（紫线语义） ---
    PI -->|写 decision_made（L3/L4）| LOG
    SM -->|发信号 → InteractionGateway 建单| IG
    IG -->|读判决结果 · 按 request_id 幂等写单据| PIS
    PIS -->|呈现审批单| HUMAN
    HUMAN -->|点批准 → 回调（外部口验签+去重）| GW
    GW -->|写 approval_granted| LOG
    SM -->|发销账信号| IG
    IG -->|pending 改 approved| PIS
    PIS -.->|追问单 / 处置单| HUMAN

    %% --- 红线：禁止路径 ---
    OW -.->|✗ 禁直连工具| TA
    EW -.->|✗ 禁直写状态| TS
    OW -.->|✗ 禁直连模型（Policy Worker 定级例外，直连 Gateway 不过闸）| MG
    TA -.->|✗ 禁直写状态| TS

    %% --- 样式 ---
    classDef config fill:#fce4ec,stroke:#c2185b,color:#333
    classDef kernel fill:#fff9c4,stroke:#f9a825,color:#333
    classDef worker fill:#e3f2fd,stroke:#1565c0,color:#333
    classDef harness fill:#e8f5e9,stroke:#2e7d32,color:#333
    classDef store fill:#f3e5f5,stroke:#6a1b9a,color:#333

    class M1,M2,M3,M4,M5,M6 config
    class R,V,SM,SC,PI,WD kernel
    class OW,EW,PW,TMP,SB1 worker
    class TA,RET,CA,MG,IG,MM,SB2 harness
    class LOG,TS,PIS store
```

> **分层判据（11-23）**：Kernel = 纯机制（纯 Go、不调模型、不碰外界）；Harness = 一切外来的东西（模型 / 工具 / 人 / 存储，三个 store 因涉及落地也在此）；Worker Pool = 独立执行体层（不并入 Harness）。watchdog 留 Kernel（系统级），Model Monitor 归 Harness（随模型走）。
> 画图提示：`GW ⇄ INTAKE` 是两条线（脏输入去、标准事件回）；`WD → GW` 是内部事件口；四条 `-.->` 带 ✗ 的是禁止路径，不是数据流。
> **出站 vs 入站**：`PI → TA → OS` 是出站（Tool Adapter 直接调外部 API + 写 `tool_approved`/`tool_executed` 两笔 log，**不经状态机**，任务仍 Running）；`OS -.-> GW` 是入站回调（外部做完主动回报，经 Gateway 外部口 → 状态机推进）。两者靠幂等键对上，别画成一条双向线。



---

## 图 2：Task 状态机（全系统只有这一套 state）

```mermaid
stateDiagram-v2
    [*] --> Pending: story_created / story_scheduled
    Pending --> Ready: task_created（校验通过）
    Ready --> Running: dispatched
    Running --> Running: step_completed（未到末步）
    Running --> Suspended: decision_made(level=L3/L4) / decision_made(disposition=escalate) / decision_made(egress) / raise_inquiry
    Suspended --> Ready: decision_made(disposition=retry/rollback/degrade) / approval_granted / inquiry_answered
    Ready --> Cancelled: cancelled
    Running --> Cancelled: cancelled（人强杀）
    Suspended --> Cancelled: cancelled（人终止/回滚）
    Running --> Succeeded: step_completed（末步）
    Running --> Ready: decision_made(disposition=retry/rollback/degrade)（熔断自愈）
    Succeeded --> [*]
    Cancelled --> [*]
```

> 边标签=写进 log 的 `event_type`（引擎预置 + Playbook 可扩展），括号里是 `decision_made` 的 payload 子字段（`level`/`disposition`/出境），不是独立事件类型。每张迁移对应的写者与 payload 见引擎文档 9.1 迁移全表。`data出境` 归 `decision_made(egress)`、`validated` 归 `task_created`、人强杀/人终止归 `cancelled`——旧的描述性中文标签已统一到标准事件名。
>
> **自愈那条边从 Running 出发，不从 Suspended 出发**：熔断先暂停、判决期 task 全程 Running（误判放行也是 Running），判 retry/rollback/degrade 才写 Ready(Resume)，判 escalate 才进 Suspended（引擎文档 10.10）。旧图把自愈画在 Suspended→Ready 是错的，已修正。
>
> 11-22 起**没有 Diagnosing 态**：熔断判决复用 Interceptor 的统一漏斗，不再有专属诊断态。**11-22 晚熔断改暂停优先**：先暂停 worker、判决后再决定——放行/误报唤醒原 worker 原样续跑，需处置才 cancel 销毁重建；task 期间保持 Running，不进 Suspended。L3/L4 审批仍是写 Suspended + 等人（详见引擎文档 10.10）。

---

## 图 3：L3/L4 审批挂起 → 恢复（时序）

```mermaid
sequenceDiagram
    autonumber
    participant W as Worker
    participant PI as Interceptor
    participant L as log
    participant SM as State Machine
    participant TS as taskstore
    participant PIS as PendingInteractionStore
    participant H as 人
    participant GW as Event Gateway
    participant S as Scheduler
    participant W2 as 新 Worker

    W->>PI: ToolCall(git_push)（同步阻塞等结果）
    PI->>PI: 查死规则 → 命中 L3/L4
    PI->>L: 写 decision_made(level=L3/L4)<br/>带判决 + 被拦 ToolCall（审什么/为什么审）
    PI-->>W: 同步返回 blocked + cancel context（返回值即信号，不绕状态机）
    W->>L: 写 checkpoint_saved（带 context_checkpoint）
    W->>W: 收到 cancel，自己在安全点 return（零消耗）
    L-->>SM: 信号：有新事件 #N
    SM->>L: 读 #N 及之后增量（decision_made + checkpoint_saved 两条）
    SM->>TS: 写 state=Suspended, snapshot=context_checkpoint
    SM->>PIS: 发信号 → 交互管理层生成审批单
    PIS->>H: 呈现审批单
    H->>GW: 点批准 → 审批回调（人不直接写 log/单据）
    GW->>GW: 外部口验签 + 按 approval_request_id 去重
    GW->>L: 写 log：approval_granted
    L-->>SM: 信号
    SM->>TS: 写 state=Ready(Resume)
    SM->>PIS: 发销账信号 → 按 request_id 把单 pending 改 approved
    SM->>S: Ready 信号
    S->>W2: 派活
    W2->>TS: 读 snapshot 字段
    W2->>L: 读 last_event_id 之后增量（可选）
    W2->>PI: 重新请求 git_push（带幂等键）
    PI->>PI: Tool Adapter 认出幂等键 → 跳过重复执行
    W2->>L: 写 StepEvent
```

> 关键点 1：L3/L4 时 log 里是**两条事件**——Interceptor 写 `decision_made(L3/L4)`（审批触发）、Worker 写 `checkpoint_saved`（现场）。状态机读两条才写出完整 Suspended + snapshot。**11-24 定：`decision_made` 除判决字段外必须带被拦 ToolCall 的 tool_name/params/目标/幂等键**——L3/L4 不放行、没有 tool_approved/tool_executed，Worker 又要立即销毁，它是 log 里唯一记录"审什么"的事件，也是审批单的唯一数据源；InteractionGateway 拿 id 读这一条即拼单。checkpoint 只服务恢复、不当审批数据源。
> 关键点 2：停 worker 的信号是 **Interceptor 同步返回的 blocked + cancel context**（worker 阻塞在 ToolCall 栈上），不是状态机发的；状态机是异步读 log 的记账者。熔断是状态机发**暂停信号**（worker 自由跑、不在闸门栈上），先暂停后判决；两类信号的来源与语义不同，别混。
> 关键点 3：审批后**写 log 与销账分离**——Gateway 外部口验签去重后写 `approval_granted`；状态机读到改 Ready + 发销账信号；交互管理层按 `approval_request_id` 把单据 `pending → approved`。人不直接写 log、也不直接改单据。单据是投影、log 是真相源，先落 log 再改单，避免不一致。
> 关键点 4：原 goroutine 在写 log 后自己退出；"唤醒"不是点对点调用，而是审批回调**重新走了一遍主链**。

---

## 图 4：事件驱动的链式唤醒（谁叫醒谁）

```mermaid
flowchart TB
    A["有人往 log 写一条事件"] --> B["信号唤醒状态机<br/>信号只带事件编号，不带内容"]
    B --> C["状态机读 log 增量"]
    C --> D["查迁移表：当前 state + 事件 → 新 state"]
    D --> E["写 taskstore 的 state 字段"]
    E -->|新 state = Ready| F["发信号唤醒 Scheduler"]
    F --> G["Scheduler 扫 taskstore，取 Ready 任务"]
    G --> H["投入任务 channel"]
    H --> I["Worker 被唤醒，领活干活"]
    I --> J["Worker 写 StepEvent 到 log"]
    J --> A

    D -.->|事件是挂起类| K["同时写 taskstore 的 snapshot 字段"]
    D -.->|事件是审批/决策类| L2["清 snapshot 字段"]

    classDef sig fill:#fff9c4,stroke:#f9a825,color:#333
    class A,B,C,D,E,F,G,H,I,J sig
```

> 静态图上各模块看起来独立，运行时靠"写完发信号、收到才醒"串成一个环。没有数据库主动调用谁。

---

## 图 5：熔断处置（11-23 暂停优先版：先暂停，Scheduler 拉临时 worker 驱动判决，复用 Interceptor 漏斗）

```mermaid
flowchart TB
    W["watchdog（系统级）<br/>定时数 log 的系统指标<br/>队列长度 / goroutine 存活 / 状态滞留 / 资源占用<br/>业务指标归 Model Monitor"]
    W -->|阈值命中：写 log anomaly_detected<br/>只带指标 · 不带判决 · 不过闸| SM["状态机<br/>发暂停信号 + 起定时器（写死，非 cancel）<br/>task 全程 Running"]
    SM -->|暂停信号| WK["Worker 在循环边界写 paused 事件<br/>阻塞等判决 · 现场与思路留内存 · 不烧 token"]
    WK -->|状态机读到 paused 才确认真停了| SC["Scheduler<br/>拉起临时 worker 驱动判决"]
    SC -->|谁过闸：原 worker 阻塞着，驱动不了| TW["临时 worker<br/>拿处置请求过闸 · 用完即毁"]
    TW --> PI{"Interceptor 统一漏斗<br/>（和 ToolCall 安检同一套）"}
    SM -.->|宽限期：闸门暂缓其 ToolCall<br/>Gateway 掐断卡住的 API 调用| WK
    PI -->|死规则先判<br/>红线→挂起 / 快速道→放行，不调模型| DEC
    PI -->|死规则未命中| PA["Policy Worker<br/>直连 Gateway 出处置意见<br/>action+level+reason+confidence"]
    PA -->|意见返回| PI
    PI --> DEC["Interceptor 收口<br/>写 decision_made（含 disposition）<br/>+ 执行"]
    DEC -->|放行/误报: disposition=none| RES["解除 ToolCall 暂缓<br/>唤醒原 worker 从 paused 点原样续跑<br/>零重建 · 记 false_positive"]
    DEC -->|自愈: rollback/retry/degrade| ACT["先 cancel 暂停中的 worker<br/>Tool Adapter 执行（过闸副作用）<br/>Ready(Resume) · Scheduler 新起 Worker"]
    DEC -->|挂起: escalate/判不了/不可逆| PIS["先 cancel 暂停中的 worker<br/>交互管理层生成熔断处置单<br/>进 PendingInteractionStore"]
    SM -.->|超时未收到 paused<br/>重试 3 次仍无确认| KILL["升级 cancel 强杀<br/>新 worker 从 log 重放"]
    PIS --> H2["人决定：继续 / 回滚 / 终止"]
    H2 --> EV["决策事件写 log（外部口验签）<br/>状态机 → Ready(Resume)<br/>走通用恢复通道"]

    classDef ok fill:#e8f5e9,stroke:#2e7d32,color:#333
    classDef warn fill:#fff3e0,stroke:#ef6c00,color:#333
    class RES,ACT ok
    class PIS,H2,KILL warn
```

> **谁驱动判决（11-23 补）**：原 worker 阻塞在 paused channel 上、自己过不了闸；状态机只读写 taskstore、不执行。所以状态机写判决请求事件 → **Scheduler 拉临时 worker** → 由它拿处置请求过 Interceptor 漏斗，用完即毁。判决期间两个执行体并存：暂停中的原 worker + 跑判决的临时 worker。**Policy Worker 是临时 worker 在 Interceptor 体内起的同步副手**，不算独立 worker、不经 Scheduler。
> **漏斗统一**：判决复用 Interceptor 那一个漏斗——死规则先判、没命中转 Policy Worker 出意见、Interceptor 收口写 log。和场景一的 ToolCall 安检**同一个闸门**，区别在输入源和驱动者：安检是 Worker 自己的 ToolCall、由它驱动；熔断是状态机转出的处置请求、由临时 worker 驱动。
> **watchdog 纯检测**：只数系统级指标、写 anomaly_detected（不过闸、不判案、不处置、不改状态）。它写的是事实不是判决。业务指标（迭代/token/耗时/改动量）归 Model Monitor，写 progress_stalled，走的同一条漏斗。
> **判断权 vs 执行权**：Policy Worker 只给意见、**不写 log、说了不算**；写 decision_made、改 state 的是 **Interceptor / 状态机**，生成处置单的是**交互管理层**。
> **无 Diagnosing 态**：熔断不设专属诊断态，判决复用 Interceptor 的通用漏斗。**不等于全部挂起**：判决期间保持 Running，自愈三路（rollback/retry/degrade）直接转 Ready(Resume) 根本不进 Suspended，只有 escalate 找人那一路才写 Suspended。
> **暂停优先**：状态机发的是**暂停信号**——worker 写 paused 事件、阻塞在 channel 等判决，现场与思路留内存。**放行/误报 → 唤醒原 worker 原样续跑，零重建**；需处置 → 才 cancel 销毁、新 worker 重放。定时器与重试 3 次写死不可配，超时未确认升级强杀。宽限期内闸门暂缓其 ToolCall、Gateway 掐断卡住的 API 调用。
> **worker 三状态**：running / paused / exited，是物理事实，不进 taskstore、无状态机；paused 只用于短判决窗口，L4 等人仍走销毁。对应 OS 的等待队列：阻塞时现场在内存、唤醒后原样续，强杀对应 SIGKILL。详见引擎文档 10.10。
> 边界：自愈动作必须**可逆 + 可追溯 + 可回滚**；不可逆动作死规则直接拽回人兜底。

---

## 图 6：log / 迁移表 / taskstore 三者的关系

```mermaid
flowchart LR
    subgraph LOGX["EventLog / log · 事实流（只追加，无状态字段）"]
        direction TB
        E1["dispatched"]
        E2["step_completed"]
        E3["decision_made(L3/L4/escalate) / anomaly_detected"]
        E4["approval_granted"]
    end

    T["迁移表 · 状态机模块里写死的规则<br/>新 state = 迁移表(当前 state + 新事件)"]

    subgraph TSX["taskstore · 结论（按 task_id 索引，一直变）"]
        direction TB
        F1["state: Running / Suspended / Ready ..."]
        F2["snapshot: 仅挂起时有值，恢复后清空"]
        F3["step / last_event_id / 耗时"]
    end

    LOGX -->|状态机读 log| T
    T -->|状态机写各字段| TSX
    TSX -.->|当前 state 作为下一次计算输入| T

    classDef fact fill:#f3e5f5,stroke:#6a1b9a,color:#333
    classDef rule fill:#fff9c4,stroke:#f9a825,color:#333
    classDef data fill:#e3f2fd,stroke:#1565c0,color:#333
    class E1,E2,E3,E4 fact
    class T rule
    class F1,F2,F3 data
```

> 核心公式：**新 state = 迁移表(当前 taskstore 的 state 字段 + log 里的新事件)**。  
> log 里没有"状态"，只有事件类型（动词）；taskstore 的 state 是算出来的结论（形容词）。事件类型与状态值一一对应，但不是一回事。

---

## 图 7：闸门内检查什么（三类请求 + 写请求的四类检查）

```mermaid
flowchart TB
    R1["读请求：模型发 read"] --> G["Permission Interceptor<br/>统一决策漏斗"]
    R2["写请求：模型发动作"] --> G
    R3["熔断：状态机转处置"] --> G
    G --> RT["读 → scope 授权<br/>令牌内轻校验 · 越界才拦"]
    G --> C1["① 合法性校验<br/>幂等键 / schema / 工具名<br/>🔒 系统级 · 不可配"]
    G --> C2["② 物理隔离校验<br/>resource 是否在 task.scope 内<br/>🔒 系统级 · 不可配"]
    G --> C3["③ 风险定级<br/>resource/action/env/cost 查红线表<br/>⚙ 业务级 · 可配"]
    G --> C4["④ 出境 / 成本<br/>私有代码能否发云端 · token 阈值<br/>⚙ 红线不可配 · 阈值可配"]
    C1 --> OUT
    C2 --> OUT
    C3 --> OUT
    C4 --> OUT
    OUT{"四类检查结果"} -->|合法 + 低风险| OK["放行 → Tool Adapter 执行"]
    OUT -->|隔离越界 / schema 错| REJ["拦截 → 拒绝"]
    OUT -->|L4 / escalate| SUS["挂起 → 审批单"]

    classDef sys fill:#fce4ec,stroke:#c2185b,color:#333
    classDef biz fill:#fff8e1,stroke:#f9a825,color:#333
    class C1,C2 sys
    class C3,C4 biz
```

> **三类请求进同一个漏斗**：读请求走令牌轻校验（RT）、写请求走下面四类检查、熔断走处置规则（见 9.7）。①②是**系统不变量**（配掉了系统就不成立）；③④是**业务策略**（随业务变、写进 Playbook）。检查完三个出口：放行 / 拒绝 / 挂起。四类检查是针对**写请求**的——读授权的细粒度规则见图 17。

---

## 图 8：死规则从哪来、怎么下下来

```mermaid
flowchart LR
    subgraph 策略级["策略级 · 可配"]
        PB["人写 Playbook YAML<br/>删库=L4 / 单次token上限 / 队列积压=降级"]
        K["Kernel 启动读取<br/>校验 + 编译成匹配表"]
        T["Interceptor 内存规则表<br/>运行时查表"]
        PB -->|加载| K --> T
    end
    subgraph 宪法级["宪法级 · 不可配（Go 代码写死）"]
        CONST["工具调用必须过闸<br/>幂等键必填<br/>只读标记不准降级风险"]
    end
    T --> Q{"结构化 ToolCall<br/>字段查表"}
    CONST -.->|兜底，任何业务都查| Q
    Q -->|命中| FIX["直接定处置，不调大模型"]
    Q -->|未命中| PA["转 Policy Worker 给意见"]

    classDef cfg fill:#f3e5f5,stroke:#7b1fa2,color:#333
    classDef hard fill:#ffebee,stroke:#c62828,color:#333
    class PB,K,T cfg
    class CONST hard
```

> 配的是规则**内容**；怎么查表、命中即执行、红线不可覆盖——**机制**写死。改行为只改 YAML，不动引擎代码。热加载本身要算一次 L4（改规则必须审批）。

---

## 图 9：语言化与结构化的边界（控制力从哪来）

```mermaid
flowchart LR
    subgraph NODE["Worker 节点内部 · 语言化（模型主场）"]
        IN["模糊中文输入 / 需求"]
        THINK["大模型自由思考<br/>生成代码 / 写追问 / 出意见"]
        IN --> THINK
    end
    subgraph BORDER["跨节点边界 · 强制结构化"]
        E["StepEvent"]
        TC["ToolCall<br/>{action, resource, scope, key}"]
        D["decision<br/>{level, reason, confidence}"]
    end
    subgraph GOV["治理层 · 只认结构化（硬控制）"]
        GATE["Interceptor 查表"]
        LOG["EventLog 去重 / 审计"]
        WD["watchdog 数指标"]
    end
    THINK --> E
    THINK --> TC
    THINK --> D
    E --> LOG
    TC --> GATE
    D --> GATE
    E --> WD

    classDef lang fill:#e8eaf6,stroke:#3f51b5,color:#333
    classDef struct fill:#e0f7fa,stroke:#00838f,color:#333
    class IN,THINK lang
    class E,TC,D struct
```

> **控制力来自跨边界时强制收敛成结构化**：中文没法做 scope 比对、幂等去重、风险查表；收敛成 schema 对象后，闸门/账本/watchdog 才有确定抓手。function calling 让模型**输出时**就落在 schema 里，不靠事后正则猜中文。
> 和"直接用大模型做引擎"的分水岭：那条路全程停在语言层、控制靠 Prompt（软）；AWE 在节点边界插入结构化契约，控制变硬。**不是不用语言，是不让语言穿过边界。**

---

> 以下图 10–13 是 11-22 晚新增的**占位骨架**，对应《AWE-引擎详细设计.md》第十节。图可渲染、结构已定；细节（尤其 Model Monitor 内部算法）标"待研究"，不当成定稿。

## 图 10：三层剥离与引擎有限集（11-22 占位）

```mermaid
flowchart TB
    subgraph L1["业务执行层 · Worker 内部（语言化 / 无限 / 引擎看不见）"]
        A["写函数 · 反复改 · 思考 · 生成追问"]
    end
    subgraph L2["结构化边界 · 强制收敛点"]
        B["StepEvent / ToolCall / decision<br/>全是 schema 对象"]
    end
    subgraph L3["引擎机制层 · Kernel（结构化 / 有限 / 写死）"]
        C["5 类状态 · 4 种处置 · 3 类 Worker · 有限事件类型"]
    end
    subgraph L4["策略配置层 · Playbook（可配）"]
        D["阈值 · 规则内容 · 节点序列"]
    end
    A --> B --> C
    D --> C
    classDef lang fill:#f3e5f5,stroke:#7b1fa2,color:#333
    classDef struct fill:#e0f7fa,stroke:#00838f,color:#333
    classDef eng fill:#e3f2fd,stroke:#1565c0,color:#333
    classDef cfg fill:#e8f5e9,stroke:#2e7d32,color:#333
    class A lang
    class B struct
    class C eng
    class D cfg
```

> 引擎的全部 vocabulary 就是那三个有限集：状态 5 类（Pending/Ready/Running/Suspended/Succeeded）、处置 4 种（retry/rollback/degrade/escalate）、Worker 3 类（Orchestrator/Execution/Policy）。**任何输入翻译不成这些值 → escalate。**

## 图 11：两层监测分离（watchdog 在 Kernel / Model Monitor 在 Harness）

```mermaid
flowchart LR
    subgraph SYS["Kernel · watchdog 系统级内部监测（写死 / 确定性）"]
        W1["数 log 里的系统信号<br/>goroutine 存活 · 状态滞留 · 队列消费 · 资源"]
        W2["写 anomaly_detected<br/>带指标 · 不带 action"]
        W1 --> W2
    end
    subgraph PMG["Harness · Model Monitor 模型监测（随模型默认启用 / 判据算法可插拔）"]
        P0["启用条件：任务调用模型即开启<br/>预算阈值 Playbook 可配（如单次≤5万token）"]
        P1["一条常驻协程读 log<br/>map[taskID] 分桶 · 量大按 task_id 分片"]
        P2["输入：模型产出序列<br/>轮次 · token · diff · 测试结果<br/>token 按 task_id 累计（含其起的 Policy）"]
        P3["输出：progress_stalled<br/>带指标 · 不带判决"]
        P4["超预算 → 预警不硬停<br/>（问题可能没讨论完）"]
        P5["死循环 → 强制熔断<br/>（连续无实质进展）"]
        P0 --> P1 --> P2 --> P3
        P3 --> P4
        P3 --> P5
    end
    W2 --> F["状态机 → Interceptor 统一漏斗"]
    P4 --> F
    P5 --> F
    classDef sys fill:#e3f2fd,stroke:#1565c0,color:#333
    classDef pmg fill:#e8eaf6,stroke:#3f51b5,color:#333
    class W1,W2 sys
    class P0,P1,P2,P3,P4,P5 pmg
```

> **命名与归层钉死（11-23）**：watchdog 专指系统级内部监测，留 Kernel；大模型行为监听叫 **Model Monitor**，归 Harness（随模型走、是 Model Gateway 之外的东西）。名字用"模型"点明对象，"Progress Monitor"因过于宽泛已废弃。两者触发后走**同一个漏斗**，区别只在检测源与阈值来源。**Monitor 随模型调用默认启用**（用模型就该有预算盯梢），阈值如"单次任务≤5万token"全部 Playbook 可配；可插拔的是内部判据算法，不是 Monitor 本身。**实现上一条常驻协程读 log、按 task_id 分桶，不是每模型调用一条协程**；量大才按 task_id 分片。**两种信号分开（11-24 定稿）**：超预算只预警、不硬停（问题可能还没讨论完，一刀切是误伤；持续超或到硬顶才 pause and report）；死循环（连续无实质进展）才强制熔断。两者都归 Model Monitor、都不进 Interceptor 令牌。判据细节（无进展检测 / 监督模型）标待研究。
> **判不了怎么办**：watchdog 的检测没有灰色地带（数字比大小）；需要上升大模型（Policy Worker 权衡处置）和人（escalate）的是**漏斗的判决环节**，三层兜底死规则→Policy→人一个不少。

## 图 12：EventLog 唯一跨执行体交互场所（11-22 占位）

```mermaid
flowchart LR
    Q["需要一个动作"] --> J{"当前 worker 体内<br/>能同步拿到结果？"}
    J -->|是| I["体内直调<br/>Interceptor 起临时协程 / 带契约的函数调用"]
    J -->|否| E["写 EventLog 请求事件"]
    E --> S["状态机消费"]
    S --> SC["Scheduler 拉起目标 Worker"]
    SC --> R["结果写回 EventLog"]
    classDef local fill:#e8f5e9,stroke:#2e7d32,color:#333
    classDef bus fill:#e3f2fd,stroke:#1565c0,color:#333
    class I local
    class E,S,SC,R bus
```

> 判据只有一条：**体内能同步完成的就近做，要用到另一个执行体才写事件**。所以 Policy 判决留在 Interceptor 体内，长耗时独立任务才走总线。EventLog 与敏捷 Backlog 的差别：Backlog 可改可删可重排，EventLog **只追加**，错了用补偿事件覆盖。

## 图 13：Policy 壳与四处权力边界（11-22 占位）

```mermaid
flowchart TB
    subgraph SHELL["Policy Worker 壳 = 契约（不是进程）"]
        S1["input_scope 输入边界"]
        S2["可替换后端：LLM / 规则 / 人工 / 缓存"]
        S3["结构化 decision 输出契约"]
        S4["不变量：不改 state · 不调工具 · 不决定流程"]
        S5["统一审计点 · 失败隔离"]
    end
    WD["watchdog · 只检测"] --> SM
    I["Interceptor · 只建议"] --> SHELL
    SHELL --> D["decision_made 事件"]
    D --> SM["状态机 · 只迁移"]
    SM --> WK["Worker · 只执行"]
    classDef shell fill:#f3e5f5,stroke:#7b1fa2,color:#333
    classDef roles fill:#e3f2fd,stroke:#1565c0,color:#333
    class S1,S2,S3,S4,S5 shell
    class WD,I,SM,WK,D roles
```

> 四处权力边界——**watchdog 只检测、Interceptor 只建议、状态机只迁移、Worker 只执行**。谁越界，谁就把确定性 Kernel 变成不确定性泥潭。壳是契约不是进程：物理上可是协程甚至是同步函数调用，但那五样约束一样不能少。

## 图 14：三条协程判据与辅助执行体归类（11-23 定稿）

```mermaid
flowchart TB
    Q{"辅助功能要什么样的协程？"}
    Q -->|持续监听信号源| C["常驻协程<br/>状态机 · Scheduler · watchdog<br/>Model Monitor · InteractionGateway"]
    Q -->|干一次活就退| O["一次性协程<br/>Execution / Orchestrator Worker<br/>判决临时 worker"]
    Q -->|跨语言到结构化| M["带模型的一次性协程<br/>Intake Agent（入口：脏需求→TaskSpec）<br/>Policy Worker（闸门内：灰色→decision）"]
    C --> N["常驻不浪费：阻塞在 select 上<br/>只有几 KB 栈、不占 CPU"]
    M --> R["架构规律：凡跨语言→结构化边界<br/>就需要一个带模型执行体<br/>入口一个 · 闸门一个 · 别处不需要"]
    classDef q fill:#fff9c4,stroke:#f9a825,color:#333
    classDef c fill:#e8f5e9,stroke:#2e7d32,color:#333
    classDef o fill:#e3f2fd,stroke:#1565c0,color:#333
    classDef m fill:#f3e5f5,stroke:#7b1fa2,color:#333
    class Q q
    class C,N c
    class O o
    class M,R m
```

> **三条判据**：持续监听 → 常驻协程；干一次活 → 一次性协程；跨语言到结构化 → 带模型协程。**Intake 与 Policy 是同一种东西**——都是一次性的"语言→结构化"翻译协程，只输出结构化结果、不改状态、干完就退，差别只在站的位置（入口 vs 闸门体内）。InteractionGateway 只符合第一条（常驻监听），不带模型、不翻译，是纯记账协程。

## 图 15：L1-L4 分级定义与处理方式（11-24 回归原始文档）

```mermaid
flowchart LR
    Q["Interceptor 判级<br/>（死规则命中即定 / 灰色转 Policy）"]
    Q --> L1["L1 有先例 · 可回滚<br/>AI 自动执行"]
    Q --> L2["L2 中等风险<br/>AI 拍 + 人抽查"]
    Q --> L3["L3 价值判断 · 方向原则<br/>人拍 → 挂起审批"]
    Q --> L4["L4 不可逆 · 影响面大<br/>人 + 会签<br/>（隔日冷静期 / 二次确认）"]
    L3 --> H["L3/L4 都走挂起审批<br/>decision_made 带判决 + 被拦 ToolCall"]
    L4 --> H
    H --> IG["InteractionGateway 拼审批单<br/>tool_call_ref / context_ref"]
    classDef auto fill:#e8f5e9,stroke:#2e7d32,color:#333
    classDef human fill:#fff3e0,stroke:#ef6c00,color:#333
    class Q,IG auto
    class L3,L4,H human
```

> **分级可配置**：这四级的具体含义是业务策略、写在 Playbook 里可按需求改，引擎只认"判几级、要不要挂起"。"按可逆性一刀切、只有红类人批"解释不了 L3（价值判断虽可逆也要人拍），故不采用。L3/L4 都要人批，L4 另加会签/冷静期。

---

## 图 16：Interceptor 统一漏斗——三类请求三套规则（11-24）

```mermaid
flowchart TB
    subgraph INPUT["外来请求"]
        RD["读请求：模型 read(a)"]
        WR["写请求：模型 git_push"]
        FB["熔断：状态机转处置"]
    end
    subgraph FUNNEL["Interceptor 统一漏斗（同步函数调用，不绕状态机）"]
        RULE1["读 → scope 授权：同不同意<br/>能力令牌轻校验"]
        RULE2["写 → L1-L4 分级：找不找人"]
        RULE3["熔断 → retry/rollback/degrade/escalate"]
        LOG["统一写 decision_made"]
    end
    TA["Tool Adapter<br/>按授权范围执行"]
    RD --> RULE1
    WR --> RULE2
    FB --> RULE3
    RULE1 --> LOG
    RULE2 --> LOG
    RULE3 --> LOG
    LOG --> TA
```

> Interceptor 不是"只会定级的保安"，是**统一决策漏斗**。读、写、熔断三类请求进同一个门、按类型走不同规则，统一写 decision_made。"外来"不等于"跨执行体"——过闸是 Worker 在栈上同步调函数。

## 图 17：能力令牌——一次授权、范围内反复读、越界才拦（11-24，预算已移出）

```mermaid
flowchart TB
    SIGN["worker 构造时<br/>Interceptor 签发令牌<br/>{可读白名单, 只读}<br/>（不含预算）"]
    REPEAT["范围内反复读<br/>read(A) / read(B) / 再 read(A)<br/>只做轻校验：在不在白名单"]
    B1["① scope 变了<br/>超出白名单 → 拒绝或重新申请"]
    B2["② 带了写操作<br/>不在只读令牌内 → 走 L1-L4"]
    SIGN --> REPEAT
    REPEAT -->|在范围内| OK["直接放行，不重复定级"]
    REPEAT -->|越界| B1
    REPEAT -->|越界| B2
    MM["Model Monitor（task 级）<br/>按 task_id 累计 token/步数<br/>超预算→预警；死循环→强停"]
    MM -.->|不进令牌 · 独立监控| SIGN
```

> 业界叫 capability grant。把 Interceptor 从"每次审"缩成"发令牌 + 越界时拦"——安全边界不丢、开销近零。令牌生命周期跟 worker，销毁即失效。**预算不在令牌里**（11-24 移除）：预算是 task 级运行时量，归 Model Monitor——超预算先预警（问题可能没讨论完，硬停是误伤），死循环才强停。

## 图 18：引用式上下文——账本存全量、传的是索引（11-24）

```mermaid
flowchart LR
    subgraph STORE["Harness 存储（全量，落盘不传输）"]
        EL[("EventLog 全量事件")]
        TS[("taskstore 状态")]
        DOC[("文档 / 代码库 / 知识库")]
    end
    PKG["装配的小包<br/>本次需求 + 资源索引<br/>{task_id, node, event_id, file_path}"]
    M["模型<br/>需要细节就用 read 工具自己取"]
    EL --> PKG
    TS --> PKG
    DOC --> PKG
    PKG --> M
    M -->|read（file）| EL
    M -->|query（event_id）| EL
```

> 配合三招省钱：稳定前缀走 prompt 缓存、长历史压摘要、原文按需取。全量只存一次，传输的永远是小包——"存储量爆炸"不成立。

## 图 19：模型自主读取——三类 worker 统一（11-24）

```mermaid
flowchart TB
    W["三类 worker 统一<br/>Orchestrator / Execution / Policy"]
    NEED["拿到：本次硬性需求 + 可用资源索引"]
    READ["按 input_scope 令牌自主读背景<br/>大背景留在 Harness 不动"]
    POL["Policy 若需上下文<br/>用自己的读令牌，不预注入"]
    MODEL["调 Model Gateway（不过闸）"]
    USE["模型返回 tool_use → 过闸执行"]
    W --> NEED --> READ --> MODEL --> USE
    READ -.-> POL
```

> 不采用"引擎猜好塞进去"的注入式——裁剪是有损变换、传递是冗余成本，且模型光靠一点信息做不了判断。代价是 Policy 从"一次性副手"变成工具循环体，读太多轮由 **Model Monitor 按 task 级预算预警、死循环才熔断**（预算不进读令牌，见 11-24 第十五次更新）。

## 图 20：场景四 Inquiry 追问 → 冻结 Spec（时序 · 含读授权与令牌完整过程）

```mermaid
sequenceDiagram
    autonumber
    actor H as 人
    participant S as Scheduler
    participant PI as Interceptor
    participant OW as Orchestrator Worker
    participant MG as Model Gateway
    participant TA as Tool Adapter
    participant L as log
    participant SM as State Machine
    participant TS as taskstore
    participant IG as InteractionGateway
    participant PIS as PendingInteractionStore
    participant GW as Event Gateway
    participant W2 as 新 Worker

    S->>OW: 派活：讨论节点 + 本次需求 + 资源索引
    PI->>OW: 构造时签发读令牌 {可读白名单, 只读}，生命周期=worker（预算不在令牌，归 Monitor）
    OW->>MG: 调模型：需求 + 索引 + Playbook 规则（不过闸）
    MG-->>OW: 模型返回 tool_use: read(项目文档)
    OW->>PI: 过闸：读请求 read(file)
    PI->>PI: 令牌轻校验：在白名单 + 只读（预算不在此，归 Monitor）
    PI-->>OW: 范围内直接放行；越界（scope变了/带写）才拒绝或转写分级
    OW->>TA: 按授权范围执行 read
    TA-->>OW: 只返回白名单内的内容
    OW->>MG: 带读到的内容继续讨论（反复读只轻校验）
    MG-->>OW: 每轮输出：readiness 三选一 + confidence(辅助) + 原文
    OW->>OW: 引擎读 readiness 查写死规则：探索→原文再问 / 确认→给选项 / 冻结→DraftSpec
    OW->>L: still_exploring: 写 raise_inquiry（原文问题+猜测+缺口，options[]为空）
    OW->>L: 写 checkpoint_saved（context_checkpoint，续命型）
    OW->>OW: 安全点 return（销毁，零消耗；挂起时不拉新 worker）
    L-->>SM: 信号：有新事件 #N
    SM->>L: 读增量（raise_inquiry + checkpoint_saved 两条）
    SM->>TS: 写 state=Suspended, snapshot=context_checkpoint
    SM->>IG: 发信号 → 生成追问单（带 request_id）
    IG->>L: 根据 ID 读 raise_inquiry：这次到底要问什么
    IG->>PIS: 按 request_id 幂等写追问单（pending，薄外壳+原文主体一字不改）
    PIS->>H: 呈现：探索期=原文问题+猜测+缺口；权衡期=选项+理由+推荐（此时人才做选择题）
    H->>GW: 回答 POST /submit（人不直接写 log 或单据）
    GW->>GW: 外部口验签 + 按 request_id 去重
    GW->>L: 写 log：inquiry_answered
    L-->>SM: 信号
    SM->>TS: 写 state=Ready(Resume)
    SM->>PIS: 发销账信号 → pending 改 answered
    SM->>S: Ready 信号
    S->>W2: 派活（新 Orchestrator Worker，构造时重签一张读令牌）
    W2->>TS: 读 snapshot（context_checkpoint，接回原思路）
    W2->>L: 读 last_event_id 之后增量（含人的回答）
    W2->>MG: 把人的回答并入本次需求，重新装配上下文续讨论（不是接上次的对话）
    MG-->>W2: 新 readiness + 原文（循环：探索→确认→冻结）
    W2->>L: ready_to_freeze: 写 DraftSpec（冻结 Spec 提案）
    IG->>H: 呈现 DraftSpec 待人确认 Locked（模型只提议，不自己冻结）
    H->>GW: 人明确 yes → 确认 Locked 回调（sounds good / 放权 / 沉默都不算）
    GW->>GW: 验签 + 去重
    GW->>L: 写 spec_locked（规格冻结只读）
    L-->>SM: 信号
    SM->>TS: Discussion Task 写 state=Locked
```

> **完整链路的五个关键点**：① **读授权在 worker 构造时签发令牌** `{可读白名单, 只读}`（不含预算），范围内反复读只轻校验，越界（scope 变了/带写）才拦；超预算由 Model Monitor 预警、死循环才强停。② **推进只看 `readiness` 三值**，confidence 降为辅助——模型每轮强制填 `still_exploring`/`ready_to_confirm`/`ready_to_freeze`，引擎查写死规则分流；填的是自报状态不是决定流程（和置信度同套路，宪法未破）。③ **三阶段交互**：探索期传原文+猜测+缺口、**不给选项**（人还不知要什么时选项=扩大搜索）；权衡期才给选项+理由+推荐；定型期 DraftSpec 要**人明确 yes 才 Locked**，模型不能自己冻结。④ **每轮问答一次完整挂起-恢复**——挂起销毁 worker、不拉新的，人答经 Gateway 进 log 后才由 Scheduler 拉**新 Orchestrator worker**并重签令牌。⑤ **人的回答不是"接上次的对话"**——模型无状态，新 worker 读 checkpoint + log 增量，把回答并入本次需求重新装配上下文再调模型。单据=薄外壳+原文主体一字不改，一律走 EventLog 信箱。
