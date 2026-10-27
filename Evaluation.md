
Generated 2026-10-27 14:56 UTC by `scripts/evaluate_detection.py` from the eTenders OCDS feed (file sha256 `a2849a632148...`).

## Dataset

| Measure | Value |
|---|---|
| Releases read | 35,309 |
| Awards loaded | 9,550 |
| Awards skipped | 1 |
| Awards scored | 9,550 |
| Time to load, score and rank all awards | 4.2 s |

| Skip reason | Awards |
|---|---|
| no identifiable supplier | 1 |

## Rules

Fire rate is the share of awards the rule could evaluate on which it fired.

| Rule | Severity | Evaluated | Fired | Fire rate | Not evaluated |
|---|---|---|---|---|---|
| R1 Company registered 30-89 days before tender close | high | 0 | 0 | n/a | 9,550 |
| R2 Company registered under 30 days before tender close | critical | 0 | 0 | n/a | 9,550 |
| R3 Company dormant for over 24 months before winning | medium | 0 | 0 | n/a | 9,550 |
| R4 Director on 3+ companies winning from the same buyer in 12 months | high | 0 | 0 | n/a | 9,550 |
| R5 Director overlap between winner and losing bidders | critical | 0 | 0 | n/a | 9,550 |
| R6 Director matches a politically exposed persons list | critical | 0 | 0 | n/a | 9,550 |
| R7 Repeat winner: 5+ awards from the same buyer in 24 months | medium | 9,547 | 132 | 1.4% | 3 |
| R8 Non-competitive award: single bidder or non-open procedure | medium | 9,534 | 297 | 3.1% | 16 |
| R9 Company industry does not match tender category | medium | 0 | 0 | n/a | 9,550 |
| R10 Award value far above comparable awards | high | 4,039 | 306 | 7.6% | 5,511 |
| R11 Award value far below comparable awards | medium | 4,039 | 116 | 2.9% | 5,511 |
| R12 Award value is a suspiciously round number | low | 6,760 | 667 | 9.9% | 2,790 |

## Why rules could not run

| Rule | Reason | Awards |
|---|---|---|
| R1 | CIPC registration date unknown | 9,547 |
| R1 | tender close date not published | 3 |
| R2 | CIPC registration date unknown | 9,547 |
| R2 | tender close date not published | 3 |
| R3 | CIPC filing history unknown | 9,547 |
| R3 | tender close date not published | 3 |
| R4 | supplier not matched to CIPC | 9,547 |
| R4 | tender close date not published | 3 |
| R5 | bidder list not published | 9,550 |
| R6 | supplier not matched to CIPC | 9,550 |
| R7 | tender close date not published | 3 |
| R8 | neither procurement method nor bidder list published | 16 |
| R9 | CIPC industry unknown | 9,550 |
| R10 | award value not published | 2,790 |
| R10 | tender category too broad to compare prices | 1,538 |
| R10 | fewer than 10 comparable awards | 712 |
| R10 | award value below R1000: placeholder or capture error | 447 |
| R10 | comparable awards have no price spread | 22 |
| R10 | tender close date not published | 2 |
| R11 | award value not published | 2,790 |
| R11 | tender category too broad to compare prices | 1,538 |
| R11 | fewer than 10 comparable awards | 712 |
| R11 | award value below R1000: placeholder or capture error | 447 |
| R11 | comparable awards have no price spread | 22 |
| R11 | tender close date not published | 2 |
| R12 | award value not published | 2,790 |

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
- No CIPC company or director data is loaded, so R1-R6 and R9 are not evaluated on any award. The rules that can run (R7, R8, R10 or R11, R12) add up to at most 34 points, below the flag line of 50, so no award can be flagged yet.
