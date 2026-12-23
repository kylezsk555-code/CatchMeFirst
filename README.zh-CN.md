# Catch Me First

[![skills.sh 安装量](https://skills.sh/b/kylezsk555-code/catchmefirst)](https://skills.sh/kylezsk555-code/catchmefirst/catch-me-first)

[English](README.md) · **简体中文** · [下载 Claude 安装包](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) · [安装说明](#安装)

**在别人指出之前，先帮我发现。**

**用 AI 写，每一句都站得住。**

从读文献、找方向、设计研究到写论文和回应审稿意见，Catch Me First 都能帮忙。给它笔记或研究框架，它可以直接起草正文，也能按导师或审稿人的反馈修改你的初稿。

**每次起草和改写后，它都会自动核对原意和已有证据。** 哪句话说过了头，哪里还缺来源，它会具体指出。没有实质问题，就直接交稿。

![选题时发现已有类似研究，收数据前补上工作量题项，投稿前收窄因果结论](examples/catch-me-first.zh-CN.gif)

*虚构案例，取材于[四天工作制示例](examples/four-day-week.zh-CN.md)。*

## 快速安装

[下载 Claude 安装包](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) · [详细安装说明](#安装) · [English guide](README.md#install)

**Claude Code 或 Codex**　有 Node.js 22.20 或更高版本时，在项目目录运行

```bash
npx skills add kylezsk555-code/CatchMeFirst
```

<details>
<summary>阅读动图文字版</summary>

- **动笔前**　论文 A 已研究过四天工作制。先说明你要回答哪个新问题，再决定能否声称首创。
- **收数据前**　你想研究工作量的变化，问卷却只测了工作满意度。加入工作量题项，安排前后两次测量。
- **投稿前**　论文 A 没有对照组。可以报告改制后工作满意度上升，无法单凭这项调查认定是改制造成的。

</details>

**读文献 → 想方向 → 写论文 → 查证据 → 改稿件**

从任意一步开始，用你习惯的语言提问。无需建库、填写研究档案或配置 API 密钥。

## 这句话真的能写吗？

> “四天工作制让员工更快乐。”

| 原句中的词 | 证据允许写到哪一步 |
|---|---|
| **员工** | 问卷只覆盖两家公司，需要限定人群。 |
| **让** | 问卷没有对照组。随机实验在六个月时的结果也不足以确认因果效应。 |
| **更快乐** | 研究测量的是工作满意度，访谈描述了个人体验，均未直接测量总体幸福感。 |

**建议稿**　两家公司的员工在改为四天工作制后报告了更高的工作满意度。另一项随机实验在六个月后未检出两组工作满意度的显著差异。

## 直接试试

| 手上的材料 | 可以这样问 |
|---|---|
| 一句没把握的英文 | 用中文告诉我这句话到底说了什么，是不是我的意思。 |
| 一句话和对应论文 | [哪些词超出了原文证据？](examples/four-day-week.zh-CN.md)帮我改成证据能支持的最强表述。 |
| 两轮批注和新稿 | [哪些导师意见真的冲突？](examples/feedback.md)解释含糊的批注，列出已落实的修改，再给我一页下次开会用的提纲。 |
| 修改过的研究设计 | [哪里还在沿用旧设计？](examples/revision.md)只检查正式研究的改动，保留预研究的真实记录。 |

它还可以从已有笔记寻找研究方向，按需对照概念与量表，或在收数据前检查问卷和访谈提纲。多项研究会分开记录计划与实际进度。重复出现的反馈可以成为候选写作规则，是否采用由你决定。

## 安装

**Claude 网页版或桌面版**

1. [下载 catch-me-first.zip](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip)。在 [Releases](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest) 页面请选同名附件，避免下载 GitHub 自动生成的 Source code 压缩包。
2. 如有需要，先在设置中开启代码执行和文件创建。选择 **Plugins → Add → Upload plugin**，上传 ZIP。旧界面可从 **Customize → Skills → + → Create skill → Upload a skill** 进入。团队工作区可能限制上传。[Claude 官方说明](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
3. 新建对话，附上论文或粘贴示例，直接提问。

**Claude Code 或 Codex**

复制完整的 [catch-me-first 文件夹](skills/catch-me-first)，确保目标文件夹内第一层就是 `SKILL.md`。

| 应用 | 个人安装位置 | 需要时直接调用 |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/catch-me-first/` | `/catch-me-first` |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/catch-me-first/` | `$catch-me-first` |

若希望在所有项目中使用，可以通过 [Skills CLI](https://github.com/vercel-labs/skills) 全局安装。

```bash
npx skills add kylezsk555-code/CatchMeFirst --skill catch-me-first -g
```

**ChatGPT 网页版**　能否[上传自定义 Skill](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)取决于工作区和权限。当前安装包尚未在该平台实测。

## 换个对话，继续研究

说一句“保存我的研究进度”。能访问项目目录时，Skill 会按需把文件保存在项目内的 `research/` 下。网页端无法直接访问文件夹时，可以导出一份 `catch-me-first-project.md`，下载或复制保存。下次附上最新版，说“继续之前的研究”即可。要核对原句时，请再次提供对应原文。

进度文件记录保存偏好、研究决定、反馈状态、生效和候选规则、证据位置与下一步。不同项目分开保存。是否保存由你决定，仅安装 Skill 不会自动建立跨对话记忆。

## 隐私与局限

- Skill 本身只含说明文件，没有独立服务器。你使用的 AI 服务会处理所提供的内容。请先移除敏感信息，核对研究伦理要求，并将研究文件保存在私人目录。
- 正式引用前请核对原文。缺少全文、无法辨认的页面或读不到的 Word 批注都会限制核查范围。新颖性判断只覆盖实际检索的范围。
- 主要依据社会科学和管理学研究习惯设计，不代跑统计模型或排版稿件。请遵守学校和期刊对使用及披露 AI 的规定。

<details>
<summary>方法来源与延伸阅读</summary>

以下文章介绍选题与写作方法。用于自己的论文时，请先核对原文。

- Davis (1971). [That’s Interesting!](https://doi.org/10.1177/004839317100100211)
- Alvesson & Sandberg (2011). [Generating Research Questions Through Problematization](https://doi.org/10.5465/amr.2009.0188)
- Sparrowe & Mayer (2011). [Grounding Hypotheses](https://doi.org/10.5465/amj.2011.4001)
- Zhang & Shaw (2012). [Crafting the Methods and Results](https://doi.org/10.5465/amj.2012.4001)
- Geletkanycz & Tepper (2012). [Discussing the Implications](https://doi.org/10.5465/amj.2012.4002)

</details>

## 反馈与许可

欢迎[提交问题](https://github.com/kylezsk555-code/CatchMeFirst/issues)，写明使用平台、虚构或经过脱敏的提问、预期结果和实际表现。请勿附上未发表稿件、参与者资料或受版权保护的原文。

[MIT 许可证](LICENSE)
