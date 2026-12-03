# 🧠 Apex DNS Changer — Engineering Knowledge

Architecture invariants, hard-won gotchas and conventions for this repository.
Read this before changing `core/`, `ui/`, `diagnostics/` or the packaging flow.
Design tokens live in [DESIGN.md](DESIGN.md); layering lives in
[ARCHITECTURE.md](ARCHITECTURE.md).

---

## 1. Architecture Invariants

1. **`core/` is GUI-free and import-safe.** No module in `core/` may import
   `tkinter` or a Windows-only symbol at import time. `test_imports.py` and
   `test_platform_independence.py` enforce this on Linux, macOS and Windows.
2. **Provider catalog is the single source of truth.** Every DNS endpoint comes
   from `core/providers.py` (`DEFAULT_PROVIDERS`). The UI, diagnostics and CLI
   must not keep private copies.
3. **Localized text is stored as catalog keys, not literals.** `DnsProvider`
   keeps `name_key` / `desc_key` / `badge_key`; `.label`, `.desc`, `.badge`
   resolve them at access time so a locale change is immediate. The AST test in
   `test_i18n.py` rejects hardcoded Turkish literals in UI and CLI modules.
4. **Compare IDs, never display labels.** Adaptive identifiers are
   `ALL_ADAPTERS_ID == "*"` and `CUSTOM_PROVIDER_ID == "custom"`. Labels are
   translated and therefore unstable as keys.
5. **Tk is single-threaded.** Core calls run on the `ThreadPoolExecutor` in
   `ui/app.py`; results return through a `queue.Queue` drained by the Tk thread.
   Never call `after()` or touch widgets from a worker.
6. **Design values come from `ui/theme.py`.** A new colour or font is first a
   constant, then a `DESIGN.md` token. No literal hex values inside widgets
   (the single exception is `DnsProvider.badge_color`).
7. **Settings reads never raise.** `core/settings.py` falls back to defaults on
   a missing, unreadable or corrupt file. Writes are atomic (temp file +
   `os.replace`); a failed write returns `False`.

---

## 2. Platform Gotchas

### PowerShell

- Execute scripts through `system.run_powershell()` (`-EncodedCommand`,
  UTF-16LE base64). `-Command` breaks on non-ASCII adapter names on Turkish
  Windows installs.
- Quote adapter names with `system.quote_powershell_literal()` (`'...'`,
  doubled `''`). Never interpolate raw input into a script.
- `CREATE_NO_WINDOW` is applied only on Windows; passing it elsewhere raises
  `AttributeError`. `system.run_hidden()` already handles this.

### DNS backend

- Windows reads adapters through the NetTCPIP PowerShell module with JSON
  output. Localized `netsh` text parsing is retained only as a fallback.
- IPv4 and IPv6 servers are applied in separate calls because they belong to
  different address families.
- `is_valid_ip()` uses `ipaddress`, not `socket.inet_aton`. The latter accepts
  `1.2.3` and `0x7f.1`, which Windows later rejects.
- Sanal adaptörler (`is_virtual`) must not be silently selected; changing DNS
  on a vEthernet adapter can cut connectivity.
- macOS/BSD are intentionally read-only. `ReadOnlyDnsBackend` refuses mutation
  with `UnsupportedPlatformError` instead of failing halfway.
- `DnsService` caches adapter state with a short TTL (3 s). Pass
  `refresh=True` after any write or when the user asks for current state.

### DoH and IPv6

- Quad9 requires HTTP/2: HTTP/1.1 gets `505 HTTP Version Not Supported`
  (RFC 8484 §5.2). `httpx[http2]` is optional; degrade gracefully.
- Cloudflare's wire endpoint is `/dns-query`. `/doh-query` returns HTTP 404.
- Layer `certifi`'s CA bundle onto the TLS context. The Windows store lacks the
  SSL.com intermediate in Cloudflare's DoH chain.
- RFC 8484 POST is preferred, GET is the fallback. JSON APIs (`dns.google`)
  take a different parser (`DOH_JSON` vs `DOH_WIRE`).

### Frozen builds

- Both executables share `main.py`. The default command is inferred from the
  executable name: `ApexDNSDiagnostics*` → `diagnostics`, otherwise `gui`.
- `ApexDNSChanger.exe` embeds a `requireAdministrator` manifest;
  `ApexDNSDiagnostics.exe` uses `asInvoker` so reports never prompt for UAC.
- `--no-elevation` skips the UAC relaunch for source runs and testing.
- Verify the embedded level with `tools/check_manifest.py`, not by eye.

---

## 3. Lessons Learned

- **`Frame` rejects tuple padding.** Tk's `Frame` constructor does not accept
  the 2- or 4-tuple padding that other toolkits allow. Asymmetric padding
  belongs on `pack()` / `grid()`, not the widget constructor.
- **`after()` from a worker silently never fires.** This previously left the
  adapter list empty and the busy flag latched, permanently disabling the UI.
  The queue pump is the only supported worker→UI path.
- **Console encoding matters.** Reconfigure stdout/stderr to UTF-8; Turkish
  text otherwise prints as mojibake on the default Windows code page.
- **Ping output is localized.** Parse RTT and loss with patterns covering
  Turkish, English and common European locales; fall back to the `Lost = N`
  counter when no percentage is present.
- **UAC relaunch must preserve argument boundaries.** Use
  `subprocess.list2cmdline`, not `" ".join(sys.argv)`.
- **The provider list must not mutate on typing.** Custom DNS fields produce a
  replaced `DnsProvider`; the shared catalog stays frozen.

---

## 4. Conventions

| Area | Convention |
| --- | --- |
| Python | 3.10+, `from __future__ import annotations`, type hints on public APIs |
| Lint | `ruff` with `E,F,W,I,B,UP,C4,SIM`; line length 120 |
| Naming | `snake_case` functions, `PascalCase` classes, frozen dataclasses for value objects |
| Errors | Structured result objects (`DohResult`, `ApplyResult`, `UpdateInfo`) instead of leaking exceptions to the UI |
| Comments | Explain *why* (platform quirk, protocol rule), not *what* |
| Tests | Offline by default; mark real-network tests with `@requires_network` |
| Docs | Root docs stay under 200 lines; each has one responsibility |

---

## 5. Verification Switches

| Variable | Effect |
| --- | --- |
| `APEX_DNS_CONFIG_DIR` | Redirects the settings directory (used by tests/CI) |
| `APEX_DNS_LOCALE` | Forces a locale before OS detection |
| `APEX_DNS_NETWORK_TESTS=1` | Enables tests that touch real DNS/DoH/ICMP |
| `APEX_DNS_UI_TESTS=1` | Enables Tk controller tests (needs a window server) |
| `APEX_CERT_THUMBPRINT` | Code-signing certificate thumbprint for `packaging/sign.ps1` |

Run `python main.py --debug ...` to re-raise the original exception instead of
printing a localized one-line error.

---

## 6. Related Documents

- [ARCHITECTURE.md](ARCHITECTURE.md) — layers, data flow, non-negotiable rules
- [DESIGN.md](DESIGN.md) — palette, typography, spacing, component recipes
- [TASKS.md](TASKS.md) — active work and backlog
- [AGENTS.md](AGENTS.md) — agent roles, coding rules, verification commands
- [ROADMAP.md](ROADMAP.md) — scheduled milestones
- [CHANGELOG.md](CHANGELOG.md) — shipped changes
