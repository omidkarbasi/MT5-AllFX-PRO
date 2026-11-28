# MT5 AllFX PRO — V10.0.0-D

**Scanner Reliability & Performance Upgrade**  
**Status:** Development Candidate — not a final release  
**Baseline:** V10.0.0-C

## Package record

- Artifact: `MT5_AllFX_PRO_V10_0_0_D_Scanner_Reliability_Performance_Development_Candidate.zip`
- Size: 42,530,412 bytes
- SHA-256: `05c1a3e7e1a66ce12663d4578e5508220793129b9d6b9b8bba41d210a61aa842`
- ZIP entries: 2,419
- ZIP CRC: PASS
- SHA-256 manifest entries verified: 2,418; mismatches: 0

The binary package is archived in the user's ChatGPT Library. This repository commit records the release metadata only; the binary ZIP and complete source tree are not attached by this commit.

## Implemented Scanner work

- Worker batch recovery with one parent-side retry and explicit error rows for unresolved symbols.
- Exact Universe identity coverage audit from validated M15 input to CPU scoring output.
- M15 acquisition quality classification and cycle report (accepted, unavailable, incomplete, stale, conflicting, rejected).
- Feedback-based adaptive CPU worker waves using CPU, available RAM, and worker RSS.
- Synthetic Universe identity QA at 20, 50, 1,000 and 5,000 symbols.
- Future-to-input-chunk mapping defect fixed.

## Validation

- Scanner-related selected tests: **145 passed, 0 failed** in **2.46s**.
- Python compile: PASS.
- Full suite: **1,830 tests collected**; execution timed out after 300 seconds at approximately 20% progress. Full-suite PASS is not claimed.
- Windows-native QA: not run.
- MT5 Demo end-to-end: not run.
- Live execution remains LOCKED.

## Remaining release gates

- Candidate Integrity end-to-end validation.
- Full worker timeout / data-disconnect fault injection.
- C-versus-D performance benchmark and real MT5 scanner benchmark.
- Full Suite completion and Windows-native QA.

## Preserved constraints

- No fixed symbol-count or candidate-count cap introduced.
- V57 policy remains **75.0 / 80 / 15**.
- Engine, AI batching, APEX, risk governance, Kill Switch and UI remain outside the change scope.
- AI remains advisory-only; Live remains locked.
