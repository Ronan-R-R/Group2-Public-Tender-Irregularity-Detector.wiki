Decisions that shape the system, with the reason for each. New decisions are added at the end. A decision is never edited away: if it changes, add a new entry that supersedes the old one.

### AD-01: No hosted server

- **Date:** 12 Oct 2026
- **Decision:**
  - A scheduled GitHub Actions workflow scrapes, scores, writes to Supabase and deploys static JSON plus the dashboard to Cloudflare Pages.
  - FastAPI runs only locally and for the live demo.
- **Why:** The system has to keep running at zero cost after submission. Fly.io no longer has a free tier for new accounts, and Render's free tier sleeps.
- **Consequences:**
  - The dashboard reads JSON files, not an API.
  - Scheduled workflows stop after 60 days without repo activity.

### AD-02: Supabase free tier for state, Postgres 17

- **Date:** 12 Oct 2026
- **Decision:**
  - Supabase holds the award history, CIPC data and scores.
  - Local development uses Postgres 17.6 in Docker, matching Supabase.
- **Why:** The rules need 24 months of history (R7) and comparable awards (R10, R11). Supabase is free and is Postgres.
- **Consequences:** Free projects pause after 7 days without activity. The daily pipeline write keeps the project awake.

### AD-03: eTenders OCDS feed as the primary source

- **Date:** 12 Oct 2026
- **Decision:**
  - History comes from the National Treasury OCDS feed, mirrored by the Open Contracting data registry (PDDL licence, OCID prefix `ocds-9t57fa`).
  - The portal's JSON endpoint is used only for increments.
- **Why:**
  - The feed has 35,309 processes and 9,209 awards.
  - The portal's Awarded endpoint returned HTTP 500 on 12 Oct.
  - The portal serves JSON, so no HTML scraping is needed.
- **Consequences:**
  - Awards carry no award date, so rules use the tender close date.
  - Supplier IDs are eTenders-internal.

### AD-04: No director names in public output

- **Date:** 12 Oct 2026
- **Decision:**
  - Public JSON carries company name, CIPC registration number, director counts and pseudonymous director IDs.
  - Director names and PEP matches stay in Supabase and the local API.
  - Rule evidence is split into `evidence` (publishable) and `private_evidence`.
- **Why:**
  - Director data is personal information under POPIA.
  - Publishing a named person under a risk label creates defamation exposure.
  - Anything once published to a public site cannot be fully withdrawn.

### AD-05: Director personal data retained 12 months

- **Date:** 12 Oct 2026
- **Decision:** Director personal data is deleted 12 months after its last link to a retained award. Tender, award and company records are kept.
- **Why:**
  - POPIA requires a retention limit.
  - R7 needs 24 months of award history, so retention cannot apply to everything.

### AD-06: Rule engine design

- **Date:** 12 Oct 2026
- **Decision:**
  - Every rule is `evaluate(tender, company, directors, ctx) -> RuleResult`.
  - A `Tender` is one scored award.
  - Each rule has three outcomes: fired, clear, not evaluated.
  - R1 and R2 cover non-overlapping age bands.
  - R8 counts both a single recorded bidder and a non-open procedure.
  - Scores report coverage.
- **Why:**
  - Missing data must not read as a clean tender.
  - One registration date must not score twice.
  - eTenders bidder lists are too sparse to support "single bidder" on their own.

### AD-07: Isolation Forest is a separate signal

- **Date:** 12 Oct 2026
- **Decision:**
  - The anomaly score is reported next to the composite risk score and is never added to it.
  - The model is trained in the batch job.
  - The API never loads scikit-learn.
- **Why:** R10 and R11 already score price outliers, so adding both would count one price twice. Keeping scikit-learn out of the API also keeps its memory footprint small.

### AD-08: Neutral wording and no whistleblower intake

- **Date:** 12 Oct 2026
- **Decision:**
  - The dashboard says "risk score", "red flags" and "needs review", never "corruption" or "forensic".
  - The whistleblower panel links out to Corruption Watch and amaBhungane instead of collecting tips.
  - Demo data uses fictional entities.
- **Why:**
  - Red flags are indicators for investigation, not findings (Transparency International 2014; Fazekas, Toth and King 2016).
  - A static site cannot back up promises of anonymity, so we should not make them.

### AD-09: Public production site, previews per pull request

- **Date:** 12 Oct 2026
- **Supersedes:** the team-only review site gated by Cloudflare Access, which was planned but never deployed.
- **Decision:**
  - Production at `g2-tender-monitor.pages.dev` is public. It is the portfolio piece and the dissertation output lecturers open.
  - Every pull request from a branch in this repository gets a preview deployment. The deploy workflow posts the preview URL on the PR.
  - Work in progress is tested locally with `npm run dev`.
- **Why:**
  - Cloudflare Access needs a payment method on file, even on the Free plan.
  - A public site needs no shared accounts or access lists to manage.
- **Consequences:**
  - Real supplier names appear next to risk scores for anyone with the link.
  - Mitigations: the neutral wording from AD-08, the "scores are not findings" terms, a corrections address, no director names (AD-04), and `noindex` so search engines do not list companies next to scores.
  - The Pages project is Direct Upload, because the build runs the Python scoring step. Previews therefore come from GitHub Actions rather than Cloudflare's Git integration.
