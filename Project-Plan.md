Final submission is **Thursday 29 October 2026**. Work is tracked on the [Tender Detector Delivery](https://github.com/users/Ronan-R-R/projects/8) project board. Every task is an issue with an owner, a milestone and a target date. This page is the summary; the board is the live status.

## Timeline

| Sprint | Dates | Goal | Milestone |
|---|---|---|---|
| Sprint 1 | Mon 12 - Sun 18 Oct | The detection engine runs end to end on real eTenders data. Schema, importer and CI are in place. SRS and Chapters 1 and 3 are drafted. The dashboard builds against sample JSON. | [Sprint 1](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/milestone/1) |
| Sprint 2 | Mon 19 - Sun 25 Oct | CIPC enrichment and the director rules are done. The scheduled pipeline publishes to Cloudflare Pages, and the dashboard shows live data. Tests are executed. Chapters 4 and 5 are drafted. | [Sprint 2](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/milestone/2) |
| Release | Mon 26 - Thu 29 Oct | Code freeze, v1.0.0 tag, final dissertation, presentation, demo rehearsal, submission. | [Release](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/milestone/3) |

Fixed dates:

- **Wed 21 Oct:** CIPC route decided. If there is no working data route by then, we fall back to a manually verified sample of companies (see [#24](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/24)).
- **Tue 27 Oct 18:00:** code freeze. After this, only fixes for bugs that block the demo.
- **Wed 28 Oct:** full demo rehearsal on the frozen build, including the offline fallback.
- **Thu 29 Oct:** submission.

## Work by owner

| Owner | Sprint 1 | Sprint 2 | Release |
|---|---|---|---|
| Eugene (lead) | Chapter 1 ([#20](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/20)), progress reports and risk register ([#23](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/23)) | | Chapter 6 ([#32](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/32)), dissertation consolidation ([#33](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/33)), submission checklist ([#35](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/35)) |
| Michael | SRS ([#18](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/18)), Chapter 3 ([#19](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/19)) | System design pages: architecture, UML, ERD ([#27](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/27)), Chapter 4 ([#28](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/28)) | |
| Sebastian | OCDS importer ([#8](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/8)), test plan and traceability matrix ([#21](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/21)) | CIPC enrichment ([#24](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/24)), pipeline and Pages deploy ([#10](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/10)), test execution and evaluation ([#29](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/29)), Chapter 5 ([#30](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/30)) | |
| Ronan | Rules R7, R8, R10, R11 ([#15](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/15)), Isolation Forest ([#6](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/6)), schema ([#7](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/7)), JSON export contract ([#16](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/16)), CI ([#11](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/11)), Chapter 2 correction ([#17](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/17)) | Rules R4, R5, R6 ([#25](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/25)), local API ([#9](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/9)) | |
| Nhlanhla | Dashboard scaffold ([#22](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/22)) | Dashboard on live data ([#26](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/26)) | Presentation, demo script, rehearsal ([#34](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/34)) |
| All | | | Code freeze and v1.0.0 ([#31](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/31)), individual contribution forms ([#35](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/35)) |

## Critical path

1. **JSON export contract ([#16](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/16)).** The dashboard ([#22](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/22), [#26](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/26)) builds against it, so it lands early in Sprint 1.
2. **OCDS importer ([#8](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/8)) and schema ([#7](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/7)).** The pipeline ([#10](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/10)) and the evaluation on real data ([#29](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/29)) depend on both.
3. **CIPC enrichment ([#24](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/24)).** R1-R6 can only be demonstrated on real companies once this exists. It is the highest-risk item, hence the 21 Oct decision date.
4. **Pipeline and Pages deploy ([#10](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/10)).** The live dashboard depends on it. If it slips, the demo runs from the local API.

## Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| No usable CIPC director data | High | R1-R6 cannot run on real companies | Verified sample fallback by 21 Oct, documented as a limitation |
| eTenders portal endpoint down | Medium | No incremental updates | The OCDS bulk file is the primary source; the portal is only for increments |
| Supabase pauses after 7 days idle | Low | Pipeline fails | The daily cron writes to the database |
| Scheduled workflows disabled after 60 days without repo activity | Certain after the project ends | Data stops refreshing | Not a submission risk; noted for handover |
| Demo depends on the network | Medium | Failed live demo | Offline fallback: local API plus local Postgres |

## How we work

- **Branches and PRs.** Every change goes through a pull request into `main`; `main` is protected. Use one branch per issue, named `feat/...`, `fix/...` or `docs/...`.
- **Linking.** Put `Closes #N` in the PR description so the board updates itself.
- **After merging.** Delete the merged branch.
- **Before pushing,** run `uv run ruff check .`, `uv run mypy` and `uv run pytest`.
- **Commit under your own GitHub account.** The rubric gives marks for team development evidence and individual contribution, and the CTU Git guide asks for commit history from every member.
