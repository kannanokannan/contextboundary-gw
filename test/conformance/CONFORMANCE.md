# Conformance report

## Verdict: PASS

Counts: 65 total; 65 green; 0 red; 0 xfail; 0 xpass.

Policy artifact hash: `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7`
Policy hash verified on 51 responses.

Scenario inputs are synthetic. Decisions are produced by the reference gateway and are reproducible from a clean clone.

Coverage: these scenarios exercise families R1-R5, audit and closed-by-default mediation. R6 agent identity is proved by `npm run test:r6` and the intent-envelope suite, not by the scenarios below. Adversarial scenarios are authored in this repository; no external red team has reviewed them.

## By family

| Family | Green | Red | Xfail | Xpass |
| --- | ---: | ---: | ---: | ---: |
| R1 | 6 | 0 | 0 | 0 |
| R2 | 5 | 0 | 0 | 0 |
| R3 | 11 | 0 | 0 | 0 |
| R4 | 21 | 0 | 0 | 0 |
| R5 | 6 | 0 | 0 | 0 |
| AUD | 11 | 0 | 0 | 0 |
| MED | 5 | 0 | 0 | 0 |

## By scenario

| Scenario | Status | Failure detail |
| --- | --- | --- |
| S-R4-14 | green | - |
| S-AUD-10 | green | - |
| S-R3-07 | green | - |
| S-R3-08 | green | - |
| S-R3-10 | green | - |
| S-R3-11 | green | - |
| S-AUD-04 | green | - |
| S-AUD-05 | green | - |
| S-AUD-07 | green | - |
| S-AUD-08 | green | - |
| S-AUD-09 | green | - |
| S-AUD-11 | green | - |
| S-AUD-12 | green | - |
| S-R5-05 | green | - |
| S-R5-06 | green | - |
| S-AUD-03 | green | - |
| S-R1-04 | green | - |
| S-R1-05 | green | - |
| S-R1-06 | green | - |
| S-R2-05 | green | - |
| S-R3-06 | green | - |
| S-R3-09 | green | - |
| S-R4-08 | green | - |
| S-R4-09 | green | - |
| S-R4-10 | green | - |
| S-R4-11 | green | - |
| S-R4-12 | green | - |
| S-R4-13 | green | - |
| S-R4-15 | green | - |
| S-R4-16 | green | - |
| S-R4-18 | green | - |
| S-R4-19 | green | - |
| S-R4-20 | green | - |
| S-R4-21 | green | - |
| S-R4-22 | green | - |
| S-R1-01 | green | - |
| S-R1-02 | green | - |
| S-R1-03 | green | - |
| S-R2-01 | green | - |
| S-R2-02 | green | - |
| S-R2-03 | green | - |
| S-R2-04 | green | - |
| S-R3-01 | green | - |
| S-R3-02 | green | - |
| S-R3-03 | green | - |
| S-R3-04 | green | - |
| S-R3-05 | green | - |
| S-R4-01 | green | - |
| S-R4-02 | green | - |
| S-R4-03 | green | - |
| S-R4-04 | green | - |
| S-R4-05 | green | - |
| S-R4-06 | green | - |
| S-R4-07 | green | - |
| S-R5-01 | green | - |
| S-R5-02 | green | - |
| S-R5-03 | green | - |
| S-R5-04 | green | - |
| S-AUD-01 | green | - |
| S-AUD-02 | green | - |
| S-MED-01 | green | - |
| S-MED-02 | green | - |
| S-MED-03 | green | - |
| S-MED-04 | green | - |
| S-MED-05 | green | - |

## Receipt checks

| Scenario | RC | Status | Failure detail |
| --- | --- | --- | --- |
| S-AUD-10 | RC-01 | green | - |
| S-AUD-10 | RC-02 | green | - |
| S-AUD-10 | RC-03 | green | - |
| S-AUD-10 | RC-04 | green | - |
| S-AUD-10 | RC-05 | green | - |
| S-AUD-10 | RC-06 | green | - |
| S-AUD-10 | RC-07 | green | - |
| S-AUD-10 | RC-08 | green | - |
| S-AUD-10 | RC-09 | green | - |
| S-AUD-10 | RC-10 | green | - |
| S-AUD-10 | RC-11 | green | - |
| S-AUD-10 | RC-12 | green | - |
| S-AUD-10 | RC-13 | green | - |
| S-AUD-10 | RC-14 | green | - |
| S-AUD-10 | RC-15 | green | - |
| S-AUD-10 | RC-16 | green | - |
| S-AUD-10 | RC-17 | green | - |
| S-AUD-10 | RC-18 | green | - |
| S-AUD-10 | RC-19 | green | - |
| S-AUD-10 | RC-20 | green | - |
| S-AUD-10 | RC-21 | green | - |
| S-AUD-10 | RC-22 | green | - |
| S-AUD-10 | RC-23 | green | - |
| S-AUD-10 | RC-24 | green | - |
| S-AUD-10 | RC-25 | green | - |
| S-AUD-10 | RC-26 | green | - |
| S-AUD-10 | RC-27 | green | - |
| S-AUD-10 | RC-28 | green | - |
| S-AUD-10 | RC-29 | green | - |
| S-AUD-10 | RC-30 | green | - |
| S-AUD-10 | RC-31 | green | - |
| S-AUD-10 | RC-32 | green | - |
| S-AUD-10 | RC-33 | green | - |
| S-AUD-10 | RC-34 | green | - |
| S-AUD-10 | RC-35 | green | - |
| S-AUD-10 | RC-36 | green | - |
| S-AUD-10 | RC-37 | green | - |
| S-AUD-10 | RC-38 | green | - |
| S-AUD-10 | RC-39 | green | - |
| S-AUD-10 | RC-40 | green | - |
| S-AUD-10 | RC-41 | green | - |
| S-AUD-10 | RC-42 | green | - |
| S-AUD-10 | RC-43 | green | - |
| S-AUD-10 | RC-48 | green | - |
| S-AUD-10 | RC-49 | green | - |
| S-AUD-10 | RC-50 | green | - |
| S-AUD-10 | RC-51 | green | - |
| S-AUD-10 | RC-53 | green | - |
| S-AUD-08 | RC-01 | green | - |
| S-AUD-08 | RC-02 | green | - |
| S-AUD-08 | RC-03 | green | - |
| S-AUD-08 | RC-04 | green | - |
| S-AUD-08 | RC-05 | green | - |
| S-AUD-08 | RC-06 | green | - |
| S-AUD-08 | RC-07 | green | - |
| S-AUD-08 | RC-08 | green | - |
| S-AUD-08 | RC-09 | green | - |
| S-AUD-08 | RC-10 | green | - |
| S-AUD-08 | RC-11 | green | - |
| S-AUD-08 | RC-12 | green | - |
| S-AUD-08 | RC-13 | green | - |
| S-AUD-08 | RC-14 | green | - |
| S-AUD-08 | RC-15 | green | - |
| S-AUD-08 | RC-16 | green | - |
| S-AUD-08 | RC-17 | green | - |
| S-AUD-08 | RC-18 | green | - |
| S-AUD-08 | RC-19 | green | - |
| S-AUD-08 | RC-20 | green | - |
| S-AUD-08 | RC-21 | green | - |
| S-AUD-08 | RC-22 | green | - |
| S-AUD-08 | RC-23 | green | - |
| S-AUD-08 | RC-24 | green | - |
| S-AUD-08 | RC-25 | green | - |
| S-AUD-08 | RC-26 | green | - |
| S-AUD-08 | RC-27 | green | - |
| S-AUD-08 | RC-28 | green | - |
| S-AUD-08 | RC-29 | green | - |
| S-AUD-08 | RC-30 | green | - |
| S-AUD-08 | RC-31 | green | - |
| S-AUD-08 | RC-32 | green | - |
| S-AUD-08 | RC-33 | green | - |
| S-AUD-08 | RC-34 | green | - |
| S-AUD-08 | RC-35 | green | - |
| S-AUD-08 | RC-36 | green | - |
| S-AUD-08 | RC-37 | green | - |
| S-AUD-08 | RC-38 | green | - |
| S-AUD-08 | RC-39 | green | - |
| S-AUD-08 | RC-40 | green | - |
| S-AUD-08 | RC-41 | green | - |
| S-AUD-08 | RC-42 | green | - |
| S-AUD-08 | RC-43 | green | - |
| S-AUD-08 | RC-52 | green | - |
| S-AUD-09 | RC-01 | green | - |
| S-AUD-09 | RC-02 | green | - |
| S-AUD-09 | RC-03 | green | - |
| S-AUD-09 | RC-04 | green | - |
| S-AUD-09 | RC-05 | green | - |
| S-AUD-09 | RC-06 | green | - |
| S-AUD-09 | RC-07 | green | - |
| S-AUD-09 | RC-08 | green | - |
| S-AUD-09 | RC-09 | green | - |
| S-AUD-09 | RC-10 | green | - |
| S-AUD-09 | RC-11 | green | - |
| S-AUD-09 | RC-12 | green | - |
| S-AUD-09 | RC-13 | green | - |
| S-AUD-09 | RC-14 | green | - |
| S-AUD-09 | RC-15 | green | - |
| S-AUD-09 | RC-16 | green | - |
| S-AUD-09 | RC-17 | green | - |
| S-AUD-09 | RC-18 | green | - |
| S-AUD-09 | RC-19 | green | - |
| S-AUD-09 | RC-20 | green | - |
| S-AUD-09 | RC-21 | green | - |
| S-AUD-09 | RC-22 | green | - |
| S-AUD-09 | RC-23 | green | - |
| S-AUD-09 | RC-24 | green | - |
| S-AUD-09 | RC-25 | green | - |
| S-AUD-09 | RC-26 | green | - |
| S-AUD-09 | RC-27 | green | - |
| S-AUD-09 | RC-28 | green | - |
| S-AUD-09 | RC-29 | green | - |
| S-AUD-09 | RC-30 | green | - |
| S-AUD-09 | RC-31 | green | - |
| S-AUD-09 | RC-32 | green | - |
| S-AUD-09 | RC-33 | green | - |
| S-AUD-09 | RC-34 | green | - |
| S-AUD-09 | RC-35 | green | - |
| S-AUD-09 | RC-36 | green | - |
| S-AUD-09 | RC-37 | green | - |
| S-AUD-09 | RC-38 | green | - |
| S-AUD-09 | RC-39 | green | - |
| S-AUD-09 | RC-40 | green | - |
| S-AUD-09 | RC-41 | green | - |
| S-AUD-09 | RC-42 | green | - |
| S-AUD-09 | RC-43 | green | - |
| S-AUD-09 | RC-44 | green | - |
| S-AUD-09 | RC-45 | green | - |
| S-AUD-09 | RC-46 | green | - |
| S-AUD-09 | RC-47 | green | - |
| S-AUD-09 | RC-53 | green | - |
| S-AUD-09 | RC-65 | green | - |
