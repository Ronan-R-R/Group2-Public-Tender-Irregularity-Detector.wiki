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
| R4 | Director on 3+ companies winning from the same buyer in 12 months | High | Implemented; needs CIPC data |
| R5 | Director overlap between winner and losing bidders | Critical | Implemented; needs CIPC data and bid lists |
| R6 | Director matches a PEP list (human review) | Critical | Implemented; needs CIPC data and PEP screening |
| R7 | Repeat winner: 5+ awards from the same buyer in 24 months | Medium | Implemented |
| R8 | Non-competitive award: one recorded bidder, or a single-source, deviation or limited procedure | Medium | Implemented |
| R9 | Company industry does not match tender category | Medium | Implemented |
| R10 | Award value more than 2 robust standard deviations above comparable awards | High | Implemented |
| R11 | Award value more than 2 robust standard deviations below comparable awards | Medium | Implemented |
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

### R4: director concentration

- **Condition:** a director of the winner, in office at close, sits on at least 3 companies (this supplier included) that won awards from the same buyer in the 12 months up to this award's close date.
- **Timing:** the director must have been in office at each other company when that company's award closed. Directorships with unknown dates count as in office.
- **Publishing:** public evidence gives the director's pseudonymous ID and the linked company IDs. The name stays in private evidence.
- **Sources:** World Bank Group (2013) and Transparency International (2014), bidders linked through common directors or owners.

### R5: director overlap with losing bidders

- **Condition:** the winner and a losing bidder on the same tender share a director who was in office at the close date.
- **Data needed:** a genuine bid list. The eTenders feed doesn't supply one (see R8), so R5 stays not evaluated until another source provides bidders. Losing bidders without a CIPC match are skipped; if none can be checked, the rule is not evaluated.
- **Sources:** World Bank Group (2013) and Transparency International (2014), common control across competing bidders as a bid-rigging indicator.

### R6: politically exposed person

- **Condition:** a director in office at close matches a PEP list with a match score of at least 0.9.
- **Review:** the rule always sets `needs_review`. A name match is not proof of identity, and being politically exposed is not wrongdoing.
- **Publishing:** public evidence is only the number of matched directors. Who matched, the list entry and the score are private.
- **Screening vs no match:** "PEP screening not run" is reported as not evaluated, never as "no match". Name matching against the list happens at ingestion and isn't built yet. The source is OpenSanctions (CC BY-NC 4.0); matching uses name plus birth date and fires only on matches a person has confirmed. See [[CIPC Data Access|CIPC-Data-Access]].
- **Sources:** Fazekas and Kocsis (2020), politically connected suppliers. Transparency International (2014), conflicts of interest.

### Not matched to CIPC

All three director rules report "not evaluated" for a supplier that has no CIPC match, because there is no director list to check. A supplier that is matched but has no directors on record is checked, and clears.

### R7: repeat winner

- **Condition:** the supplier won 5 or more distinct contracting processes from the same buyer, counting this award, in the 24 months up to this award's close date.
- **Counting:** panel tenders with several award lines to the same supplier count once. Awards that closed after this one do not count.
- **Sources:** Fazekas, Toth and King (2016), buyer-supplier concentration. Transparency International (2014), repeated awards to one supplier.
- **Data trap:** eTenders gives 3,575 awards (37%) supplier id `0`, across unrelated companies. Counting them as one supplier produced 2,591 false fires. The loader keys those suppliers by normalised name instead, which brings R7 to 132 fires on the full feed.

### R8: non-competitive award (definition revised 12 Oct 2026)

- **Why it changed:** the eTenders OCDS feed lists tenderers on only 1,361 of 9,209 awarded processes. In 1,090 of those, the tenderer names do not match the winning supplier, so a bidder count on its own cannot be trusted.
- **Condition:** fires if exactly one tenderer is recorded, or if the procurement method is single-source, deviation or limited. The evidence records which.
- **Source:** Fazekas, Toth and King (2016). Single-bidder outcomes and non-open procedures are core inputs to their Corruption Risk Index.

- **Methods that fire:** limited, single-source, sole-source, deviation, restricted and emergency procedures. Transversal, SITA and other-organ-of-state contracts are call-offs from contracts competed elsewhere, so they do not fire.
- **Result on the full feed:** 297 fires, all from the procurement method. The loader treats eTenders tenderer lists as unpublished, so the single-bidder ground cannot fire on this data.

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

### R10 and R11: price far from comparable awards

- **Comparables:** awards in the same tender category that closed in the 24 months up to this award's close date. The same contracting process is excluded, and so are values under R1 000.
- **Measure:** a robust z-score on log10 values, `(x - median) / (1.4826 x MAD)`. R10 fires above +2 and R11 below -2.
- **Why not the plain mean and SD in the original specification:** values in the feed run from R0 placeholders to a R370 billion capture error. A handful of those values would set the mean and SD on their own. For normally distributed log prices, the robust z-score equals the ordinary one, so the threshold of 2 keeps its meaning.
- **Not evaluated:** no value, a placeholder value, no close date, a generic category ("Services: General" and similar), fewer than 10 comparables, or comparables with no spread.
- **Evidence:** comparable count, median, percent above or below the median, the z-score, and the 20 most recent comparables for the chart.
- **Result on the full feed:** R10 fired 306 times and R11 116 times. 5,511 awards could not be evaluated, mostly because they have no value or a generic category.
- **Sources:** Transparency International (2014) and World Bank Group (2013): inflated prices, and abnormally low bids recovered through variations.

## Unusual price signal (Isolation Forest)

This is not a rule and adds no points. It is shown next to the risk score (Architecture Decision AD-07).

- **Model:** scikit-learn `IsolationForest` (Liu, Ting and Zhou, 2008), 200 trees and a fixed random seed. It is retrained on every build, so no fitted model is stored or loaded.
- **Training data:** every award with a value of at least R1 000 and a category. That is 6,313 awards on the full feed.
- **One model, not one per category.** Most categories have too few priced awards to train on. Category context is carried in the features instead:
  1. log10 value minus the category's median log10 value;
  2. log10 value minus the buyer's median log10 value;
  3. log10 value.
- **Output:** a percentile, "more unusual than X% of priced awards". Raw Isolation Forest scores mean nothing outside the model that produced them.
- **Capture errors:** a value at least 100 times away from its category's typical price gets a note asking the reader to check for a capture error first.

**Result on the full feed (15 Oct 2026)**
- The most unusual awards sit at the extremes: values of R1 000 to R6 000 for professional and building services, and values of R50 billion and more. Many of these are probably capture errors (amounts entered in thousands or in cents) rather than mispriced contracts. That makes the signal useful for data quality as well as for pricing.
- 18 of the top 1% (63 awards) are over R10 billion.
- 35 of the top 1% (56%) also fired R10 or R11. The model agrees with the price rules where they overlap, but ranks awards differently, because it also takes the buyer's usual spend into account.

## Data reality (eTenders OCDS feed, profiled 12 Oct 2026)

Company and director data for R1-R6 and R9 is covered separately in [[CIPC Data Access|CIPC-Data-Access]].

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
- **Close dates of `0001-01-01`** (a .NET default) appear in the feed. The loader maps them, and any date before 2000, to "not published".
- **The value field mixes placeholders and errors.** It includes R0, R1 and R370 billion. Pricing rules (R10/R11) need sanity filters and log-scale statistics.

## References

- Fazekas, M., Toth, I.J. and King, L.P. (2016) 'An objective corruption risk index using public procurement data', *European Journal on Criminal Policy and Research*, 22(3), pp. 369-397.
- Nigrini, M.J. (2012) *Benford's Law: Applications for Forensic Accounting, Auditing, and Fraud Detection*. Hoboken, NJ: Wiley.
- Transparency International (2014) *Curbing corruption in public procurement: A practical guide*. Berlin: Transparency International.
- World Bank Group (2013) *Fraud and corruption awareness handbook*. Washington, DC: World Bank Group.
