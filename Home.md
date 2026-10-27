Design, requirements and planning documents for the Public Tender Irregularity Detector (CTU SE2 Capstone, Group 2). Setup instructions live in the repository [README](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector#readme). Live task status is on the [project board](https://github.com/users/Ronan-R-R/projects/8).

Final submission: **Thursday 29 October 2026**. Code freeze: Tuesday 27 October, 18:00.

## Pages

- [[Project Plan|Project-Plan]]: sprints, owners, critical path, risks and how we work.
- [[Documents]]: every document, its owner and status.
- [[Architecture Decisions|Architecture-Decisions]]: what was decided and why.
- [[Rule Catalogue|Rule-Catalogue]]: every red-flag rule, its severity, source, data needs and status.
- [[Evaluation]]: how the rules behave on the full eTenders feed: firing and coverage per rule, scores, and the Isolation Forest check. Source figures for Chapter 5.
- [[CIPC Data Access|CIPC-Data-Access]]: why R1-R6 and R9 have no company or director data yet, every source checked, and the plan.

## Architecture in one paragraph

A scheduled GitHub Actions workflow loads eTenders award data and scores each award against the rule catalogue. It stores everything in Supabase (Postgres 17), then deploys public JSON plus the dashboard to Cloudflare Pages. Nothing runs as a hosted server; FastAPI is used only locally and for the live demo. The public JSON never contains director names. Those, and PEP matches, stay in Supabase, and director personal data is deleted 12 months after its last link to a retained award.
