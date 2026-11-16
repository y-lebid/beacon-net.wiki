# 🥓 Beacon Documentation (`v1.1.0`)

**Beacon** is a lightweight, cross-platform terminal monitor for outbound process network activity.

It inspects active OS sockets in real time, resolves remote IP addresses to hostnames asynchronously without blocking the UI, classifies connections by risk ("roast level"), and maintains a local SQLite baseline to flag newly observed network targets (`[NEW]`).

## Core Capabilities at a Glance

- **Real-Time Socket Inspection:** Scans active IPv4 and IPv6 endpoints via `psutil` and renders a live `Rich` terminal dashboard.
- **Noise & Local Traffic Filtering:** Automatically strips loopback, private (`RFC 1918` / `ULA`), link-local, unspecified, and `TIME_WAIT` sockets so only meaningful external endpoints appear.
- **Socket Grouping:** Deduplicates identical `(process, remote_ip, remote_port, status)` tuples into a single row with a multiplier badge (`x2`, `x8`, etc.).
- **Non-Blocking Reverse DNS:** Resolves hostnames in a background daemon thread pool with in-memory caching and a strict 3-second timeout.
- **Behavioral Risk Classification:** Evaluates every outbound connection against `~/.beacon/whitelist.json` and remote port/state (`RAW`, `SIZZLING`, `CRISPY`, `BURNT`).
- **Persistent SQLite Baseline (`~/.beacon/history.db`):** Tracks `first_seen`, `last_seen` (UTC), resolved hostnames, risk levels, and cumulative scan sightings using SQLite WAL mode.
- **First-Seen Anomaly Badge (`[NEW]`):** Highlights connections never seen in previous runs or scans.
- **Local Data Hardening:** Enforces `0700` / `0600` POSIX permissions, atomic whitelist writes, and symlink rejection.
- **Zero-Dependency Binaries:** Distributed as standalone executables for Windows (`x64`, `ARM64`) and Linux (`x64`, `ARM64`) alongside Python source installation.

## Documentation Map

1. **[[Installation & Binaries](https://github.com/y-lebid/beacon-net/wiki/Home/Installation-and-Binaries)](Installation-and-Binaries)** — Standalone executables, `SHA256SUMS.txt` verification, source setup, and OS privilege requirements.
2. **[[CLI Reference](https://github.com/y-lebid/beacon-net/wiki/Home/CLI-Reference)](CLI-Reference)** — Complete guide to all flags (`--interval`, `--trust`, `--whitelist`, `--history`, `--suspicious`, `--limit`) and output columns.
3. **[[Detection & Risk Scoring](https://github.com/y-lebid/beacon-net/wiki/Home/Detection-and-Risk-Scoring)](Detection-and-Risk-Scoring)** — Exact filtering rules, roast level decision matrix, default whitelist entries, and `[NEW]` lifecycle.
4. **[[Architecture & Internals](https://github.com/y-lebid/beacon-net/wiki/Home/Architecture-and-Internals)](Architecture-and-Internals)** — Package structure (`src/beacon/`), data pipeline diagram, DNS worker internals, and CI/CD test suite.
5. **[[Database & Security](https://github.com/y-lebid/beacon-net/wiki/Home/Database-and-Security)](Database-and-Security)** — SQLite schema, `UPSERT` hostname preservation logic, POSIX hardening, and SAST/SCA auditing.