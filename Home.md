# 🥓 Welcome to the Beacon Wiki

**Beacon** is a lightweight, real-time terminal monitor designed to give developers and power users instant visibility into outbound network connections made by local processes.

Unlike heavy packet sniffers (such as Wireshark or tcpdump) that inspect raw byte payloads, Beacon focuses on **process-level egress telemetry** — answering three immediate questions:
1. *Which application is talking to the internet right now?*
2. *Where is it connecting (domain, IP, port)?*
3. *Does this behavior match expected baseline activity?*

---

## 📚 Documentation Pages

* **[Architecture](Architecture)** — Module layout (`src/beacon/`), data collection pipeline, and non-blocking DNS worker pool.
* **[CLI Reference & Configuration](CLI-Reference-and-Configuration)** — Command-line flags, `~/.beacon/whitelist.json` management, and Roast Level rules.
* **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** — Resolving `Restricted` PIDs, VPN behavior, and DNS PTR limitations.

---

## ⚡ Quick Start

```bash
git clone https://github.com/y-lebid/beacon-net.git
cd beacon-net
python -m venv venv

# Activate environment (Windows)
venv\Scripts\activate
# Activate environment (Linux/macOS)
source venv/bin/activate

pip install -e .
beacon
```