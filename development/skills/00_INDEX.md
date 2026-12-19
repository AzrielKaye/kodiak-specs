# 00 — Index

**Purpose:** Reading order and maintenance guide for Kodiak engineering knowledge.

**Confidence note:** verified against the workspace snapshot (no repository commits) on 2026-11-23. The code wins (see 16).

## Read by task

| Task | Start here |
|---|---|
| Understand the product | 01, 02, then the placeholder [business logic](../../analysis/business-logic-v1.0.md) |
| Change code | 03, 04, 08, 11 |
| Diagnose a failure | 05, 06, 07, 08 |
| Release or promote work | 10, then [git guidelines](../git-guidelines.md) |
| Assess risk or a redesign | 09, 12, 13, 15, 16 |

## Documents

All documents were last verified on 2026-11-23. The repositories are empty of committed implementation, so most entries are bootstrap guidance or explicit unknowns.

00 Index · INBOX · 01 Architecture · 02 Project Structure · 03 Code Style · 04 Change Rules · 05 Debugging Playbook · 06 Failure Stories · 07 Database · 08 API · 09 Security · 10 Deployment · 11 Testing · 12 Performance · 13 Dependencies · 14 Developer Workflows · 15 Known Limitations · 16 Engineering Principles.

## Contributing

Add uncertain knowledge to `INBOX.md` rather than silently guessing. Verify it against code, tests, configuration, or a commit; then merge it into its numbered home and add a changelog entry here. Retire outdated knowledge instead of deleting it. Every rule needs a reason naming what breaks.

## Changelog

- 2026-11-23 — Created the skills set from the handoff investigation. No implementation, commit history, routes, schema, CI, or test evidence was available.
