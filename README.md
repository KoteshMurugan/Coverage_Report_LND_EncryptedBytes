# CLN Dual-Funding — Smite Coverage Report

Hosted LLVM source-based coverage report from a Smite Quick Start fuzzing campaign:
**target** `cln`, **scenario** `dual_funding`, **mode** AFL++ Nyx (KVM-accelerated snapshot fuzzing).

Submitted as Test 1 of the Summer of Bitcoin 2026 Smite competency test by **Kotesh Murugan**.

## Live report

<https://koteshmurugan.github.io/Coverage_Report_LND_EncryptedBytes/>

## Campaign summary

| Metric | Value |
| --- | --- |
| Target / scenario | `cln` × `dual_funding` |
| Fuzzer | AFL++ 4.41a, Nyx mode |
| Host | GCP `n2-standard-4` (4 vCPUs, 16 GB RAM, nested KVM) |
| Function coverage | 36.17% (3009 / 8320) |
| Line coverage | 24.51% (33896 / 138286) |
| Region coverage | 25.47% (35061 / 137664) |
| Branch coverage | 17.52% (9186 / 52446) |

## How the report was generated

After the AFL++ Nyx campaign finished, the saved corpus was replayed through a coverage-instrumented build of `cln` using Smite's `scripts/coverage-report.sh`:

```sh
PARALLEL=8 ./scripts/coverage-report.sh \
    cln dual_funding \
    findings/cln-dual_funding/default/queue \
    ./cln-dual_funding-coverage
```

The script builds a coverage docker image, replays each corpus input through it, merges the resulting `*.profraw` data with `llvm-profdata`, and renders the per-file LLVM coverage report rooted at `index.html`.
