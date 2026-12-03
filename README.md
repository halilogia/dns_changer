# Apex DNS Changer

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![Ruff](https://img.shields.io/badge/lint-ruff-D7FF64?logo=ruff&logoColor=black)](pyproject.toml)

**A cross-platform DNS manager and network diagnostics tool.** Benchmark popular DNS providers, switch adapter DNS settings in one click, run DoH and IPv6 probes, and generate machine-readable diagnostics reports—with a dark Tkinter GUI and standalone Windows executables.

---

## ✨ Features

- **Latency Benchmarking & One-Click Switch**: Dark-themed single-screen GUI that benchmarks DNS servers and recommends the fastest provider.
- **DoH (DNS over HTTPS) Testing**: Supports RFC 8484 (`POST` / `GET`) and JSON API endpoints.
- **IPv6 Diagnostics**: Checks stack availability, global address presence, `AAAA` resolution, and ICMPv6 latency.
- **Multi-Adapter & DHCP Reset**: Apply custom or preset DNS servers across multiple adapters or reset to DHCP.
- **Console Diagnostics & Automation**: Full CLI for DNS timings, DoH, IPv6, active adapters, packet loss, bandwidth, top network-using processes, and JSON output (`diagnostics-json`).
- **Bilingual (EN / TR)**: Automatic OS locale detection across GUI, CLI, and diagnostics reports (`--locale tr|en`).

---

## 🛠️ Tech Stack

- **Language & UI**: Python 3.10+, Tkinter (`ttk`)
- **Networking**: `requests`, `psutil`, `httpx[http2]` (optional for HTTP/2-only DoH endpoints like Quad9)
- **Tooling & Packaging**: `ruff`, `unittest`, PyInstaller, Inno Setup (`packaging/apex_dns.iss`)

---

## 🚀 Installation & Quick Start

```bash
git clone https://github.com/halilogia/dns_changer.git
cd dns_changer
python -m pip install -r requirements.txt
```

### CLI & GUI Usage

```bash
python main.py                      # Launch GUI (auto-elevates to admin on Windows if needed)
python main.py diagnostics          # Full console diagnostics report
python main.py diagnostics --quick  # Skip slower measurements
python main.py diagnostics-json     # Machine-readable JSON report
python main.py doh                  # Run DoH and IPv6 probes
python main.py adapters             # List network adapters
python main.py ping 1.1.1.1         # Measure latency and packet loss
python main.py speed                # Bandwidth test
python main.py providers            # List built-in DNS providers
python main.py --check-update       # Check for new GitHub releases
```

> **Note:** Pass `--locale tr|en` to override the UI/CLI language, or `--no-elevation` when running from source without UAC elevation. `dns_changer.py` is kept as a backward-compatible launcher forwarding to `main.py`.

### Persistent Settings

Preferences (last adapter/provider, custom DNS, window geometry, locale, update settings) are saved as JSON:

| Platform | Path |
| --- | --- |
| **Windows** | `%APPDATA%\ApexDNSChanger\settings.json` |
| **macOS** | `~/Library/Application Support/ApexDNSChanger/settings.json` |
| **Linux** | `~/.config/ApexDNSChanger/settings.json` |

Set `APEX_DNS_CONFIG_DIR` to override the configuration directory.

---

## 🖥️ Platform Support

| Operation | Windows | Linux | macOS |
| --- | --- | --- | --- |
| **Adapter Discovery** | PowerShell (`Get-NetAdapter`) | `nmcli` | `resolv.conf` |
| **Read DNS** | ✅ | ✅ | ✅ (read-only) |
| **Write / Reset DNS** | ✅ | ✅ | ❌ Not supported |

DNS benchmarking and network diagnostics work on all three platforms.

---

## 📦 Building Windows Executables & Running Tests

```powershell
# Build ApexDNSChanger.exe (requireAdministrator) & ApexDNSDiagnostics.exe (asInvoker)
pwsh -File packaging/build.ps1
pwsh -File packaging/build.ps1 -Clean

# Verify UAC manifest levels
python tools/check_manifest.py dist/ApexDNSChanger.exe dist/ApexDNSDiagnostics.exe
```

Optional code signing via `APEX_CERT_THUMBPRINT` and `packaging/sign.ps1`, plus Inno Setup installer via `packaging/apex_dns.iss`.

```bash
# Run cross-platform unit tests & linter
python -m unittest discover -s tests -t .
python -m ruff check .
```

---

## 📂 Project Structure

```text
dns_changer/
├── main.py             # CLI & application entrypoint
├── core/               # GUI-independent business logic (system, providers, resolver, dns_service, elevation, settings, updater)
├── ui/                 # Tkinter layer (theme, widgets, details, app)
├── diagnostics/        # Console diagnostics (speedtest, netusage, report)
├── i18n/               # EN/TR translation catalogs
├── packaging/          # PyInstaller spec, UAC manifest, Inno Setup script, build & sign scripts
├── tools/              # Icon generator, manifest checker, UI diagnostics
├── tests/              # Cross-platform unit tests
├── ARCHITECTURE.md     # Layer boundaries & architectural rules
└── DESIGN.md           # Color, typography & component tokens
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
