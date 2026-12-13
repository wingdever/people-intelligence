# 苍穹3号（Cangqiong 3 / immensity 3）

> 标识 `mind-upload-consciousness-upload-immensity-3(mind-uploading(github))` ｜ 发布主体：组织 `mind-uploading`（非作者）
> 作者：李旻恒（[matterwavewenhao3](../../authors/matterwavewenhao3/matterwavewenhao3.md)）、胡灵盛（[HLSSLH-hls](../../authors/hlsslh-hls/hlsslh-hls.md)）
> 原件：<https://github.com/mind-uploading/mind-upload-consciousness-upload-immensity-3>
> 状态：外部项目，非本仓库孵化；**0 件过门**（2026-12-13 核对），最后提交 2026-11-19

**一句话**：把一个人的情绪习惯、行为习惯、自传体记忆编码成 8 类 TXT，再用「全局工作空间 + 一阶马尔可夫 + Q 表」驱动一个回合制循环。

不是 LLM：无预训练、无反向传播，唯一的神经网络是 VGG16（去全连接层）用来提视觉特征。

---

## 一、架构

七个模块共享一块「黑板」，没有中心调度器，靠状态读写耦合。

```mermaid
flowchart TB
    subgraph 输入
        CAM["摄像头"] --> VGG["VGG16 去全连接<br/>全局平均池化 → 512 维"]
        VGG --> ART["ART 聚类<br/>余弦相似度 + 警戒值"]
        ART --> SEN["知觉概念 senlist"]
        SENT["输入句"] --> DICT["词典<br/>正向最大匹配分词"]
        DICT --> SEN
    end

    WS["全局工作空间 extend_senlist<br/>上回合行为 + 本回合知觉 + 内省内容<br/>负号概念做抑制"]
    EMO["价值：查情绪习惯<br/>+ 沿转移矩阵推 5 步"]
    V["v = 喜 − 哀（各截断 0–5）"]
    CHOOSE["行为：psav 三级匹配<br/>取 v 最大的动作"]
    EXEC["执行：键鼠 / 报告意识体验<br/>/ 更新 SOM / 生成句子"]
    MAR["世界模型：一阶马尔可夫<br/>p 更新为 0.8p + 0.2×观测"]
    MEM["自传体记忆<br/>append（知觉, 行为, v）"]
    TXT[("8 类 TXT<br/>版本号 = 文件名后缀")]
    PAST["上回合 pactlist"]

    SEN --> WS
    PAST --> WS
    WS --> EMO --> V --> CHOOSE --> EXEC
    EXEC --> PAST
    EXEC --> MEM --> TXT
    EXEC --> MAR
    MAR -->|预测下一状态| EMO
```

模块之间不直接调用：`公共状态.py` 里约 30 个全局变量当黑板，谁写谁读。这条线上画不出来，省略。

## 二、一个回合的时序

```mermaid
sequenceDiagram
    participant 环境
    participant 工作空间 as 全局工作空间
    participant 价值
    participant 行为
    participant 世界 as 世界模型
    participant 记忆

    环境->>工作空间: 知觉概念（摄像头或输入句）
    工作空间->>工作空间: 上回合行为 + 本回合知觉 + 内省，负行为抵消
    工作空间->>价值: 当前状态
    价值->>价值: 查情绪习惯 + 沿转移矩阵推 5 步
    价值-->>行为: v = 喜 − 哀
    行为->>行为: psav 匹配，选动作
    行为->>环境: 执行（键鼠 / 报告 / 造句）
    行为->>世界: 观测到的状态转移
    世界->>世界: p 更新为 0.8p + 0.2
    世界-->>价值: 供下一轮预测
    行为->>记忆: 追加 [知觉, 行为, v]
    记忆->>记忆: 每回合导出到「自动保存」版本
```

## 三、数据结构

全部是普通 Python 嵌套 list，没有张量。自下而上五层：概念 → 状态 → 价值 → 动作 → 记忆。

```mermaid
flowchart LR
    C["概念 = 字符串<br/>螺旋藻 / 黄色 / 加纯净水"] --> SEN["senlist<br/>[概念, 概念, …]"]
    SEN --> ST["state = psenlist + pactlist<br/>马尔可夫链的键"]
    ST --> TM["transmatrix<br/>每个状态一行：next、p、times"]
    ACTL["actlist<br/>[行为概念, …]"] --> PSV["psav<br/>psen + act + v<br/>Q 表的一行"]
    SEN --> PSV
    ST --> PSV
    PSV --> AH["acthablist<br/>[psav, psav, …]"]
    HAP["情绪习惯<br/>概念组 + 分值 0–5"] --> HS["haphablist / sadhablist"]
    PSV --> AL["自传体记忆<br/>senlist + actlist + vsum"]
    D["词典 [词, 概念, 权重]"] --> WT["词转移 [前词, 后词, 权重]<br/>稀疏 bigram"]
    AL --> TXT[("8 类 TXT")]
```

**持久化**：8 类 TXT — 行为空间、行为习惯、喜习惯、哀习惯、自传体记忆、状态转移矩阵、词典、词转移矩阵（另加 ART 原型 CSV）。`。` 分隔概念、`；` 分隔字段、`、` 分隔数值。

## 四、算法

### 4.1 动作选择与价值更新

```mermaid
flowchart TD
    S["当前知觉 senlist"] --> M1{"有 psen 与之完全相等？"}
    M1 -- 是 --> A1["取 v 最大的 psav 的 act"]
    M1 -- 否 --> M2{"有 psen ⊂ senlist<br/>且 v 高于阈值？"}
    M2 -- 是 --> A2["沿用该 act，并泛化成新 psav"]
    M2 -- 否 --> A3["不动作，记 [senlist, [], 0]"]
    A1 --> EX["执行 actlist"]
    A2 --> EX
    A3 --> EX
    EX --> TD["TD 误差 δ = vsum − Q<br/>Q = Q + 0.3δ（回传最近 5 步）"]
    TD --> LOW{"Q ≤ 调整阈值？"}
    LOW -- 否 --> END["进入下一回合"]
    LOW -- 是 --> SEARCH["用世界模型搜替代动作<br/>候选动作做 5 步 rollout"]
    SEARCH -->|找到更高期望值| REP["替换 act，按新结果重估"]
    SEARCH -->|搜不到| RAND["随机增删动作<br/>Q 乐观地设为 阈值+1"]
    REP --> END
    RAND --> END
```

### 4.2 情绪：五步概率展开

```mermaid
flowchart LR
    S0["当前状态"] --> H["命中情绪习惯？<br/>分值 × 当前路径概率"]
    H --> P["沿 transmatrix 取下一状态<br/>概率相乘"]
    P -->|"未满 5 步"| H
    P -->|"满 5 步"| SUM["累加得 喜 / 哀"]
    SUM --> CLIP["各自截断到 0–5"]
    CLIP --> V["v = 喜 − 哀"]
```

### 4.3 动作分解：反向链式规划

```mermaid
flowchart TD
    G["目标动作"] --> Q{"有『以它结尾且概率 ≥0.5』<br/>的前置状态？"}
    Q -- 有 --> R["用前置状态替换目标<br/>计数 −1"]
    R -->|"次数未用尽"| Q
    Q -- 没有 --> W["写入 want_learn_list<br/>『想做但不会做』"]
    R -->|"次数用尽"| OUT["输出分解后的动作序列"]
```

**其余几条一句话**：视觉 = ART 在线聚类 + 活跃度 ×0.9 衰减淘汰；分词 = 正向最大匹配；造句 = 束宽 1 的 bigram 贪心解码；情绪习惯 = 1/5 概率 +1 强化、1/100 概率 −1 遗忘。

## 五、四门核查

| 门 | 结论 | 依据 |
|---|---|---|
| 能拿到 | 部分是 | 公开可克隆；**无 LICENSE**，README 只写 "open for research purposes"，是限制不是授权 |
| 能跑 | 未验证，倾向可疑 | Quick Start 指向 `…20261118`，实际目录 `…20261119`；启动需导入记忆版本，没有就退出；依赖 TensorFlow / OpenCV / pyautogui，未锁版本，Windows 导向 |
| 有前提 | 作者未写，登记人代填 | 概念表未覆盖的场景无法知觉；无摄像头视觉退化；Linux 下 pyautogui 与摄像头不可用 |
| 能分离 | 是，有宿主绑定 | 源码与 8 类 TXT 格式齐全；但绑 Windows、绑 TensorFlow 旧 API、绑摄像头 |

## 六、本目录其他文件

- [`observation.md`](observation.md)：复现日志，**目前尚未复现**
- [`structure.md`](structure.md)：数据结构与算法的文字版笔记，含复杂度与代价