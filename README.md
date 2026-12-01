## 📖 核心阅读：AWE 方法论

本项目沉淀的核心方法论，统一归档于以下文档，可直接阅读：

👉 **[docs/methodology/AWE-Methodology.md](docs/methodology/AWE-Methodology.md)**

---

# AWE - Agentic Workflow Engine  

> **项目名称：** 企业级 AI 原生研发调度引擎 · 架构设计与预研  
> **核心理念：** 以绝对确定的引擎（Kernel） + 静态约束配置（Playbook），去治理大模型（Worker）的随机性。  
> **项目定位：** 这是一个关于“用操作系统思想治理大模型不确定性”的独立架构预研项目。是为 AI 的企业级落地设计一套带物理刹车和方向盘的调度底座。

## 为什么需要做这个

AI 把代码生成成本降至极低，但验证成本没降 —— WIP 无限堆积，验证税指数级暴涨。团队最大的风险不再是"做得慢"，而是以惊人的速度把错误的事情做得很漂亮。

个人项目里，可用「人 + 主控 Agent」做引擎的模式去跑通流程；但大模型做调度有三个致命缺陷：不确定、不可解释、无法强制拦截。企业里这个角色必须换成确定性引擎。

AWE 的解法：彻底分离“调度权”与“执行权” —— 人定规则（Playbook），引擎管流转与强制（Kernel），大模型只在极小颗粒度内做主执行（Worker）。

## 核心架构与机制

AWE 借鉴了操作系统（OS Kernel）的治理思想，实现了机制与策略的绝对分离：

- **机制与策略分离**：闸门过滤器位置、状态机、事件契约、挂起零消耗写死在 Kernel；节点序列、分级档位、熔断阈值、Scope白名单等业务规则放在 Playbook 动态可配。
- **统一决策闸门**：将读授权、写分级、熔断处置三类请求收进同一个闸门，统一产出结构化结果，打造“唯一安全出口”。
- **挂起零消耗**：等人审批时保存现场、销毁执行器，零算力占用；人批完后拉新执行体，基于快照重放续跑。
- **EventLog 唯一真相源**：信息的交流中枢，基于事件溯源。状态全部由事件算出，可审计、可回溯、可恢复。
- **物理隔离切断同源偏差**：通过 input_scope 物理隔断，测试者从结构上拿不到实现代码，切断同源偏差，杜绝 AI 互相包庇。
- **双层监测**：watchdog 监控系统健康，Model Monitor 监控模型动态。两者只负责汇报症状、不负责判决处置。

详细机制见 [架构说明书](docs/architecture/AWE-System-Architecture.md)。

## 架构图

| 模块交互 | 状态机 |
|:---:|:---:|
| ![模块交互](docs/architecture/images/fig_01_module-interaction.png) | ![状态机](docs/architecture/images/fig_02_state-machine.png) |

| 审批挂起恢复 | 需求追问冻结 Spec |
|:---:|:---:|
| ![审批挂起恢复](docs/architecture/images/fig_03_approval-sequence.png) | ![需求追问](docs/architecture/images/fig_04_inquiry-sequence.png) |

| 熔断流程 |
|:---:|
| ![熔断流程](docs/architecture/images/fig_05_circuit-breaker.png) |

## 核心文档导航

| 文档 | 核心内容 |  
|---|---|  
| [AWE 方法论](docs/methodology/AWE-Methodology.md) | 为何做、做什么 |  
| [架构说明书](docs/architecture/AWE-System-Architecture.md) | 系统分层、核心场景 |  
| [引擎详细设计](docs/architecture/design/AWE-Engine-Design.md) | 机制细节设计、落地边界 |  
| [场景全流程详解](docs/architecture/design/AWE-Scenario-Walkthrough.md) | 业务流转 |  
| [Mermaid 图集](docs/architecture/design/AWE-Mermaid-Diagrams.md) | 20 张图的源码 |  
| [待探索区域](docs/architecture/design/AWE-Unexplored-Areas.md) | 未开垦区域、工程化边界 |  

## 现阶段状态与 Roadmap

作为个人独立架构预研项目，AWE 已完成最核心的底层机制设计：  
机制与策略分离的边界、统一决策闸门、挂起零消耗、事件溯源与断点恢复、物理隔离、双层监测 —— 均已形成可推演、可审查的设计定稿。

工程化落地阶段需待补齐的清单：

- **工具生态与连接器（MCP）**：Tool Adapter 目前为接口定义，具体工具链待引入。
- **可视化编排界面**：暂无拖拽式前端。
- **并发压测**：架构暂未经历大规模并发验证。
- **评测门禁（Eval DevOps）**：待与外部自动化链路对接。
- **黑盒算法区域**：Model Monitor 内部判据、检索适配器与上下文装配器的具体算法、单执行体内的上下文回收等，仍在推演中。

集中记录在 [待探索区域](docs/architecture/design/AWE-Unexplored-Areas.md)：

（注：项目当前处于架构设计与机制推演阶段，暂无运行态代码；想法与实现持续迭代中。）

## 目录结构

```
docs/
├── methodology/
│   └── AWE-Methodology.md          # 方法论（先读）
├── architecture/
│   ├── AWE-System-Architecture.md  # 架构说明书
│   ├── AWE-Architecture-Source-v2.0.excalidraw
│   ├── images/                     # 五张架构图
│   └── design/
│       ├── AWE-Engine-Design.md       # 引擎详细设计
│       ├── AWE-Mermaid-Diagrams.md    # Mermaid 图集
│       ├── AWE-Scenario-Walkthrough.md# 场景全流程
│       └── AWE-Unexplored-Areas.md    # 待探索区域
```

## License

MIT

*最后更新：2026-12-01*
