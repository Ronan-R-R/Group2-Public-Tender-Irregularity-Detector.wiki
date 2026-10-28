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
| [OpenSanctions](https://www.opensanctions.org/countries/za/) (PEPs, for R6) | Yes, daily CSV downloads | Free for non-commercial use. The South African set has 3,036 political office-holders. | Yes, for directors in the CIPC sample (see PEP screening below) |

## Status (28 Oct 2026)

| Step | State |
|---|---|
| CSV format and loader, with checks that block ID numbers | Done ([#59](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/pull/59), [#60](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/pull/60)) |
| Import into Supabase, with schema migrations | Done ([#61](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/pull/61)) |
| Daily build reads CIPC data from the database | Done ([#62](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/pull/62)) |
| Worklist limited to suppliers inside the 12-month director retention | Done ([#62](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/pull/62)) |
| Invented sample registry removed | [#65](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/pull/65) |
| Hand lookups of the worklist suppliers, then import | In progress |
| PEP screening (R6) | Future work: designed below, not built |

Once the lookups are imported, the next daily run publishes R1-R4 and R9 results for those suppliers with no further step.

## Plan

1. **Hand-verified sample.** Look up the top 20 to 30 suppliers by award count on the CIPC search and record registration date, status, industry, annual returns and directors in two CSV files (format in [#24](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/24)).
2. **Import into Supabase, never the repository.** The repository is public and director names are personal information under POPIA. An import script writes the sample into the existing `companies`, `company_annual_returns`, `directors` and `company_directors` tables. The 12-month director retention rule already applies to them.
3. **The daily build reads it from the database.** R1 to R4 and R9 then run for the sampled suppliers on the live site. Every other supplier shows "Not matched to CIPC yet". The public data shows company facts and pseudonymous director IDs only, never names.
4. **PEP screening runs daily, with safeguards (R6).** Details in the next section.
5. **The loader is replaceable.** The CSV import sits behind the same `Company` and `Director` models the rules already use, so a paid reseller or an approved CIPC API key can replace it without changing any rule.

## PEP screening (R6)

### Automation

The daily GitHub Actions run downloads two OpenSanctions files alongside the eTenders feed. Both are small CSVs at fixed addresses, refreshed daily, with no key or account needed:

- South Africa National and Provincial Legislators: `https://data.opensanctions.org/datasets/latest/za_pmg_legislators/targets.simple.csv`
- South Africa Municipal Leadership: `https://data.opensanctions.org/datasets/latest/za_mm_officials/targets.simple.csv`

Each row has an OpenSanctions ID, name, aliases, birth date and country. Every director in Supabase is compared against these names and aliases after normalising case, titles ("Adv.", "Dr") and word order. Matches go into the existing `pep_matches` table. If a download fails or its columns change, screening is recorded as not run for that day, never as "no match".

The data is licensed CC BY-NC 4.0: non-commercial use with attribution. The site carries an attribution line, and the privacy notice lists OpenSanctions as a source of personal information.

### Two problems and how they are handled

**No directors to screen.** No free public source links South African directors to companies. Searching from the PEP side doesn't work: BizPortal searches directors by ID number, not name, and the PEP lists carry no ID numbers. The OpenSanctions South African sets contain people only, with no company links. Screening therefore covers exactly the suppliers in the CIPC sample. The sample is chosen to favour suppliers with repeat awards from the same buyer, where a politically connected director matters most.

**False positives.** South African names repeat often, and a name match alone is not proof of identity. Three safeguards stop a wrong match from reaching the public site:

1. **Birth date, not ID number.** A South African ID number begins with the holder's birth date (YYMMDD). Where the CIPC lookup shows a director's ID number, the import keeps only the birth date and discards the ID number. A match then needs the same name and the same birth date, and many legislator records carry a birth date. The new `directors.birth_date` column falls under the existing 12-month director retention.
2. **Name-only matches score nothing.** If either side has no birth date, the match goes to a review queue and adds no points.
3. **People confirm, the system proposes.** `pep_matches` gets a `review_status` of pending, confirmed or rejected. R6 fires only on confirmed matches. A reviewer checks each pending match against its OpenSanctions record before it counts. The public site therefore only ever reflects a decision a person made.

The municipal officials list names each person's municipality. When the buyer on an award is that same municipality, the reviewer sees it flagged, and the rule evidence can report "same municipality" without naming anyone.

On the public site R6 still shows only a count ("1 director matches a politically exposed persons list") and the existing caution that a name match is not proof of identity and that being politically exposed is not wrongdoing.

### Changes this needs

- Schema: `directors.birth_date` and `pep_matches.review_status`, through a reviewed PR.
- Privacy notice: OpenSanctions as a source, and birth dates as a director field.
- Review: SQL updates in Supabase are enough at sample size.

## Limits to report

- Coverage on the live site is limited to the sample. The [[Evaluation]] page reports how many awards each rule could check, so the limit is visible rather than hidden.
- A hand lookup is a snapshot. Directors change, and the sample isn't refreshed automatically.
- R5 stays not evaluated whatever the CIPC route, because eTenders doesn't publish bid lists.

## Future work

- Apply for CIPC API access, or fund a reseller for the 500 suppliers with 3 or more awards (about $150 one-off at Didit's listed rate, which may not include directors).
- A small review screen for pending PEP matches, once director coverage grows past what SQL updates can handle.
