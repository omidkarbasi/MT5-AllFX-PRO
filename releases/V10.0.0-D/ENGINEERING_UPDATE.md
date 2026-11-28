# V10.0.0-D Engineering Update

## Scope
Scanner-only reliability work based on the preserved V10.0.0-C baseline. Engine orchestration, AI batching, APEX, risk governance, V57 policy, UI, Kill Switch and Live lock are outside the change scope.

## New implementation
- Candidate identity contract from deep audit to ranked review output. Each deep-audited symbol must appear exactly once, including WATCH/BLOCK dispositions. Mismatch fails closed.
- Worker retry is now limited to missing or duplicate identities. Unambiguous valid initial rows survive a partial retry or retry timeout.
- Synthetic fault injection covers worker crash, timeout, retry timeout, malformed output and data disconnect classification.
- Reproducible candidate-identity microbenchmark covers 20, 50, 1,000, 5,000, 10,000 and 50,000 synthetic symbols.

## Validation
- Scanner-related regression selection: 52 passed, 0 failed, 1.67 seconds.
- Python compile: PASS.
- Full project suite: 1,797 collected; timed out at 300 seconds at approximately 62%. No full-suite PASS claim.
- Candidate audit synthetic benchmark: 5,000 symbols median 8.0614 ms; 50,000 symbols median 70.8995 ms.
- Windows-native QA, real MT5 fault injection, MT5 Demo E2E and real C-vs-D scanner benchmark: not run.

## Artifact
- ZIP: MT5_AllFX_PRO_V10_0_0_D_Scanner_Reliability_Performance_Development_Candidate.zip
- Size: 42,691,450 bytes
- SHA-256: ea861156d35d3f02c96257f33db01c20212c851310e1e9de932d2c2cd87eeff8
- ZIP CRC: PASS
- Manifest: 2,424 file entries verified, 0 mismatches

## Safety invariants
- No fixed symbol-count or candidate-count cap.
- V57 remains 75.0 / 80 / 15.
- Advisory modules remain analysis-only.
- Live execution remains LOCKED.
