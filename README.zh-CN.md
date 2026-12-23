# Catch Me First

[![skills.sh 安装量](https://skills.sh/b/kylezsk555-code/catchmefirst)](https://skills.sh/kylezsk555-code/catchmefirst/catch-me-first)

[English](README.md) · **简体中文** · [安装](#安装) · [示例](examples/two-researchers.md#新论文)

**Skill 可以复制，研究判断力需要经年积累。**

让你的研究拥有长期记忆。将顶刊论文背后的思考方式与自己的研究经验，沉淀为个人知识库，帮助你发现研究方向、挑战既有假设、撰写论文和核查证据。

![选题时发现已有类似研究，收数据前补上工作量题项，投稿前收窄因果结论](examples/catch-me-first.zh-CN.gif)

*虚构案例，取材于[四天工作制示例](examples/four-day-week.zh-CN.md)。*

## 快速安装

[Claude ZIP](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) · [Gemini ZIP](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-gemini.zip) · [通用 Markdown](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-any-ai.md) · [详细安装说明](#安装)

**Claude Code / Codex** · Node.js 22.20+

```bash
npx skills add kylezsk555-code/CatchMeFirst
```

<details>
<summary>阅读动图文字版</summary>

- **动笔前**　论文 A 已研究过四天工作制。先说明你要回答哪个新问题，再决定能否声称首创。
- **收数据前**　你想研究工作量的变化，问卷却只测了工作满意度。加入工作量题项，安排前后两次测量。
- **投稿前**　论文 A 没有对照组。可以报告改制后工作满意度上升，无法单凭这项调查认定是改制造成的。

</details>

## 同一篇论文，不同的回答

两位研究者用同一个 skill，问同一句话：“这篇论文对我有什么影响？”新论文发现，提醒短信起初能提高志愿者出勤，后来增幅缩小了。

| | 知识库里已有 | skill 指出 |
|---|---|---|
| **Mina** | “提醒能让志愿者持续参加”，依据是三周的数据 | 收窄这个判断，并在下一项研究开始前考虑增加更晚的测量 |
| **Tomas** | 一个放弃过的想法，当时没办法区分两种解释 | 论文提出可比较两种解释预测的时间变化，这个想法值得重看 |

skill 文件一模一样，不同的是每个人存下的内容。[查看完整示例](examples/two-researchers.md#新论文)，数据均为虚构。

## 它怎样和你一起积累

| | 会做什么 | 不会做什么 |
|---|---|---|
| **Connect 连接** | 拿新论文对照你存过的内容，看它支持、反驳或改变了什么，有没有让旧想法重新值得考虑 | 硬凑联系。最多列三条，没有就直说 |
| **Learn 学习** | 记下一篇论文怎样论证、这种方法适合什么情况、有什么局限 | 声称知道作者当时怎么想 |
| **Evolve 进化** | 有了新证据、新结果或新反馈时，指出哪些旧判断需要重看 | 擅自改你的判断，或看过结果后改写原假设 |

判断和写作规则的每次改动都由你决定。原来的说法和修改理由都会保留。

**从手上有的材料开始**

> 用这些论文和我的笔记，帮我建一个研究知识库。

> 这篇新论文对我有什么影响？

> 这是我的研究结果。哪些旧判断需要重看？

所有内容都以普通的 Markdown 文件存在你自己的文件夹里，可以直接看、直接改，也能带到别的 AI 应用。

```text
research/
├── index.md        总索引，每篇论文、每项研究、每条判断一行
├── judgments.md    判断、论证方法和放弃的想法，附理由
├── projects/       每项研究的设计、结果和决定
├── notes/          文献笔记
├── feedback.md     收到的意见和处理情况
└── my-rules.md     经你同意的写作规则
```

## 不建知识库也能用

只有一句话或一份草稿，也可以直接开始。**每次起草和改写后，它都会自动核对原意和已有证据。** 没有实质问题，就直接交稿，不附一堆批评。

> “四天工作制让员工更快乐。”

| 原句中的词 | 证据允许写到哪一步 |
|---|---|
| **员工** | 问卷只覆盖两家公司，需要限定人群。 |
| **让** | 问卷没有对照组。随机实验在六个月时的结果也不足以确认因果效应。 |
| **更快乐** | 研究测量的是工作满意度，访谈描述了个人体验，均未直接测量总体幸福感。 |

**建议稿**　两家公司的员工在改为四天工作制后报告了更高的工作满意度。另一项随机实验在六个月后未检出两组工作满意度的显著差异。

| 手上的材料 | 可以这样问 |
|---|---|
| 一句没把握的英文 | 用中文告诉我这句话到底说了什么，是不是我的意思。 |
| 一句话和对应论文 | [哪些词超出了原文证据？](examples/four-day-week.zh-CN.md)帮我改成证据能支持的最强表述。 |
| 笔记或提纲 | 根据我的笔记起草这一节。 |
| 问卷或访谈提纲 | 下周开始收数据，有什么现在不问以后会后悔？ |
| 两轮批注和新稿 | [哪些导师意见真的冲突？](examples/feedback.md)列出已落实的修改，再给我一页下次开会用的提纲。 |
| 修改过的研究设计 | [哪里还在沿用旧设计？](examples/revision.md) |

用你习惯的语言提问就行。

## 安装

按你用的应用，选一个文件。

| 你用的应用 | 用这个 | 目前核对过 |
|---|---|---|
| **Claude** 网页版或桌面版 | [catch-me-first.zip](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) | 安装包格式 |
| **Claude Code** 或 **Codex** | 下面的命令 | 格式和安装 |
| **Gemini** 网页版 | [catch-me-first-gemini.zip](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-gemini.zip) | 安装包格式，尚未在 Gemini 中试用 |
| **其他能上传文件的 AI** | [catch-me-first-any-ai.md](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-any-ai.md) | 单文件版试用一次 |

三个文件的指引内容相同。请下载上面的同名文件，不要选 GitHub 自动生成的 Source code 压缩包。[测试结果与局限](tests/scenarios.md)

**Claude 网页版或桌面版**　如有需要，先在设置中开启代码执行和文件创建。进入 **Plugins → Add → Upload plugin**，选择 ZIP。旧界面在 **Customize → Skills → Upload**。团队工作区可能限制上传。[Claude 官方说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

**Claude Code 或 Codex**　有 Node.js 22.20 或更高版本时，在项目目录运行。想在所有项目中使用，末尾加 `-g`。

```bash
npx skills add kylezsk555-code/CatchMeFirst --skill catch-me-first
```

也可以把 [catch-me-first 文件夹](skills/catch-me-first)复制到 `~/.claude/skills/`（[Claude Code](https://code.claude.com/docs/en/skills)）或 `~/.agents/skills/`（[Codex](https://learn.chatgpt.com/docs/build-skills)）。Cursor、GitHub Copilot 等能读取 `SKILL.md` 格式的应用应当也能用同一个文件夹，但尚未测试。

**Gemini**　在 gemini.google.com 打开 **Customize → Skills → Create → Upload**，选择 Gemini 版 ZIP。[Gemini 官方说明](https://support.google.com/gemini/answer/17094296)

**其他 AI**　上传 `.md` 文件，写“请按附件 Catch Me First 的说明帮我”，再接上你的问题。它不会自动启用，每个新对话都要重新附上，或长期放在项目里。如果你的 ChatGPT 工作区允许[上传 skill](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)，也可以试试 `catch-me-first.zip`，目前尚未测试。

## 保存进度，下次继续

**能读写文件夹时**，例如在 Claude Code 或 Codex 里，说“保存我的研究进度”。skill 会写入项目内的 `research/`，下次直接读取。

**不能读写文件夹时**，说“导出我的研究进度”，你会得到一份 `catch-me-first-project.md`。自己保存好，下次附上最新版，说“继续之前的研究”。

只安装 skill 不会产生记忆，你开口之前它什么都不会存。请只存结果摘要，不要存参与者的原始数据，也不要把 `research/` 放进公开仓库。

## 它需要什么，做不到什么

- **要核对证据，请附上原文。** 有全文，才能核对说法、数字和引文。只有摘要或链接时，它只按能读到的部分判断，其余标为未核实。起草、改稿和处理反馈不一定需要论文。
- **它会出错。** 存下的笔记也可能带着错误一直传下去。每条内容会标明是原文发现、作者观点还是推论，但正式引用前请重新打开原文。
- **它只知道你存过的和它搜到的。** 它并不了解整个领域。“这次没搜到”不等于“没人做过”。
- **它帮你积累判断的依据，不能代替你判断。** 用它能否提升判断力，我们没有测试过。
- **最适合**社会科学和管理学的实证研究，包括问卷、实验和访谈。其他学科也可以用来读文献、改稿和处理反馈，方法建议请自行判断。它不跑统计、不核对数学证明，也不排版稿件。
- **隐私**　skill 只含说明文件，没有服务器。你使用的 AI 服务会处理你提供的内容。请先移除敏感信息，并遵守研究伦理要求和期刊的 AI 使用披露规定。

<details>
<summary>方法来源与延伸阅读</summary>

选题与写作部分参考了以下公开发表的方法文章。文章作者没有参与本项目。用于自己的论文时，请先核对原文。

- Davis (1971). [That’s Interesting!](https://doi.org/10.1177/004839317100100211)
- Alvesson & Sandberg (2011). [Generating Research Questions Through Problematization](https://doi.org/10.5465/amr.2009.0188)
- Sparrowe & Mayer (2011). [Grounding Hypotheses](https://doi.org/10.5465/amj.2011.4001)
- Zhang & Shaw (2012). [Crafting the Methods and Results](https://doi.org/10.5465/amj.2012.4001)
- Geletkanycz & Tepper (2012). [Discussing the Implications](https://doi.org/10.5465/amj.2012.4002)

</details>

## 反馈与许可

欢迎[提交问题](https://github.com/kylezsk555-code/CatchMeFirst/issues)，写明使用平台、虚构或经过脱敏的提问、预期结果和实际表现。请勿附上未发表稿件、参与者资料或受版权保护的原文。

[MIT 许可证](LICENSE)
