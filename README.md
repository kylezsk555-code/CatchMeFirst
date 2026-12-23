# Catch Me First

[![Installs on skills.sh](https://skills.sh/b/kylezsk555-code/catchmefirst)](https://skills.sh/kylezsk555-code/catchmefirst/catch-me-first)

**English** · [简体中文](README.zh-CN.md) · [Install](#install) · [Example](examples/two-researchers.md)

**Skills can be copied. Research judgment takes years.**

Give your research a long-term memory. Turn the reasoning behind top-journal papers and the lessons from your own research into a personal knowledge base that helps you discover ideas, challenge assumptions, write papers and check evidence.

![A prior study challenges a novelty claim, a survey omits workload, and a causal claim needs narrowing](examples/catch-me-first.gif)

*Fictional scenes based on the [four-day week example](examples/four-day-week.md).*

## Get started

[Claude ZIP](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) · [Gemini ZIP](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-gemini.zip) · [Any AI (Markdown)](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-any-ai.md) · [Installation guide](#install)

**Claude Code / Codex** · Node.js 22.20+

```bash
npx skills add kylezsk555-code/CatchMeFirst
```

<details>
<summary>Read the animation transcript</summary>

- **Before you write** — Paper A already studied a four-day week. Identify the new question before claiming priority.
- **Before you collect data** — The survey measures only job satisfaction. To study changes in workload, measure workload before and after the switch.
- **Before you submit** — Paper A has no comparison group. Report the rise in job satisfaction after the switch without attributing it to the new schedule.

</details>

## Same paper, different answers

Two researchers ask the same skill, “What does this paper change for me?” The new paper finds that reminder messages raise volunteer attendance at first, then the gain shrinks.

| | Already in the knowledge base | What the skill points out |
|---|---|---|
| **Mina** | “Reminders keep volunteers coming back,” based on three weeks of data | Narrow the claim. Add a later measurement to the next study before it starts. |
| **Tomas** | An idea dropped because two explanations could not be told apart | The paper suggests comparing what each explanation predicts over time. The idea may be worth revisiting. |

The skill file is identical. What each person has saved is not. [See the full example](examples/two-researchers.md), with fictional data.

## How it grows with you

| | What it does | What it will not do |
|---|---|---|
| **Connect** | Checks a new paper against your saved work. Does it support, contradict or change something, or reopen an old idea? | Force a link. It reports three at most, or says there are none. |
| **Learn** | Notes how a paper builds its argument, when that approach fits and where it falls short | Claim to know how the authors thought |
| **Evolve** | Shows which earlier judgments need another look when new evidence, results or feedback arrive | Change a judgment without you, or rewrite a hypothesis after seeing the results |

You approve every change to a judgment or writing rule. The earlier wording and the reason stay on record.

**Start with what you have**

> Build a research knowledge base from these papers and my notes.

> What does this new paper change for me?

> Here are my results. Which earlier judgments need another look?

Everything is saved as plain Markdown files in your own folder, so you can read them, edit them and take them to another AI app.

```text
research/
├── index.md        one line for every paper, study and judgment
├── judgments.md    claims, argument moves and rejected ideas, with reasons
├── projects/       design, results and decisions for each study
├── notes/          paper notes
├── feedback.md     comments and what happened to them
└── my-rules.md     writing rules you approved
```

## Use it without a knowledge base

You can also start with one sentence or one draft. **Every draft it writes or revises gets an automatic check** against your intended meaning and the evidence you provide. If nothing substantive is wrong, you get the text without a critique.

> “A four-day week makes employees happier.”

| Phrase | What the papers justify |
|---|---|
| **employees** | The survey covered two firms. Keep the population specific. |
| **makes** | The survey had no comparison group. The randomised trial was inconclusive at six months. |
| **happier** | The studies measured job satisfaction or described experiences. General happiness was not measured. |

**Suggested wording** — Employees in two firms reported higher job satisfaction after the change. A separate randomised trial detected no significant difference in job satisfaction between groups at six months.

| Bring | Ask |
|---|---|
| A sentence you’re unsure about | What am I actually claiming here? Explain it in plain words and tell me if it matches what I mean. |
| A sentence and its sources | [Which words go beyond the evidence?](examples/four-day-week.md) Give me the strongest wording I can defend. |
| Notes or an outline | Draft this section from my notes. |
| A survey or interview guide | I start collecting data next week. What would I regret not asking? |
| Two rounds of comments and a new draft | [Which comments conflict?](examples/feedback.md) Show what I fixed and give me one page for my next meeting. |
| A changed research design | [Where does the old design still appear?](examples/revision.md) |

Ask in your own language.

## Install

Pick one file for the app you use.

| Your app | Use this | Checked so far |
|---|---|---|
| **Claude** web or desktop | [catch-me-first.zip](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first.zip) | Package format |
| **Claude Code** or **Codex** | The command below | Format and installation |
| **Gemini** web | [catch-me-first-gemini.zip](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-gemini.zip) | Package format. Not yet tried in Gemini |
| **Any other AI chat** that accepts a file | [catch-me-first-any-ai.md](https://github.com/kylezsk555-code/CatchMeFirst/releases/latest/download/catch-me-first-any-ai.md) | One trial of the attached file |

All three files carry the same guidance. Use the named files, not GitHub’s “Source code” archive. [Test results and their limits](tests/scenarios.md)

**Claude web or desktop** — Turn on code execution and file creation in Settings if needed. Go to **Plugins → Add → Upload plugin** and choose the ZIP. In older layouts, use **Customize → Skills → Upload**. A workspace may restrict uploads. [Claude instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

**Claude Code or Codex** — With Node.js 22.20 or later, run this in your project folder. Add `-g` to install for all projects.

```bash
npx skills add kylezsk555-code/CatchMeFirst --skill catch-me-first
```

You can also copy the [catch-me-first folder](skills/catch-me-first) to `~/.claude/skills/` for [Claude Code](https://code.claude.com/docs/en/skills) or `~/.agents/skills/` for [Codex](https://learn.chatgpt.com/docs/build-skills). Other apps that read the `SKILL.md` format, such as Cursor and GitHub Copilot, should accept the same folder, but this has not been tested.

**Gemini** — On gemini.google.com, open **Customize → Skills → Create → Upload** and choose the Gemini ZIP. [Gemini instructions](https://support.google.com/gemini/answer/17094296)

**Any other AI** — Attach the `.md` file and write “Follow the attached Catch Me First guide,” then your question. It does not load by itself, so attach it in each new chat or keep it in a project. ChatGPT users whose workspace allows [skill uploads](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) can try `catch-me-first.zip` instead. This has not been tested.

## Keep your progress

**With folder access**, for example in Claude Code or Codex, say “Save my research progress.” The skill writes to `research/` in your project and reads it back next time.

**Without folder access**, say “Export my research progress.” You get one file, `catch-me-first-project.md`. Keep it, attach the latest copy next time and say “Continue my research.”

Installing the skill does not create a memory. Nothing is saved until you ask. Store summaries of your results, never raw participant data, and keep `research/` out of public repositories.

## What it needs, and what it can’t do

- **Give it the source to check evidence.** With the full text it can check wording, numbers and quotations. With an abstract or a link, it judges only what it could read and marks the rest as unverified. Drafting, revising and handling feedback do not always need papers.
- **It can be wrong.** Saved notes can carry mistakes forward. Entries are labelled as found in the source, argued by its authors or inferred, but reopen the original before you cite it.
- **It knows only what you save and what it searches.** It does not know your whole field. “Not found in this search” does not mean “nobody has done it”.
- **It supports your judgment.** It does not replace it, and we have not tested whether using it improves it.
- **Best fit:** empirical social science and management research, including surveys, experiments and interviews. Reading, revising and feedback can help in other fields, but judge the methods advice for yourself. It does not run statistics, check mathematical proofs or typeset manuscripts.
- **Privacy:** the skill is instructions only and runs no server. Your AI provider processes what you share. Remove sensitive information, and follow your ethics approval and your journal’s AI disclosure rules.

<details>
<summary>Method sources and further reading</summary>

These published method papers inform the guidance on ideas and writing. Their authors are not involved in this project. Read the originals before citing them.

- Davis (1971). [That’s Interesting!](https://doi.org/10.1177/004839317100100211)
- Alvesson & Sandberg (2011). [Generating Research Questions Through Problematization](https://doi.org/10.5465/amr.2009.0188)
- Sparrowe & Mayer (2011). [Grounding Hypotheses](https://doi.org/10.5465/amj.2011.4001)
- Zhang & Shaw (2012). [Crafting the Methods and Results](https://doi.org/10.5465/amj.2012.4001)
- Geletkanycz & Tepper (2012). [Discussing the Implications](https://doi.org/10.5465/amj.2012.4002)

</details>

## Feedback and license

[Open an issue](https://github.com/kylezsk555-code/CatchMeFirst/issues) with your app, a fictional or redacted prompt, the expected result and the actual result. Omit private drafts, participant data and copyrighted text.

[MIT](LICENSE)
