
### redmaplewww

**画像（据 GitHub 公开页面，2026-12-13 核对）**：2026 年 5 月起集中公开 70+ 个仓库，主线是 Agent 工程方法论与可复用 Skill，另有简历、学术写作、制造 SOP、铁路工器具视觉识别等垂直产物；2021 年留下一个 WENO-NN 数值方法仓库，此后近五年无公开动作。语言以 Python 为主（46/73），其余 TypeScript 9、JavaScript 5、HTML 5、Rust 1。公开仓库累计约 197 star，79 关注者、0 关注、无简介。

**当前结论**：方向相关，但按第二节四条门逐条核，目前没有一件能标"已过门"。以下为**候选登记**，不是合格认定。日期列为仓库最后更新时间。

| 项目 | 一句话 | 形态 | 主张为旗帜产物 | 日期 |
|---|---|---|---|---|
| [agentops-awesome-list](https://github.com/redmaplewww/agentops-awesome-list) | Agent 项目完整性自检清单：39 项架构基线、T0–T4 难度档、E0–E4 证据分级、七道门 | 公开仓库，清单为 Markdown | 否（未主张） | 2026-07-11 |
| [DeepReason-Agents-Framework](https://github.com/redmaplewww/DeepReason-Agents-Framework) | 本地优先的重推理多 Agent 骨架：证据账本 jsonl、allow/interrupt/deny 三态门、提案制自进化 | 公开仓库，含可运行 Python 实现 | 否（未主张） | 2026-09-12 |
| [project-to-act](https://github.com/redmaplewww/project-to-act) | 中文项目治理 Skill：唯一事实源五文档、有界历史、验收证据与 Gate | 公开仓库，含初始化脚本 | 否（未主张） | 2026-09-28 |
| [agent-development-skill](https://github.com/redmaplewww/agent-development-skill) | 九阶段 Agent 开发生命周期，越级或缺证据即失败关闭 | 公开仓库，SKILL + 生命周期文件 | 否（未主张） | 2026-08-02 |
| [memory-hub](https://github.com/redmaplewww/memory-hub) | 三层记忆模块：写入回执、冲突消解、注入式降级，纯标准库可跑 | 公开仓库，含 49 个测试 | 否（未主张） | 2026-09-26 |
| [anchorline](https://github.com/redmaplewww/anchorline) | 长周期开发的基线宪章插件：证据绑定代码树哈希，改码后自动标"待重验" | 公开仓库，含校验脚本 | 否（未主张） | 2026-12-08 |
| [learn-everything](https://github.com/redmaplewww/learn-everything) | 学习 Agent：选题→知识路线→RAG 问答→FSRS 复习，Windows 桌面应用 | 公开仓库，可打包 exe | 否（未主张） | 2026-07-04 |
| [AI-resume-assistant](https://github.com/redmaplewww/AI-resume-assistant) | 逐段引导的技术简历写作 Skill：事实核验、不代写、不虚构指标 | 公开仓库，SKILL.md + references | 否（未主张） | 2026-07-18 |

**逐门核查**

| 门 | 结论 | 依据 |
|---|---|---|
| 能拿到 | 部分是 | 仓库公开可克隆；但多数未声明 License，`project-to-act` README 明写"当前仓库尚未指定开源许可证"，再分发与商用状态不明 |
| 能跑 | 部分 | README 多有快速开始与命令，但大量假定 Windows/PowerShell 与 Codex 目录；未见第二人复现记录 |
| 有前提 | 否 | 上述 8 个候选里，0 个写明"什么条件下失效"；README 主要在讲解决什么痛点 |
| 能分离 | 是，但有宿主绑定 | 文档、配置、脚本齐全；多个 Skill 绑定 `~/.codex/skills`、Antigravity/ZCode 目录约定，作者停手后需迁移 |

**一个必须标出的区分**：这批仓库里真正"代码级强制"的只有三处——`project-to-act` 的初始化脚本、`anchorline` 的校验脚本、`DeepReason` 的 gates 模块；其余大量"门禁"写在 SKILL.md 里，靠模型自觉执行。登记时应按这个区别标注，不能一概写成"有门禁"。

**为什么仍不标合格**：四条门里"有前提"与"授权"两项不满足。等作者补上失效条件与许可证，或有人照做跑通并留下记录，再改这一行——按第三节，这里不做事前审批，只做事后记录。

**上这页 ≠ 认同**：他在这一节出现，依据是方向相关的公开产出，**不是**他认同这面旗帜；在四门核完之前，也不构成"合格件"的认定。写在这里，是为了防止以后有人拿这页当"同盟名单"用。
