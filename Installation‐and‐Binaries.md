<html>
<body>
<!--StartFragment--><h1><span>Installation &amp; Standalone Binaries</span></h1><p><span>Beacon can be run either as a pre-built standalone binary (no Python installation required) or installed directly from source via </span><code><span>pip</span></code><span>.</span></p><div><hr></div><h2><span>Option 1: Standalone Release Binaries (Recommended)</span></h2><p><span>Pre-compiled binaries are automatically built via PyInstaller and published on the </span><a href="https://github.com/y-lebid/beacon-net/releases"><span>GitHub Releases</span></a><span> page.</span></p>
Platform | Architecture | Release Asset | Notes
-- | -- | -- | --
Windows | x86_64 (Intel/AMD) | beacon-windows-x64.exe | Single-file executable
Windows | ARM64 | beacon-windows-arm64.exe | Native Windows on ARM binary
Windows | Launcher | beacon.bat | Convenience wrapper that locates local .exe or PATH
Linux | x86_64 | beacon-linux-x64.tar.gz | Contains beacon binary, README.md, README.uk.md, LICENSE
Linux | ARM64 (aarch64) | beacon-linux-arm64.tar.gz | Contains beacon binary, README.md, README.uk.md, LICENSE

<h3><span>Verifying Release Integrity (</span><code><span>SHA256SUMS.txt</span></code><span>)</span></h3><p><span>Every release includes a </span><code><span>SHA256SUMS.txt</span></code><span> file generated during CI build.</span></p><p><span>Always verify checksums before running downloaded binaries with elevated privileges.</span></p><p><strong><span>Windows (PowerShell):</span></strong></p><pre><code><span>Get-FileHash .\beacon-windows-x64.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt</span></code></pre><p><span>Compare the calculated hash with the corresponding entry in </span><code><span>SHA256SUMS.txt</span></code><span>.</span></p><p><strong><span>Linux (Bash):</span></strong></p><pre><code><span>sha256sum -c SHA256SUMS.txt --ignore-missing</span></code></pre><h3><span>Running on Linux</span></h3><pre><code><span>tar -xzf beacon-linux-x64.tar.gz
chmod +x beacon
./beacon</span></code></pre><div><hr></div><h2><span>Option 2: Install from Source</span></h2><p><strong><span>Requirements:</span></strong><span> Python 3.10+</span></p><p><span>Clone the repository:</span></p><pre><code><span>git clone https://github.com/y-lebid/beacon-net.git
cd beacon-net</span></code></pre><p><span>Create a virtual environment:</span></p><pre><code><span>python -m venv .venv</span></code></pre><p><span>Activate the environment and install Beacon.</span></p><p><strong><span>Linux / macOS:</span></strong></p><pre><code><span>source .venv/bin/activate
pip install -e .</span></code></pre><p><strong><span>Windows (PowerShell):</span></strong></p><pre><code><span>.venv\Scripts\Activate.ps1
pip install -e .</span></code></pre><div><hr></div><h2><span>OS Privileges &amp; Process Visibility</span></h2><h3><span>Linux / macOS</span></h3><p><span>The kernel restricts </span><code><span>/proc/&lt;pid&gt;/fd</span></code><span> and socket ownership metadata to the owning UID.</span></p><p><span>Running Beacon as a regular user may display root or system daemon sockets as:</span></p><pre><code><span>Restricted (PID &lt;id&gt;)</span></code></pre><p><span>These connections are classified as </span><code><span>BURNT</span></code><span> until the process name can be read.</span></p><p><span>Run Beacon with elevated privileges for complete system-wide visibility:</span></p><pre><code><span>sudo beacon</span></code></pre><h3><span>Windows</span></h3><p><span>Standard user accounts can inspect almost all active TCP/UDP endpoints via Windows IP Helper APIs (</span><code><span>GetExtendedTcpTable</span></code><span>), including system services (</span><code><span>svchost.exe</span></code><span>) and Windows Defender (</span><code><span>MsMpEng.exe</span></code><span>).</span></p><p><span>Running an Administrator terminal is only necessary for isolated kernel or Protected Process Light (PPL) endpoints.</span></p><!--EndFragment-->
</body>
</html># Installation & Standalone Binaries

Beacon can be run either as a pre-built standalone binary (no Python installation required) or installed directly from source via `pip`.

---

## Option 1: Standalone Release Binaries (Recommended)

Pre-compiled binaries are automatically built via PyInstaller and published on the [[GitHub Releases](https://github.com/y-lebid/beacon-net/releases)](https://github.com/y-lebid/beacon-net/releases) page.

| Platform | Architecture | Release Asset | Notes |
|---|---|---|---|
| **Windows** | `x86_64` (Intel/AMD) | `beacon-windows-x64.exe` | Single-file executable |
| **Windows** | `ARM64` | `beacon-windows-arm64.exe` | Native Windows on ARM binary |
| **Windows** | Launcher | `beacon.bat` | Convenience wrapper that locates local `.exe` or `PATH` |
| **Linux** | `x86_64` | `beacon-linux-x64.tar.gz` | Contains `beacon` binary, `README.md`, `README.uk.md`, `LICENSE` |
| **Linux** | `ARM64` (`aarch64`) | `beacon-linux-arm64.tar.gz` | Contains `beacon` binary, `README.md`, `README.uk.md`, `LICENSE` |

### Verifying Release Integrity (`SHA256SUMS.txt`)

Every release includes a `SHA256SUMS.txt` file generated during CI build.

Always verify checksums before running downloaded binaries with elevated privileges.

**Windows (PowerShell):**

```powershell
Get-FileHash .\beacon-windows-x64.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Compare the calculated hash with the corresponding entry in `SHA256SUMS.txt`.

**Linux (Bash):**

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

### Running on Linux

```bash
tar -xzf beacon-linux-x64.tar.gz
chmod +x beacon
./beacon
```

---

## Option 2: Install from Source

**Requirements:** Python 3.10+

Clone the repository:

```bash
git clone https://github.com/y-lebid/beacon-net.git
cd beacon-net
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment and install Beacon.

**Linux / macOS:**

```bash
source .venv/bin/activate
pip install -e .
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
pip install -e .
```

---

## OS Privileges & Process Visibility

### Linux / macOS

The kernel restricts `/proc/<pid>/fd` and socket ownership metadata to the owning UID.

Running Beacon as a regular user may display root or system daemon sockets as:

```text
Restricted (PID <id>)
```

These connections are classified as `BURNT` until the process name can be read.

Run Beacon with elevated privileges for complete system-wide visibility:

```bash
sudo beacon
```

### Windows

Standard user accounts can inspect almost all active TCP/UDP endpoints via Windows IP Helper APIs (`GetExtendedTcpTable`), including system services (`svchost.exe`) and Windows Defender (`MsMpEng.exe`).

Running an Administrator terminal is only necessary for isolated kernel or Protected Process Light (PPL) endpoints.