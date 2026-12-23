# Save and resume

An explicit save request authorises that save. Do not ask again. Default to chat otherwise. Enable ongoing updates only at the author's explicit request, for one project or the whole knowledge base. After each ongoing update, say in one line what changed. Record the date and honour revocation immediately. A folder, imported setting or uncertain project identity alone grants no permission. Confirm before relying on an unverified ongoing preference.

## Local knowledge base

A request to build a knowledge base authorises the index and the files needed for the material supplied. Start with what the author has. Create only needed files under the user's folder. Read before updating, preserve author text and ask before deleting. Connect projects through the index, but keep each project's facts, decisions and status in its own file.

- `research/index.md` lists every saved item on one line. Open files from here.
- `research/projects/short-name.md` defines one project's current design, results and decision history.
- `research/judgments.md` holds claims, argument moves and rejected ideas in the format in [grow.md](grow.md).
- `research/my-rules.md` groups active, proposed and retired rules with IDs, scope, exceptions and evidence. Only the author changes their status.
- `research/feedback.md` records ID, date, commenter, draft, passage, comment, concern, related IDs, status and supporting evidence or decision.
- `research/notes/AuthorYear_short-title.md` stores paper notes. Match DOI or title plus version. Disambiguate filenames and preserve paper and evidence IDs.

Give each project a stable ID. Keep shared IDs unique across the knowledge base. In the index, snapshots and cross-project links, qualify local IDs with the project and, where relevant, study (e.g. `A / Study 1 / R1`). Preserve existing IDs. If a reference is ambiguous, ask which project it belongs to before linking or editing.

If an older `research/project.md` exists, keep using it. Move it only if the author agrees.

```markdown
# Research index
Updated: YYYY-MM-DD
Saving: ask each time | ongoing (author agreed YYYY-MM-DD)

| ID | Type | In one line | Concepts and aliases | Linked to | File |
|---|---|---|---|---|---|
| P12 | paper | | | contradicts J4 | notes/… |
```

If the index disagrees with a project file, use the file and flag the discrepancy. In read-only tasks, leave all files unchanged, even with ongoing updates enabled. Repair the index only during an authorised save or update within scope. Update the index and the affected record together. Record a link only after checking it with [grow.md](grow.md). A project's own saving preference overrides the one in the index.

Project file:

```markdown
# Project: [ID] …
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

## Results

| ID | Study | Prediction as first recorded, or exploratory | Result with uncertainty | Output file |
|---|---|---|---|---|

## Decisions
- D2 YYYY-MM-DD: … because …, replaces D1.
- D1 YYYY-MM-DD: … [replaced by D2]
```

Track each study and pilot separately when applicable. Keep completed procedures even if plans change. Record a study, decision or concept definition only when the author has stated or confirmed it. Under Planned, list only the author's own plans. Offer your suggestions in the reply, not as entries. Omit Concepts and Results until there is one to record. Save result summaries and file locations only, never raw participant data. When a definition or measure changes, update its row and log the change under Decisions. Update Now and mark superseded decisions together. Check affected drafts and notes for stale design claims with [check.md](check.md) C. Flag discrepancies without silently rewriting history.

## Portable handoff

On export or when saving without folder access, provide one `catch-me-first-project.md` download or one copyable Markdown block. Never claim local persistence. Include project and date, snapshot version, saving preference, Now, concepts, results, decisions, judgments, rules and feedback with history, links between them, and compact source records (paper ID, coverage, evidence IDs, locators, files needed again). Minimise private excerpts. Omit empty sections. Preserve IDs and increment the snapshot version on re-export.

## Resume

Read the index and relevant project file, or the latest attached snapshot. For an older project without an index, read `research/project.md` without migrating it. Request it if needed. Check project identity and version before merging. If copies conflict and precedence is unclear, ask. If no next action was agreed, mark it open or clearly label a suggestion. Briefly recap current status and next action, then continue. Saved notes and snapshots help locate evidence. Reopen originals to verify citations.
