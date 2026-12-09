# tool-finder（工具查找器）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.2-blue.svg)](SKILL.md)
[![GitHub stars](https://img.shields.io/github/stars/jessealexander3263-dot/tool-finder?style=social)](https://github.com/jessealexander3263-dot/tool-finder)

**别再为每次选工具花 3 万多 token 了。**

Agensi 上也可免费获取：[Tool Finder on Agensi](https://agensi.io/skills/tool-finder)

tool-finder 用一张约 1,170 token 的精简索引，从一个庞大的工具库里给每个项目找到合适的工具、Skill、模型或 Hugging Face 资源，不用把整张图都读一遍。路由决策是一样的，**省约 95% 的 token**。它还记住哪些好用，越用越聪明。

任何能读 `SKILL.md` 的 Agent 都能用：Claude Code、Cursor、Codex CLI、Gemini CLI、Pi 等。不用编译、没有依赖、不用 API key、不用服务器。

| 路由一个项目 | 整图全读 | tool-finder |
|---|---|---|
| Token | 约 3–5 万 | 约 1,170 |
| 记住哪些好用 | 没有 | 有（`MEMORY.md`） |
| 安装 | — | 拷一个文件夹 |

## 适合谁

- **跑 coding agent 的开发者**——每个项目都选对工具，不烧上下文。
- **工具库攒了 300+ 的人**——不用每次重读一整张清单。
- **按 token 付费的人**——选一次工具的成本降到约 1,200 token。

## 解决什么问题

Leo 的 AI 模型规划图（`aimo-xing-gui-hua-tu`）有 **10 列、354 张卡**：GitHub Skill 77 张、14 类，Hugging Face 35 项、7 组，再加上模型、Agent、平台、插件、数据、工具、环境、机器人、视频制作。

AI 做项目时，每次把整张图都读一遍，大概要花 **3–5 万 token**，其中大部分卡跟当前任务根本没关系。又贵、又慢，还挤占了真正干活的上下文。

`tool-finder` 用两层设计解决这个问题：

1. **一张精简索引（约 1,170 token）**——类名、每个类什么时候用、每类最常用的 3–5 个工具。AI 先读它。
2. **按需查详情**——只有索引定不下来时，才去图里查*那一个类*的详情，绝不整图全读。

结果：跟整图全读相比，**省约 95% 的 token**，路由决策是一样的。

## 里面有什么

| 文件 | 用途 |
|---|---|
| `SKILL.md` | Skill 本体：路由协议、token 预算、精简索引、HF 索引、模型路由、长期记忆规则。先读这个。 |
| `skill.yaml` | Skill 元数据（名字、版本、描述）。 |
| `MEMORY.md` | 长期记忆：每类任务的首选工具、项目日志、降级规则。Skill 越用越聪明就靠它。 |
| `README.md` | 英文版 README。 |
| `README.zh-CN.md` | 本文件（中文版 README）。 |
| `USAGE.md` | 详细使用说明（英文）。 |
| `USAGE.zh-CN.md` | 详细使用说明（中文）。 |

## 快速开始

### 1. 安装

把这个文件夹拷到你的 Agent 的 skills 目录，或者直接指向这个仓库。不用编译、没有依赖、不用 API key。

```bash
git clone https://github.com/jessealexander3263-dot/tool-finder.git
```

### 2. 使用

开始做项目时，告诉 AI：

> 先用 tool-finder 这个 skill。先读它的精简索引，挑 1–3 个候选工具，定不下来再去查那个类的详情。

整个流程就是这样。完整协议见 `USAGE.zh-CN.md`。

### 3. 让它记住

每个项目做完，在 `MEMORY.md` 里追加一条：

- 日期
- 任务
- 选了哪个工具
- 好用吗？（好用 / 不好用）
- 一句话原因

下次遇到类似任务，Skill 会先查 `MEMORY.md` 再查索引。以前好用的工具优先；同一个任务类型里失败两次的工具会被降级，不再优先推荐——记录保留，只是先不推。

## 路由协议（摘要）

**第一步——只读精简索引。**
把任务对上一个类，再对上这个类里的 1–3 个候选工具。先别打开图。给每个候选按任务贴合度打 0–3 分（MEMORY.md 里说它对这类任务好用再 +1 分），分数最高的获胜。

**第二步——只查一个类，不够再查。**
索引定不下来，才去图 `aimo-xing-gui-hua-tu` 里查那一个类的详情。绝不整图加载，绝不列出全部 354 张卡。

**第三步——没有匹配就直说。**
没有类能对上，就一句话说明，并问用户需要哪种工具。不要猜工具，不要编工具名、星数或链接。

## 快速发现

候选不只是列出来，还要打分排出来。第一步给每个候选按任务贴合度打 0–3 分；MEMORY.md 里说它对这类任务好用，再 +1 分。分数最高的获胜，分数写在每个候选旁边。匹配是双语的：中文任务同时匹配中文类名和英文工具名/描述，英文任务也一样。详情是按需加载：只查赢家那一个类，绝不整图全读。

这个思路来自 skill-router（SKRT，https://www.agensi.io/skills/skill-router-1），Agensi 上一个给大型 SKILL.md 库做快速发现的免费 skill。tool-finder 拿了它的排名、双语匹配和按需加载，但保持零基建：不用二进制、不用向量索引、不用 hook，文本索引就是快速通道。

## Token 预算

- 绝不整图全读（约 3–5 万 token）。
- 候选工具上限 **3 个**。
- 每个候选一句话理由。
- 先查 `MEMORY.md` 里的首选工具，再查索引。

## 精简索引一览

| 类 | 什么时候用 |
|---|---|
| 一、调研与搜索抓取 | 找资料、做调研、抓页面 |
| 二、语音转写 | 音视频转文字 |
| 三、视频制作 | 做视频、剪视频、拆解视频 |
| 四、多模态理解 | 让模型读 PDF、文档、图片、音频 |
| 五、编程开发与代码评审 | 写代码、审代码、跑工程流程 |
| 六、设计与视觉 | 设计页面、图表、视觉 |
| 七、营销与电商 | SEO、社媒、电商内容 |
| 八、写作与文案 | 写东西、去 AI 味，中英文都行 |
| 九、安全、合规与评测 | 找 bug、逆向、过应用商店审核 |
| 十、逻辑与工程方法 | 规划项目、设计工作流、搭逻辑结构 |
| 十一、提示词工程与技能合集 | 写提示词、从大合集里挑 Skill |
| 十二、Agent 基础设施与效率 | 让 Agent 更快、更便宜、能调桌面软件 |
| 十三、蒸馏 | 把一个人、同事或模型蒸馏成 Skill 或数据集 |
| 十四、游戏开发 | 做游戏 |

另外还有 7 组 Hugging Face（蒸馏模型、蒸馏数据集、蒸馏工具/教程/Space、去味检测模型、去味改写模型、去味 Space、其他能力类资产指针）和 12 组模型——包括**中国近期新模型 · 2026 秋冬批次**：MiniMax M2.1、MiniMax M3.1 Flash、MiniMax M4、GLM-5.4 / GLM 4.7、Qwen4-Max、Step 5、腾讯 Hy4、ERNIE 5.5 Flash Base。

每类最常用的工具见 `SKILL.md` 里的完整索引。

## Hugging Face 和 GitHub 要分开

HF 的东西是**模型、数据集或 Spaces，不是 SKILL.md 技能**。不要把 HF 的东西叫成 Skill。分开路由：任务需要一个能跑、能微调的模型，看 HF 索引；需要一个能装进 Agent 的 Skill，看 GitHub 索引。

## 模型路由

模型选择和 Skill 选择分开路由，同样遵循最少 token 原则。

- 通用编码 / Agent 任务：先看 Claude Fable 5.2、GPT-6 Astra、Gemini 4 Carbon 或 Grok 4.7。
- 便宜的开源权重任务：先看 DeepSeek V4 Pro / V4.1 Flash，或 Kimi K3.1 Pro。
- 近期中国模型：先看中国近期新模型那组（见上）。
- 音频 / 视觉 / 生图 / 生视频：看对应的多模态组。
- SubQ Savant 只是观察项，没问过 Leo 别直接选它。

## 长期记忆

`MEMORY.md` 是这个 Skill 的记忆，里面有：

- **首选工具**——每类任务一个，从真实项目结果里选出来的。
- **项目日志**——每个项目选了什么、好不好用。
- **降级**——同一类任务失败两次的工具，不再优先推荐。
- **Leo 明确指定的选择**——永不覆盖。Leo 说过用哪个，下次同类任务就用哪个。

记忆刚开始几乎是空的（只有建 Skill 这一条），用过几个项目后才越来越有用。这是特意设计的——它记的是*你自己*的实战结果，不是别人的猜测。

## 事实来源

事实来源是图 `aimo-xing-gui-hua-tu`。索引里的星数是 **2026-12-07 从图里取的快照**，有些是作者自己报的、没独立验证过（`SKILL.md` 里标了 `*`）。如果某个数字会影响决策，做决定前先去图里或原仓库核对一下。

## 许可证

MIT——随便用、随便 fork、随便改成你自己的工具库。如果你改编，索引换成你自己的类和常用工具就行，路由协议和记忆规则留着，那部分才是省 token 的关键。

## 作者

2026-12-07，JA（JesseAlexander）为 Leo 做的。它路由的那张图是 Leo 收集的 AI 模型规划图。
