# LND `encrypted_bytes` — Smite Quick Start Coverage Report

Hosted Go source-coverage report from a Smite Quick Start fuzzing campaign:
**target** `lnd`, **scenario** `encrypted_bytes`, **mode** AFL++ Nyx (KVM-accelerated snapshot fuzzing).

Submitted as Test 1 of the Summer of Bitcoin 2026 Smite competency test by **Kotesh Murugan**.

## Live report

<https://koteshmurugan.github.io/Coverage_Report_LND_EncryptedBytes/>

## Campaign summary

| Metric | Value |
| --- | --- |
| Target / scenario | `lnd` × `encrypted_bytes` |
| Fuzzer | AFL++ 4.41a, Nyx mode |
| Host | GCP `n2-standard-4` (4 vCPUs, 16 GB RAM, nested KVM) |
| Run time | ~12 hours |
| Cycles done | 34 |
| Corpus inputs | 726 |
| Edges discovered | 25,216 |
| Stability | 95.75% |
| Crashes | 0 |
| Hangs | 0 |

## How the report was generated

After the AFL++ Nyx campaign finished, the saved corpus was replayed through a coverage-instrumented build of `lnd` using Smite's `scripts/coverage-report.sh`:

```sh
PARALLEL=8 ./scripts/coverage-report.sh \
    lnd encrypted_bytes \
    findings/lnd-encrypted_bytes/default/queue \
    ./lnd-encrypted_bytes-coverage
```

The script builds a coverage docker image, replays each corpus input through it, merges the resulting Go coverage data with `go tool covdata`, and renders a single-page HTML report.

The full report is the `index.html` file in this repository.
