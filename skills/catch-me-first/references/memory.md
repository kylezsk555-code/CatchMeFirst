# Save and resume

An explicit save request authorises that save. Do not ask again. Default to chat otherwise. Enable ongoing updates only at the author's explicit request for this project. Record the date and honour revocation immediately. A folder, imported setting or uncertain project identity alone grants no permission. Confirm before relying on an unverified ongoing preference.

## Local project

Create only needed files under the user's project folder. Read before updating, preserve author text and ask before deleting. Keep projects separate.

- `research/project.md` defines the current design and decision history.
- `research/my-rules.md` groups active, proposed and retired rules with IDs, scope, exceptions and evidence. Only the author changes their status.
- `research/feedback.md` records ID, date, commenter, draft, passage, comment, concern, related IDs, status and supporting evidence or decision.
- `research/notes/AuthorYear_short-title.md` stores paper notes. Match DOI or title plus version. Disambiguate filenames and preserve paper and evidence IDs.

```markdown
# Project: …
Updated: YYYY-MM-DD
Saving: ask each time | ongoing (author agreed YYYY-MM-DD)
## Now
Question and framework (exploring or confirmed with date):
Target outlet if known:

| Study | Design | Stage | Actually done | Planned | Open decisions |
|---|---|---|---|---|---|

Next action:
## Concepts

| Concept and aliases | Definition and source | Not the same as | Measure or evidence | Study |
|---|---|---|---|---|

## Decisions
- D2 YYYY-MM-DD: … because …, replaces D1.
- D1 YYYY-MM-DD: … [replaced by D2]
```

Track each study and pilot separately when applicable. Keep completed procedures even if plans change. Record decisions and concept definitions only after author confirmation. Omit Concepts until there is one to record. When a definition or measure changes, update its row and log the change under Decisions. Update Now and mark superseded decisions together. Check affected drafts and notes for stale design claims with [check.md](check.md) C. Flag discrepancies without silently rewriting history.

## Portable handoff

On export or when saving without folder access, provide one `catch-me-first-project.md` download or one copyable Markdown block. Never claim local persistence. Include project and date, snapshot version, saving preference, Now, concepts, decisions, rules and feedback with history, and compact source records (paper ID, coverage, evidence IDs, locators, files needed again). Minimise private excerpts. Omit empty sections. Preserve IDs and increment the snapshot version on re-export.

## Resume

Read project.md or the latest attached snapshot. Request it if needed. Check project identity and version before merging. If copies conflict and precedence is unclear, ask. If no next action was agreed, mark it open or clearly label a suggestion. Briefly recap current status and next action, then continue. Saved notes and snapshots help locate evidence. Reopen originals to verify citations.
