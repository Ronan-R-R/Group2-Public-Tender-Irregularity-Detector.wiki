
Generated 2026-10-27 14:50 UTC by `scripts/evaluate_detection.py` from the eTenders OCDS feed (file sha256 `a2849a632148...`).

## Dataset

| Measure | Value |
|---|---|
| Releases read | 35,309 |
| Awards loaded | 9,550 |
| Awards skipped | 1 |
| Awards scored | 9,550 |
| Scoring time, all awards | 5.0 s |

| Skip reason | Awards |
|---|---|
| no identifiable supplier | 1 |

## Rules

Fire rate is the share of awards the rule could evaluate on which it fired.

| Rule | Severity | Evaluated | Fired | Fire rate | Not evaluated | Main reason |
|---|---|---|---|---|---|---|
| R1 Company registered 30-89 days before tender close | high | 0 | 0 | n/a | 9,550 | CIPC registration date unknown |
| R2 Company registered under 30 days before tender close | critical | 0 | 0 | n/a | 9,550 | CIPC registration date unknown |
| R3 Company dormant for over 24 months before winning | medium | 0 | 0 | n/a | 9,550 | CIPC filing history unknown |
| R4 Director on 3+ companies winning from the same buyer in 12 months | high | 0 | 0 | n/a | 9,550 | supplier not matched to CIPC |
| R5 Director overlap between winner and losing bidders | critical | 0 | 0 | n/a | 9,550 | bidder list not published |
| R6 Director matches a politically exposed persons list | critical | 0 | 0 | n/a | 9,550 | supplier not matched to CIPC |
| R7 Repeat winner: 5+ awards from the same buyer in 24 months | medium | 9,547 | 132 | 1.4% | 3 | tender close date not published |
| R8 Non-competitive award: single bidder or non-open procedure | medium | 9,534 | 297 | 3.1% | 16 | neither procurement method nor bidder list published |
| R9 Company industry does not match tender category | medium | 0 | 0 | n/a | 9,550 | CIPC industry unknown |
| R10 Award value far above comparable awards | high | 4,039 | 306 | 7.6% | 5,511 | award value not published |
| R11 Award value far below comparable awards | medium | 4,039 | 116 | 2.9% | 5,511 | award value not published |
| R12 Award value is a suspiciously round number | low | 6,760 | 667 | 9.9% | 2,790 | award value not published |

## Scores

Awards with at least one fired rule: 1,417 (14.8%). Highest score: 23.

| Score band | Awards |
|---|---|
| 0 | 8,133 |
| 1-24 | 1,417 |
| 25-49 | 0 |
| 50-74 | 0 |
| 75-100 | 0 |

| Level | Awards |
|---|---|
| none | 9,550 |
| flag | 0 |
| alert | 0 |

Mean coverage: 29.6% of rules could be evaluated per award.

| Coverage | Awards |
|---|---|
| 8.3% | 12 |
| 16.7% | 2,782 |
| 25.0% | 2,717 |
| 33.3% | 3 |
| 41.7% | 4,036 |

## Rules firing together

| Pair | Awards |
|---|---|
| R10 + R12 | 30 |
| R8 + R12 | 24 |
| R8 + R11 | 16 |
| R7 + R8 | 14 |
| R7 + R12 | 12 |
| R8 + R10 | 8 |
| R11 + R12 | 6 |
| R7 + R10 | 1 |

## Isolation Forest

Awards with an anomaly percentile: 6,313. Of the top 1% (64 awards):

- 34 (53%) also fire R10 or R11;
- 64 (100%) are at least 100 times off their category's typical value, which points to capture errors rather than mispricing.

## Limits

- There is no labelled ground truth for irregular South African tenders, so these figures describe how the rules behave, not how accurate they are.
- No CIPC company or director data is loaded, so R1-R6 and R9 are not evaluated on any award and the maximum possible score is far below the flag line.
