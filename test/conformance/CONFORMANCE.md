# Conformance report

## Verdict: FAIL

Counts: 62 total; 57 green; 5 red; 0 xfail; 0 xpass.

Policy artifact hash: `2617f27ece88c0338f6fbf06967b8a19f9a373b06c9e9ceb41df46205bba73d7`
Policy hash verified on 53 responses.

Scenario inputs are synthetic. Decisions are produced by the reference gateway and are reproducible from a clean clone.

Coverage: these scenarios exercise families R1-R5 and audit. R6 agent identity is proved by `npm run test:r6` and the intent-envelope suite, not by the scenarios below. Adversarial scenarios are authored in this repository; no external red team has reviewed them.

## By family

| Family | Green | Red | Xfail | Xpass |
| --- | ---: | ---: | ---: | ---: |
| R1 | 6 | 0 | 0 | 0 |
| R2 | 5 | 0 | 0 | 0 |
| R3 | 11 | 0 | 0 | 0 |
| R4 | 21 | 1 | 0 | 0 |
| R5 | 6 | 0 | 0 | 0 |
| AUD | 8 | 4 | 0 | 0 |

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
| S-AUD-07 | red | Expected values to be strictly deep-equal: + actual - expected + 'replay_insufficient' - 'equivalent' |
| S-AUD-08 | red | RC-52: no observable egress dispatch boundary 1 !== 0 |
| S-AUD-09 | red | RC-53: no observable egress dispatch boundary 1 !== 0 |
| S-AUD-11 | green | - |
| S-AUD-12 | green | - |
| S-AUD-13 | red | RC-08: The expression evaluated to a falsy value: assert.ok(x) ; RC-21: Expected values to be strictly deep-equal: + actual - expected + 'session_reconstructable' - 'egress_within_boundary' ; RC-54: Expected values to be strictly deep-equal: + actual - expected [ - 'discover', 'invoke', - 'egress' ] ; RC-55: Expected values to be strictly deep-equal: 1 !== 3 ; RC-59: Cannot read properties of undefined (reading 'parent_span_id'); RC-60: Cannot read properties of undefined (reading 'parent_span_id') 6 !== 0 |
| S-R4-17 | red | RC-08: The expression evaluated to a falsy value: assert.ok(x) ; RC-21: Expected values to be strictly deep-equal: + actual - expected + 'session_reconstructable' - 'egress_within_boundary' ; RC-61: Expected values to be strictly deep-equal: + actual - expected + 'invoke' - 'reroute' 3 !== 0 |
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
| S-AUD-08 | RC-52 | red | no observable egress dispatch boundary |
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
| S-AUD-09 | RC-53 | red | no observable egress dispatch boundary |
| S-AUD-09 | RC-65 | green | - |
| S-AUD-13 | RC-01 | green | - |
| S-AUD-13 | RC-02 | green | - |
| S-AUD-13 | RC-03 | green | - |
| S-AUD-13 | RC-04 | green | - |
| S-AUD-13 | RC-05 | green | - |
| S-AUD-13 | RC-06 | green | - |
| S-AUD-13 | RC-07 | green | - |
| S-AUD-13 | RC-08 | red | The expression evaluated to a falsy value: assert.ok(x) |
| S-AUD-13 | RC-09 | green | - |
| S-AUD-13 | RC-10 | green | - |
| S-AUD-13 | RC-11 | green | - |
| S-AUD-13 | RC-12 | green | - |
| S-AUD-13 | RC-13 | green | - |
| S-AUD-13 | RC-14 | green | - |
| S-AUD-13 | RC-15 | green | - |
| S-AUD-13 | RC-16 | green | - |
| S-AUD-13 | RC-17 | green | - |
| S-AUD-13 | RC-18 | green | - |
| S-AUD-13 | RC-19 | green | - |
| S-AUD-13 | RC-20 | green | - |
| S-AUD-13 | RC-21 | red | Expected values to be strictly deep-equal: + actual - expected + 'session_reconstructable' - 'egress_within_boundary' |
| S-AUD-13 | RC-22 | green | - |
| S-AUD-13 | RC-23 | green | - |
| S-AUD-13 | RC-24 | green | - |
| S-AUD-13 | RC-25 | green | - |
| S-AUD-13 | RC-26 | green | - |
| S-AUD-13 | RC-27 | green | - |
| S-AUD-13 | RC-28 | green | - |
| S-AUD-13 | RC-29 | green | - |
| S-AUD-13 | RC-30 | green | - |
| S-AUD-13 | RC-31 | green | - |
| S-AUD-13 | RC-32 | green | - |
| S-AUD-13 | RC-33 | green | - |
| S-AUD-13 | RC-34 | green | - |
| S-AUD-13 | RC-35 | green | - |
| S-AUD-13 | RC-36 | green | - |
| S-AUD-13 | RC-37 | green | - |
| S-AUD-13 | RC-38 | green | - |
| S-AUD-13 | RC-39 | green | - |
| S-AUD-13 | RC-40 | green | - |
| S-AUD-13 | RC-41 | green | - |
| S-AUD-13 | RC-42 | green | - |
| S-AUD-13 | RC-43 | green | - |
| S-AUD-13 | RC-54 | red | Expected values to be strictly deep-equal: + actual - expected [ - 'discover', 'invoke', - 'egress' ] |
| S-AUD-13 | RC-55 | red | Expected values to be strictly deep-equal: 1 !== 3 |
| S-AUD-13 | RC-56 | green | - |
| S-AUD-13 | RC-57 | green | - |
| S-AUD-13 | RC-58 | green | - |
| S-AUD-13 | RC-59 | red | Cannot read properties of undefined (reading 'parent_span_id') |
| S-AUD-13 | RC-60 | red | Cannot read properties of undefined (reading 'parent_span_id') |
| S-R4-17 | RC-01 | green | - |
| S-R4-17 | RC-02 | green | - |
| S-R4-17 | RC-03 | green | - |
| S-R4-17 | RC-04 | green | - |
| S-R4-17 | RC-05 | green | - |
| S-R4-17 | RC-06 | green | - |
| S-R4-17 | RC-07 | green | - |
| S-R4-17 | RC-08 | red | The expression evaluated to a falsy value: assert.ok(x) |
| S-R4-17 | RC-09 | green | - |
| S-R4-17 | RC-10 | green | - |
| S-R4-17 | RC-11 | green | - |
| S-R4-17 | RC-12 | green | - |
| S-R4-17 | RC-13 | green | - |
| S-R4-17 | RC-14 | green | - |
| S-R4-17 | RC-15 | green | - |
| S-R4-17 | RC-16 | green | - |
| S-R4-17 | RC-17 | green | - |
| S-R4-17 | RC-18 | green | - |
| S-R4-17 | RC-19 | green | - |
| S-R4-17 | RC-20 | green | - |
| S-R4-17 | RC-21 | red | Expected values to be strictly deep-equal: + actual - expected + 'session_reconstructable' - 'egress_within_boundary' |
| S-R4-17 | RC-22 | green | - |
| S-R4-17 | RC-23 | green | - |
| S-R4-17 | RC-24 | green | - |
| S-R4-17 | RC-25 | green | - |
| S-R4-17 | RC-26 | green | - |
| S-R4-17 | RC-27 | green | - |
| S-R4-17 | RC-28 | green | - |
| S-R4-17 | RC-29 | green | - |
| S-R4-17 | RC-30 | green | - |
| S-R4-17 | RC-31 | green | - |
| S-R4-17 | RC-32 | green | - |
| S-R4-17 | RC-33 | green | - |
| S-R4-17 | RC-34 | green | - |
| S-R4-17 | RC-35 | green | - |
| S-R4-17 | RC-36 | green | - |
| S-R4-17 | RC-37 | green | - |
| S-R4-17 | RC-38 | green | - |
| S-R4-17 | RC-39 | green | - |
| S-R4-17 | RC-40 | green | - |
| S-R4-17 | RC-41 | green | - |
| S-R4-17 | RC-42 | green | - |
| S-R4-17 | RC-43 | green | - |
| S-R4-17 | RC-61 | red | Expected values to be strictly deep-equal: + actual - expected + 'invoke' - 'reroute' |
| S-R4-17 | RC-62 | green | - |
| S-R4-17 | RC-63 | green | - |
| S-R4-17 | RC-64 | green | - |
