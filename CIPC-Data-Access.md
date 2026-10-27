Rules R1 to R6 and R9 need company and director data from the Companies and Intellectual Property Commission (CIPC). None of it can be pulled automatically for free, so on the live site these rules show as not evaluated for every award. This page records what was checked, why each route is or isn't open, and the plan. Tracked in [#24](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/24).

## What the rules need

| Rule | CIPC data it needs |
|---|---|
| R1, R2 | Registration date |
| R3 | Annual return filing dates |
| R4 | Directors, with appointment and resignation dates |
| R5 | Directors of the winner and of every losing bidder, plus a published bid list |
| R6 | Directors, screened against a politically exposed persons (PEP) list |
| R9 | Registered industry |

## Why the feed can't be matched to CIPC on its own

The eTenders OCDS feed carries no company registration number and no Central Supplier Database number. All 9,551 supplier records were checked: each has only an internal eTenders ID and a name. Any CIPC source therefore has to be matched by company name, and name matching is error-prone ("Gomolemo Construction and Projects" and "Mokoena Construction and Projects CC" share most of their words).

Scale: the feed has 7,149 unique suppliers. 500 of them won 3 or more awards, and together those 500 account for 2,017 awards.

## Sources checked (27 Oct 2026)

| Source | Automation | Cost and access | Viable before submission (29 Oct) |
|---|---|---|---|
| CIPC API | Possible in principle | Application and approval required. A vendor comparison reports some endpoints unreleased and no free bulk data ([companydata.com](https://companydata.com/cipc-api/)). CIPC's director web service is mostly internal ([CIPC](https://webservices1.cipc.co.za/Director.asmx)). | No: approval takes longer than the time left |
| Paid resellers: SearchWorks, Datanamix, Didit | Yes, per-company API calls | Paid per lookup. Didit lists $0.30 per company query ([Didit](https://docs.didit.me/api-reference/database-validation/south-africa/company-registry)). [SearchWorks](https://corporateandinvestment.standardbank.com/cib/global/products-and-services/onehub/api-marketplace/cipc-information) and [Datanamix](https://www.datanamix.com/developer-hub/product-documentation) return directors with ID numbers. | Only with a paid account opened now |
| OpenCorporates | No | South African data stops at September 2014, when CIPC restricted reuse of its data ([OpenCorporates](https://opencorporates.com/registers/237)) | No: 12 years out of date |
| Scraping BizPortal or the CIPC site | Yes | Breaches CIPC's terms of use, the same restriction that ended OpenCorporates' updates | No: not a legitimate route |
| Manual lookups on the CIPC / BizPortal search | No, a one-off | Free, limited by the time available | Yes, for a small sample |
| [OpenSanctions](https://www.opensanctions.org/countries/za/) (PEPs, for R6) | Yes, bulk download | Free for non-commercial use. The South African set has 3,036 political office-holders. | Only once director names exist to match against |

## Plan

1. **Hand-verified sample.** Look up the top 20 to 30 suppliers by award count on the CIPC search and record registration date, status, industry, annual returns and directors in two CSV files (format in [#24](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/24)).
2. **Import into Supabase, never the repository.** The repository is public and director names are personal information under POPIA. An import script writes the sample into the existing `companies`, `company_annual_returns`, `directors` and `company_directors` tables. The 12-month director retention rule already applies to them.
3. **The daily build reads it from the database.** R1 to R4 and R9 then run for the sampled suppliers on the live site. Every other supplier shows "Not matched to CIPC yet". The public data shows company facts and pseudonymous director IDs only, never names.
4. **R6 stays off.** Matching real people to a PEP list by name, on a public site, carries the highest risk of a false accusation in the project. With a 30-company sample it isn't worth that risk.
5. **The loader is replaceable.** The CSV import sits behind the same `Company` and `Director` models the rules already use, so a paid reseller or an approved CIPC API key can replace it without changing any rule.

## Limits to report

- Coverage on the live site is limited to the sample. The [[Evaluation]] page reports how many awards each rule could check, so the limit is visible rather than hidden.
- A hand lookup is a snapshot. Directors change, and the sample isn't refreshed automatically.
- R5 stays not evaluated whatever the CIPC route, because eTenders doesn't publish bid lists.

## Future work

- Apply for CIPC API access, or fund a reseller for the 500 suppliers with 3 or more awards (about $150 one-off at Didit's listed rate, which may not include directors).
- Add PEP screening from OpenSanctions once director coverage is broad enough to justify it, with every match held for human review as R6 already requires.
