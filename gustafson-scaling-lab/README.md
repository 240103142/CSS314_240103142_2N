# Gustafson Scaling Practice Lab

Four standard-library Python benchmarks for Gustafson weak scaling: quasi-Monte Carlo path integration, memory bandwidth, serial aggregation, and N-body IPC versus shared memory.

## Project role

**Individual lab participant:** implements and runs the benchmark kernels on the local machine, inspects the measured telemetry, and keeps the repository history tied to the real execution sequence.

## Current run status

`logs/task1.jsonl` contains one calibration record and nine completed trials from the local Mac run: three trials each at p=1, p=2, and p=4. The run was interrupted as the first p=8 trial began. Tasks 2–4 have source files but do not have run logs in this checkout. These files and logs do not yet satisfy the practice sheet's 95-minute run gate.

## Files

- `task1_mc.py` — quasi-Monte Carlo path-integral scaling.
- `task2_membw.py` — per-worker `array('Q')` memory sweeps.
- `task3_serial_dom.py` — parallel SHA-256 candidate generation with serial merging.
- `task4_nbody_weak.py` — N-body scaling through IPC and shared memory.
- `verify_gustafson.py` — checks the telemetry, paired N-body hashes, and required runtime.
- `logs/task1.jsonl` — raw records from the partial Task 1 run.

## Run

Run from this directory on macOS:

```sh
caffeinate -dims sh -c 'python3 task1_mc.py && python3 task2_membw.py && python3 task3_serial_dom.py && python3 task4_nbody_weak.py'
python3 verify_gustafson.py | tee RESULTS.txt
```

The default workload sizes are calibrated for this machine. Keep raw records and Git commits tied to trials that actually ran; the verifier intentionally rejects a total below 5,700 recorded seconds.
