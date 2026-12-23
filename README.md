# Catch Me First

[![Installs on skills.sh](https://skills.sh/b/kylezsk555-code/catchmefirst)](https://skills.sh/kylezsk555-code/catchmefirst/catch-me-first)

**English** · [简体中文](README.zh-CN.md) · [Download for Claude](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) · [Install](#install)

**Before anyone else does.**

**Write with AI. Stand behind every sentence.**

Read papers, explore ideas, shape a study and draft your paper with Catch Me First. It can write from your notes or revise your own text, then help you work through reviewer feedback.

**Every draft gets an automatic check.** Catch Me First compares the wording with your intended meaning and the evidence you provide. It flags unsupported claims and missing sources, and skips the critique when there’s no substantive issue.

![A prior study challenges a novelty claim, a survey omits workload, and a causal claim needs narrowing](examples/catch-me-first.gif)

*Fictional scenes based on the [four-day week example](examples/four-day-week.md).*

## Get started

[Download for Claude](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) · [Installation guide](#install) · [中文使用说明](README.zh-CN.md#安装)

**Claude Code or Codex** · With Node.js 22.20 or later, run this in your project folder.

```bash
npx skills add kylezsk555-code/CatchMeFirst
```

<details>
<summary>Read the animation transcript</summary>

- **Before you write** — Paper A already studied a four-day week. Identify the new question before claiming priority.
- **Before you collect data** — The survey measures only job satisfaction. To study changes in workload, measure workload before and after the switch.
- **Before you submit** — Paper A has no comparison group. Report the rise in job satisfaction after the switch without attributing it to the new schedule.

</details>

**Read → Think → Write → Check → Revise**

Start anywhere. Ask in your own language. No project setup, profile or API key required.

## Can I really write this?

> “A four-day week makes employees happier.”

| Phrase | What the papers justify |
|---|---|
| **employees** | The survey covered two firms. Keep the population specific. |
| **makes** | The survey had no comparison group. The randomised trial was inconclusive at six months. |
| **happier** | The studies measured job satisfaction or described experiences. General happiness was not measured. |

**Suggested wording** — Employees in two firms reported higher job satisfaction after the change. A separate randomised trial detected no significant difference in job satisfaction between groups at six months.

## Try it with your own work

| Bring | Ask |
|---|---|
| An English sentence I’m unsure about | Explain in Chinese what this sentence actually says. Does it match what I meant? |
| A sentence and its sources | [Which words go beyond the evidence?](examples/four-day-week.md) Give me the strongest wording I can defend. |
| Two rounds of comments and a new draft | [Which comments conflict?](examples/feedback.md) Explain the vague ones, show what I fixed, and give me one page for my next meeting. |
| A changed research design | [Where does the old design still appear?](examples/revision.md) Check the main study and preserve the pilot history. |

You can also explore gaps in saved notes, compare constructs and measures, or check an interview guide before collecting data. Plans and completed work stay separate for each study. You decide which recurring comments become writing rules.

## Install

**Claude web or desktop**

1. [Download catch-me-first.zip](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) from [Releases](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest). Choose the named attachment, not GitHub’s source archive.
2. Enable code execution and file creation in Settings if needed. In **Plugins → Add → Upload plugin**, choose the ZIP. If you see **Customize → Skills**, use **+ → Create skill → Upload a skill**. Workspace policies can limit uploads. [Claude instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
3. Start a new chat, attach a paper or paste an example, and ask a question.

**Claude Code or Codex**

Copy the entire [catch-me-first folder](skills/catch-me-first) into the appropriate location, keeping `SKILL.md` directly inside it.

| App | Personal location | Optional direct call |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/catch-me-first/` | `/catch-me-first` |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/catch-me-first/` | `$catch-me-first` |

To install for all projects, use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20+:

```bash
npx skills add kylezsk555-code/CatchMeFirst --skill catch-me-first -g
```

**ChatGPT web** — [Skill uploads](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) depend on your workspace and permissions. This package has not been tested there.

## Continue in a new chat

Ask “Save my research progress.” With folder access, the skill saves only what you need under `research/` in your project. Without folder access, ask for one portable `catch-me-first-project.md` file. Download it or copy the supplied Markdown. Attach the latest copy next time and say “Continue my research.” If you need a quote verified, attach the source again.

The file keeps your saving preference, decisions, relevant feedback, approved and proposed rules, evidence locations and next steps. Separate projects use separate files. Saving is optional. Installing the skill alone does not create persistent project memory.

## Privacy and limits

- The skill contains instructions only and runs no server. Your AI provider processes what you share. Remove sensitive information, check research approvals and keep your research files private.
- Check the source before citing. A missing paper, unreadable page or inaccessible Word comment limits what can be verified. Searches cover only the sources consulted.
- Designed around social science and management. It does not fit statistical models or typeset manuscripts. Follow your institution’s and journal’s AI disclosure rules.

<details>
<summary>Method sources and further reading</summary>

These papers inform the guidance on ideas and writing. Read the originals before citing them in your manuscript.

- Davis (1971). [That’s Interesting!](https://doi.org/10.1177/004839317100100211)
- Alvesson & Sandberg (2011). [Generating Research Questions Through Problematization](https://doi.org/10.5465/amr.2009.0188)
- Sparrowe & Mayer (2011). [Grounding Hypotheses](https://doi.org/10.5465/amj.2011.4001)
- Zhang & Shaw (2012). [Crafting the Methods and Results](https://doi.org/10.5465/amj.2012.4001)
- Geletkanycz & Tepper (2012). [Discussing the Implications](https://doi.org/10.5465/amj.2012.4002)

</details>

## Feedback and license

[Open an issue](https://github.com/kylezsk555-code/CatchMeFirst/issues) with your app, a fictional or redacted prompt, expected result and actual result. Omit private drafts, participant data and copyrighted text.

[MIT](LICENSE)
