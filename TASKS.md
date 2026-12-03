# 📋 TASKS — Apex DNS Changer

Working checklist derived from [ROADMAP.md](ROADMAP.md). Completed work that has
shipped is summarised here; the authoritative history is
[CHANGELOG.md](CHANGELOG.md).

**Current version:** 2.0.0 · **Python:** 3.10+ · **Status:** v2.1 features
implemented, release blocked on external items.

---

## 🚀 Active — v2.1 Ship Quality

- [x] **Localization.** Turkish/English catalogs for UI, diagnostics and CLI;
      parity test for keys and `{placeholder}` sets.
- [x] **Persistent settings.** Atomic JSON store for adapter, provider, custom
      DNS, window geometry, locale and update preference.
- [x] **Auto-update.** GitHub releases check, startup prompt and
      `--check-update`; failures return structured errors.
- [x] **Failure reporting.** Connection detail window (`ui/details.py`) with
      per-adapter status, DNS servers, DHCP flag and backend errors.
- [x] **Code-signing pipeline.** `packaging/sign.ps1` with `signtool` or
      `Set-AuthenticodeSignature`, called by `build.ps1`.
- [x] **Installer definition.** `packaging/apex_dns.iss` (Inno Setup 6) with
      Start menu group and optional desktop shortcut.
- [x] **Continuous integration.** Ruff, cross-platform tests, translation
      parity, CLI smoke tests, UAC assertion and a Windows build job.
- [x] **Design system.** `DESIGN.md` tokens matched to `ui/theme.py`.
- [ ] **Tag a release.** No GitHub release exists yet, so the updater has
      nothing to offer.
- [ ] **Obtain a code-signing certificate.** Without it, binaries remain
      unsigned and SmartScreen warns.
- [ ] **Compile the installer with Inno Setup 6.** `apex_dns.iss` has been
      verified by inspection only.

---

## 🔜 Next — v2.2 Networking Depth

- [ ] **DNS leak test.** Compare the resolver observed by a probe domain with
      the configured provider (confirms VPN / DoH is actually in use).
- [ ] **Local DoH proxy.** Bind `127.0.0.1:5353` and forward to a DoH endpoint;
      requires a stub resolver or NRPT-style split.
- [ ] **Tracert / MTR.** Add path visibility so congested hops are identifiable.
- [ ] **IPv6 DNS configuration UI.** `set_dns_servers` can reach IPv6 through a
      secondary PowerShell call, but there is no UI affordance.
- [ ] **Per-app DNS on Windows.** Requires a WFP or split-tunnel driver; decide
      whether the effort is justified before starting.

---

## 🧭 Later — v2.3 Platform Reach

- [ ] **macOS DNS write support.** Currently refused by design; needs a decision
      on privileged helper installation and `scutil`/`dsconfigutil`.
- [ ] **systemd-resolved backend.** Requires a robust parser for localized
      `resolvectl` output; session-scoped and non-persistent.
- [ ] **Windows on ARM64.** The PyInstaller spec currently builds x64 only.

---

## 💡 Ideas — Not Scheduled

- [ ] Scheduled profile switching (for example, gaming DNS during play hours).
- [ ] Encrypted DNS as the default rather than an opt-in measurement.
- [ ] Per-domain override table.
- [ ] Opt-in telemetry, off by default.
- [ ] Tray icon and background profile switching.

---

## ✅ Completed — 2.0.0 Rewrite

- [x] Layered package replacing the 718-line `dns_changer.py` monolith:
      `core/`, `ui/`, `diagnostics/`, `i18n/`.
- [x] CLI subcommands: `gui`, `diagnostics`, `diagnostics-json`, `ping`,
      `speed`, `doh`, `adapters`, `providers`.
- [x] DoH probing over RFC 8484 wire format and JSON APIs, with optional HTTP/2.
- [x] IPv6 health check: stack, global address, AAAA resolution, ICMPv6 RTT.
- [x] Windows `.exe` pipeline: GUI with `requireAdministrator`, diagnostics with
      `asInvoker`, reproducible icon, manifest verifier.
- [x] Linux NetworkManager backend via `nmcli`; macOS/BSD read-only backend.
- [x] Worker-pool execution with a Tk-thread inbox queue.
- [x] Unit, cross-platform, DNS wire-format, DoH, UI-controller and CLI tests.
- [x] GitHub Actions CI across Ubuntu, Windows and macOS.

---

## 🔒 Blocked / External

| Item | Blocker |
| --- | --- |
| Release and updater verification | No tagged GitHub release |
| Signed binaries | No Authenticode certificate |
| Installer end-to-end test | Inno Setup 6 not installed |

---

## Definition of Done

A task is complete only when:

1. `python -m ruff check .` and `python -m ruff format --check .` pass.
2. `python -m unittest discover -s tests -t .` passes (network tests optional).
3. Import check succeeds on a non-Windows platform.
4. UI changes are reflected in `screenshots/` and match `DESIGN.md`.
5. This file and `CHANGELOG.md` are updated in the same change.
