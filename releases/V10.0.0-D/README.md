# MT5 AllFX PRO — V10.0.0-D

**Scanner Reliability & Performance Upgrade**  
**Status:** Development Candidate — not a final release  
**Baseline:** V10.0.0-C

## Package record

- Artifact: `MT5_AllFX_PRO_V10_0_0_D_Scanner_Reliability_Performance_Development_Candidate.zip`
- Size: 42,691,450 bytes
- SHA-256: `ea861156d35d3f02c96257f33db01c20212c851310e1e9de932d2c2cd87eeff8`
- ZIP entries: 2,426
- ZIP CRC: PASS
- SHA-256 manifest entries verified: 2,424; mismatches: 0

The binary package is archived in the user's ChatGPT Library. This repository branch records release metadata; the binary ZIP and complete source tree are not attached by this commit.

## Implemented Scanner work

- Loss-aware CPU worker recovery: retry only missing/duplicate identities and preserve valid initial rows.
- Exact Universe identity coverage audit from validated M15 input to CPU scoring output.
- M15 acquisition quality classification and cycle report.
- Feedback-based adaptive CPU worker waves using CPU, available RAM, and worker RSS.
- Deep-audit-to-ranked-candidate identity contract; every deep-audited symbol remains represented once, including WATCH/BLOCK.
- Synthetic fault injection for worker crash, timeout, retry timeout, malformed output, and data disconnect.
- Synthetic identity QA at 20, 50, 1,000, 5,000, 10,000, and 50,000 symbols.
- Future-to-input-chunk mapping defect fixed.

## Validation

- Scanner-related selected tests: **52 passed, 0 failed** in **1.67s**.
- Python compile: PASS.
- Full suite: **1,797 tests collected**; execution timed out after 300 seconds at approximately **62%** progress. Full-suite PASS is not claimed.
- Candidate identity microbenchmark: 5,000 symbols median **8.0614 ms**; 50,000 symbols median **70.8995 ms**. Synthetic audit only, not an MT5 scan benchmark.
- Windows-native QA: not run.
- Real MT5 worker fault injection: not run.
- MT5 Demo end-to-end: not run.
- Live execution remains LOCKED.

## Remaining release gates

- Real process/MT5 timeout and broker data-disconnect fault injection.
- End-to-end C-versus-D scanner performance benchmark in the MT5 environment.
- Full Suite completion and Windows-native QA.
- MT5 Demo end-to-end verification.

## Preserved constraints

- No fixed symbol-count or candidate-count cap introduced.
- V57 policy remains **75.0 / 80 / 15**.
- Engine, AI batching, APEX, risk governance, Kill Switch and UI remain outside the change scope.
- AI remains advisory-only; Live remains locked.
