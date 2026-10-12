Design and requirements documents for the Public Tender Irregularity Detector (CTU SE2 Capstone, Group 2). Setup instructions live in the repository [README](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector#readme).

## Pages

- [[Rule Catalogue|Rule-Catalogue]]: every red-flag rule, its severity, source, data needs and status.

## Architecture in one paragraph

A scheduled GitHub Actions workflow scrapes eTenders award data, scores each award against the rule catalogue, stores everything in Supabase (Postgres 17), and deploys public JSON plus the dashboard to Cloudflare Pages. Nothing runs as a hosted server. FastAPI is used only locally and for the live demo. The public JSON never contains director names. Those, and PEP matches, stay in Supabase, and director personal data is deleted 12 months after its last link to a retained award.
