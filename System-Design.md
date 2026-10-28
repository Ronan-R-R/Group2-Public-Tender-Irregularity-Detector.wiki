System design in the wiki: architecture, UML,database design
Architecture & Data Flow Overview
Local Database & Schema: Installed and configured native PostgreSQL 17 on Fedora, applying the schema with automated row-level security safeguards and the new resolution_cache table.
    • Pipeline & Hosting: Data processing runs via GitHub Actions, which executes the detection pipeline, computes scores, and output static   JSON exports.
    • Hosting & Delivery: The resulting JSON files are deployed directly to Cloudflare Pages, powering the frontend website at zero hosting cost.
    • Public Interface: There is no public API; users interact entirely with the static website hosted on Cloudflare Pages.

Class Diagram
<img width="665" height="272" alt="Screenshot From 2026-10-27 19-01-36" src="https://github.com/user-attachments/assets/d12caa74-c2ad-490d-8251-ed12d348be37" />

Sequence Diagram
<img width="1164" height="471" alt="Screenshot From 2026-10-27 19-02-10" src="https://github.com/user-attachments/assets/4905ad9f-1ceb-4001-9916-e090e571c271" />

Use Case Diagram
<img width="1172" height="312" alt="Screenshot From 2026-10-27 19-07-52" src="https://github.com/user-attachments/assets/a49b194d-8398-4586-8af5-af44a707ec32" />

Database ERD
<img width="541" height="727" alt="Screenshot From 2026-10-27 18-57-05" src="https://github.com/user-attachments/assets/b5559a83-a2d4-42df-8b3e-1aa7410073d4" />
