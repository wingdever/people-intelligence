# 项目索引

## 命名

```
project-name(author-name(platform-name))
```

- **`platform-name`**：代码托管平台，例如 `github`／`gitee`／`gitlab`。它的作用只有一个——**消除重名**。同一个作者名在不同平台上可能是不同的人，同一个项目名在不同作者名下也可能是不同的东西；带上平台，标识才唯一。
- **填的是原件所在地，不是镜像地。** 多个平台都有一份时，取该项目**主维护、最早发布**的那一处；镜像、备份、转贴都不改标识。写错了等于指错门，别人顺着标识找不到原件。
- **`author-name`**：发布者的账号名，不是真名。
- **`project-name`**：项目名本身，小写加连字符。

**这是标识，不是授权。** 写全是为了让人能找到原件、知道该找谁问；它不表示谁拥有什么，也不禁止任何人 fork 或用同样的名字另作一版（见 `../README.md` 0.1、`../flag/open-questions.md` R2）。

**目录名用短名，全标识写在表里。** 目录名带括号不方便路径和命令行，所以目录保持 `项目名/`；唯一标识记在下表的「标识」列。需要严格引用时用标识。

## 范围

本目录跟踪两类项目，用「状态」列区分，不靠目录位置：

- **本仓库孵化的**：如 `coop-agent`，目录里放的是项目本身（草案、讨论、观察口径）。
- **被观察的外部项目**：如 `cangqiong3`，目录里放的是对该项目的描述与核查，不复制它的源码，不替它维护，也不主张归属。`标识` 是标识，不是授权。

外部项目要写清三件事：发布主体（可能是一个组织）、作者（具体的人，见 `../authors/`）、原件地址。三者混为一谈，读者就会以为组织是人、或者以为这个项目是我们的。

## 目录

| 项目 | 标识 | 作者 | 一句话 | 状态 |
|---|---|---|---|---|
| [`coop-agent`](coop-agent/README.md) | `coop-agent(wingdever(github))`（实现时另建仓库） | wingdever | 代表一个主体与他人合作；核心是通信契约 | 草案（不在此仓库实现） |
| [`cangqiong3`](cangqiong3/README.md) | `mind-upload-consciousness-upload-immensity-3(mind-uploading(github))` | 李旻恒（matterwavewenhao3）、胡灵盛（HLSSLH-hls） | 把一个人的情绪习惯、行为习惯、自传体记忆编码成 8 类 TXT 再跑起来的"意识引擎" | 外部项目，非本仓库孵化；0 件过门（2026-12-13 核对） |

> 本仓库自身：主地址在 <https://github.com/wingdever/people-intelligence>；日常推送与交互走 Gitee（<https://gitee.com/wingdever/people-intelligence>），再由 Gitee 同步到 GitHub。
