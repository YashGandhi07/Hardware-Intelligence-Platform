# NORTHFLINT: Hardware Intelligence Platform

NORTHFLINT is my platform for measuring how my own computers perform. A C++ engine runs CPU
benchmarks, a FastAPI service stores every sample in PostgreSQL, and a web
dashboard shows live readings, compares runs and manages paired devices.

Everything runs on one computer today: the API and dashboard listen on loopback
only, and network access is deliberately disabled.

![Dashboard with live CPU and memory readings from an Apple M5](docs/images/dashboard.png)

*Live readings from the development Mac.*

## The problem

Hardware numbers are easy to collect and easy to misread. Tools report a
single best time, mix up estimates with measurements, or need a cloud account
to show what your own computer is doing. NORTHFLINT keeps the data on your
machine, stores every sample of every run, and says whether a difference
between two runs is supported by the samples or is likely noise.

## What it does today

- **Hardware monitoring:** live CPU and memory telemetry, recorded history, and
  read-only NVIDIA GPU readings from the desktop agent.
- **Performance analysis:** a C++20 benchmark engine, saved experiments in
  PostgreSQL, and statistical comparison of two runs.
- **Secure device management:** owner sign-in, owner-approved device pairing,
  revocable device credentials and an audited action framework.
- **Secure transport:** HTTPS with a private CA and a local operator token for
  command-line writes. A LAN listener is prepared but not enabled.

## Architecture

```mermaid
flowchart LR
  W[Dashboard<br/>Next.js] -->|JSON and live stream| A[API<br/>FastAPI, 127.0.0.1 only]
  G[Desktop agent] -->|device credential| A
  A -->|runs as a subprocess| E[Benchmark engine<br/>C++20]
  A --> T[CPU and memory readings]
  A --> D[(PostgreSQL)]
  G --> N[nvidia-smi, read-only]
```

The API runs the engine without a shell and rejects any report that does not
match its schema, so a crash or a broken report never reaches the database.

## Measured results

Apple M5, 16 GB, Apple clang 21 Release build, on battery, 28 December 2026.
30 measured runs each after warm-up, 16,777,216 elements.

| Workload | Threads | Median | 95th percentile |
|---|---:|---:|---:|
| Row sums, row by row | 1 | 7.44 ms | 7.56 ms |
| Row sums, column by column | 1 | 41.54 ms | 42.42 ms |
| Vector add | 1 | 1.75 ms | 1.83 ms |
| Vector add | 2 | 1.74 ms | 1.78 ms |
| Vector add | 4 | 1.76 ms | 2.07 ms |
| Vector add | 8 | 1.71 ms | 2.07 ms |

- Reading a matrix in memory order is 5.6 times faster than reading it across
  rows. A second pair of runs gave the same ratio.
- More threads did not speed up vector add at this size. That fits a workload
  limited by memory bandwidth, which these runs do not prove.

![Saved benchmark experiments with median, mean, p95 and standard deviation](docs/images/benchmarks.png)

Reproduce them with `POST /api/v1/benchmarks/run`, described in
[`backend/README.md`](backend/README.md).

## Engineering decisions

- **The engine is a separate process.** A crash or hang in C++ cannot take the
  API down, and a report is checked against its schema before it is saved.
- **I store every sample**, not only the average, so two runs can be compared
  with a Mann-Whitney U test. The comparison keeps what was observed apart from
  what the samples support.
- **Unavailable is not zero.** A reading the system cannot give is stored as
  missing, with the reason.
- **I don't trust loopback alone.** Writes from the command line need a token
  that only the owner can read; writes from a browser need the owner's session
  and a CSRF token.

## Repository layout

| Folder | Contents |
|---|---|
| `cpp/` | Benchmark engine and its tests |
| `backend/` | API, telemetry, desktop agent, migrations and tests |
| `frontend/` | Next.js dashboard |
| `docs/` | Handoff notes, validation procedure and images |

`gpu/`, `ml/`, `infra/`, `benchmarks/` and `tests/` are empty placeholders.

## Building the C++ engine

Requirements: a C++20 compiler (tested with Apple clang 21) and CMake 3.20 or newer.

```bash
cmake -S cpp -B cpp/build      # configure (Release by default)
cmake --build cpp/build        # compile
ctest --test-dir cpp/build     # run the C++ test suites
```

This builds the command-line tools used by the backend (`aether_cpu_profile`,
`aether_system_info`, `aether_run_benchmark`), the standalone benchmarks and
the tests; `aether_engine` is only a build smoke test. Build output in
`cpp/build/` is ignored by Git. See [`backend/README.md`](backend/README.md)
for the Python packages, the API, PostgreSQL setup and the Python tests.

## Tests

```bash
ctest --test-dir cpp/build                       # C++ engine
cd backend && .venv/bin/python -m pytest         # API, agent, security, database
cd frontend && npm run lint && npm test          # dashboard
cd frontend && npm run build && npm run test:e2e # dashboard in a browser
```

Database tests need a PostgreSQL test database, and Windows-only tests skip
themselves elsewhere.

CI runs the C++ tests and the full Python suite on macOS and Linux, the agent's
tests on Windows, and the dashboard's unit and browser tests on Linux. On
31 December 2026 that was 962 Python tests on macOS, 961 on Linux, 36 on Windows,
and 75 unit and 25 browser tests of the dashboard, all passing. Pull requests
that touch the code concerned also run C++ sanitizers, security mutation tests
and a dependency scan.

## Status

| Part | State |
|---|---|
| C++20 benchmark engine | Vector add (one or several threads) and matrix traversal; every output is checked against a reference |
| API and PostgreSQL storage | Benchmarks, history, comparison, telemetry and a live stream with an emergency stop |
| Dashboard | Live and saved telemetry, experiments, devices, pairing and sign-in |
| Accounts and pairing | One owner account, single-use pairing codes, revocable device credentials, audit log. No action runs on a device yet |
| Desktop agent | Run on macOS. Tested on Linux and Windows in CI, but **not yet run on a real Windows PC or NVIDIA GPU** |
| HTTPS and LAN access | HTTPS works on loopback; the LAN listener is not enabled |

**Next:** checks on a Windows PC with an RTX 4060 Ti, then LAN connectivity.
**Later, not started:** CUDA kernels, ML-guided tuning, an iPhone app, remote
desktop and file access, remote wake and game streaming.

The security design and what it does not cover are in
[`backend/SECURITY.md`](backend/SECURITY.md).

## Naming and compatibility

NORTHFLINT was previously called AETHER X. The rename covers everything
people see. Internal identifiers keep their old names, because stored
credentials, existing installations, scripts and CI depend on them:

- Python packages: `aether_api`, `aether_agent`, `aether_bench`, `aether_telemetry`
- C++ namespace and binaries: `aether::`, `aether_*`
- `AETHER_*` environment variables and the `X-AETHER-Local-Token` header
- Storage: `~/.aether-x/`, the agent folders `AETHER X Agent` (macOS and
  Windows) and `aether-x-agent` (Linux), and the `aether_x_*` databases and role

Renaming any of these needs a migration.
[`backend/tests/test_rebrand_compatibility.py`](backend/tests/test_rebrand_compatibility.py)
pins them.
