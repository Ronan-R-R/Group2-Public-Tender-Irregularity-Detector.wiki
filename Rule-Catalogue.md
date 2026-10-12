Every red-flag rule the detection engine applies: what fires it, how much it scores, where it comes from, and what data it needs. The code in `src/detection/rules/` is the source of truth. If this page and the code disagree, the code wins and this page needs fixing.

## Scoring

| Severity | Points |
|---|---|
| Critical | 25 |
| High | 15 |
| Medium | 8 |
| Low | 3 |

Points from fired rules are summed and capped at 100. The uncapped total is kept for transparency. A score of 50 or more is a **flag** and 75 or more is an **alert**.

Each rule returns one of three outcomes:

- **Fired:** the condition holds. Adds its points.
- **Clear:** the rule was checked and the condition does not hold.
- **Not evaluated:** the data needed was not available. Scores 0, and the reason is recorded.

Every score also reports **coverage**, the share of rules that could be evaluated. A score of 0 with low coverage means "not enough data", not "clean".

The Isolation Forest pricing signal is reported next to the score and is never added to it. R10 and R11 already score price outliers, so adding both would count one price twice.

Scores are risk indicators for human review. They are not findings of wrongdoing. Published output uses neutral wording ("risk score", "red flags", "needs review") and never names directors.

## Rules

| ID | Rule | Severity | Status |
|---|---|---|---|
| R1 | Company registered 30-89 days before tender close | High | Implemented |
| R2 | Company registered under 30 days before tender close | Critical | Implemented |
| R3 | Company dormant for over 24 months before winning | Medium | Implemented |
| R4 | Director on 3+ companies winning from the same buyer in 12 months | High | Planned |
| R5 | Director overlap between winner and losing bidders | Critical | Planned |
| R6 | Director matches a PEP list (human review) | Critical | Planned |
| R7 | Repeat winner: 5+ awards from the same buyer in 24 months | Medium | Planned |
| R8 | Non-competitive award: one recorded bidder, or a single-source, deviation or limited procedure | Medium | Planned |
| R9 | Company industry does not match tender category | Medium | Implemented |
| R10 | Award value more than 2 standard deviations above comparable awards | High | Planned |
| R11 | Award value more than 2 standard deviations below comparable awards | Medium | Planned |
| R12 | Award value is a multiple of R100 000 | Low | Implemented |

### R1 and R2: newly registered company

- **Condition:** days between CIPC registration and the tender close date. 30 to 89 days fires R1. Under 30 days fires R2.
- **Overlap:** the two bands do not overlap, so one registration date fires at most one of them.
- **Registered after close:** a registration date after the close date fires R2 and sets `registered_after_close`. Either the bidder did not exist when bids closed, or the CIPC record was matched to the wrong company.
- **Sources:** Transparency International (2014) and World Bank Group (2013), both under bidder qualification.
- **Needs:** tender close date (eTenders, always present) and CIPC registration date.

### R3: dormant company

- **Condition:** fires when the last CIPC annual return filed on or before the close date is more than 24 months old.
- **Filings after close are ignored.** A company that files only after winning is the exact pattern this rule targets.
- **No filings on record:** fires if the company is older than 24 months, clears if younger, and is not evaluated if the registration date is unknown.
- **Sources:** World Bank Group (2013) and Transparency International (2014), shell and dormant entities.
- **Needs:** CIPC annual return history.

### R8: non-competitive award (definition revised 12 Oct 2026)

- **Why it changed:** the eTenders OCDS feed lists tenderers on only 1,361 of 9,209 awarded processes. In 1,090 of those, the tenderer names do not match the winning supplier, so a bidder count on its own cannot be trusted.
- **Condition:** fires if exactly one tenderer is recorded, or if the procurement method is single-source, deviation or limited. The evidence records which.
- **Source:** Fazekas, Toth and King (2016). Single-bidder outcomes and non-open procedures are core inputs to their Corruption Risk Index.

### R9: sector mismatch

- **Condition:** the tender category and the company's CIPC industry are mapped onto shared sector groups (`src/detection/sectors.py`). The rule fires when the two share no group.
- **Mapping coverage:** every one of the 93 category labels in the eTenders feed, 2017-2026, is either mapped or marked generic. A test enforces this.
- **Not evaluated:** generic labels ("Services: General", "goods") and unmapped labels on either side.
- **Supplies tenders:** a "Supplies: ..." tender also accepts wholesale and retail companies, because a trader legitimately supplies goods it does not make.
- **Sources:** World Bank Group (2013) and Transparency International (2014), bidders without relevant capacity.
- **Open question:** the exact format of CIPC industry data. The table assumes SIC/ISIC-style descriptions.

### R12: round award value

- **Condition:** fires when the award value is an exact multiple of R100 000. The evidence also reports R1 000 000 multiples.
- **Base rate:** on the eTenders feed, 9.9% of awards with a non-zero value are R100 000 multiples, and 6.4% are R1 000 000 multiples. Officials often capture rounded figures, which is why this rule is low severity.
- **Source:** none of the three core frameworks define this indicator. It comes from forensic analytics: Nigrini, M.J. (2012) *Benford's Law: Applications for Forensic Accounting, Auditing, and Fraud Detection*. Hoboken, NJ: Wiley.

## Data reality (eTenders OCDS feed, profiled 12 Oct 2026)

| Measure | Count | Share |
|---|---|---|
| Contracting processes | 35,309 | 100% |
| Processes with an award | 9,209 | 26% |
| Award records | 9,551 | |
| Award records with a non-zero value | 6,760 | |
| Processes listing tenderers | 2,170 | 6% |
| Processes with a close date | 35,309 | 100% |
| Processes with a buyer | 35,308 | 100% |

- **Awards carry no award date.** Rules use the tender close date instead.
- **Supplier IDs are eTenders-internal, not CIPC registration numbers.** Linking a supplier to CIPC needs name matching, which is tracked in issue [#8](https://github.com/Ronan-R-R/Group2-Public-Tender-Irregularity-Detector/issues/8).
- **The value field mixes placeholders and errors.** It includes R0, R1 and R370 billion. Pricing rules (R10/R11) need sanity filters and log-scale statistics.

## References

- Fazekas, M., Toth, I.J. and King, L.P. (2016) 'An objective corruption risk index using public procurement data', *European Journal on Criminal Policy and Research*, 22(3), pp. 369-397.
- Nigrini, M.J. (2012) *Benford's Law: Applications for Forensic Accounting, Auditing, and Fraud Detection*. Hoboken, NJ: Wiley.
- Transparency International (2014) *Curbing corruption in public procurement: A practical guide*. Berlin: Transparency International.
- World Bank Group (2013) *Fraud and corruption awareness handbook*. Washington, DC: World Bank Group.
