# 🥓 Beacon Documentation

Welcome to the official documentation for **Beacon** (`v1.1.0`) — a lightweight, cross-platform terminal monitor for outbound process network activity with persistent SQLite baseline tracking and anomaly detection.

## Architecture Overview

Beacon operates as a non-blocking pipeline separating socket collection, background reverse DNS resolution, risk classification, and local persistence:

```mermaid
flowchart LR
    OS[OS Sockets<br/>psutil] --> Filter[Filter & Group<br/>Public IPv4/IPv6]
    Filter --> DNS[Background DNS<br/>ThreadPool + Cache]
    Filter --> Risk[Risk Engine<br/>whitelist.json]
    Risk --> DB[(SQLite WAL<br/>history.db)]
    DB -->|is_new flag| UI[Rich Live Terminal UI]
```
Documentation Pages
[Installation & Binary Verification](https://www.google.com/search?q=Installation-and-Verification&authuser=1) — Running standalone executables, verifying SHA256SUMS.txt, and installing from source.

[Risk Scoring & Whitelist](https://www.google.com/search?q=Risk-Scoring-and-Whitelist&authuser=1) — How RAW, SIZZLING, CRISPY, and BURNT levels work and how to tune trusted processes.

[SQLite Database & Security Hardening](https://www.google.com/search?q=Database-and-Security&authuser=1) — Schema details, WAL mode, POSIX 0700/0600 permissions, and symlink protection.