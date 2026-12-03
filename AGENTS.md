# 🤖 AGENTS — Apex DNS Changer Governance

Rules for any agent or developer working in this repository. The project is a
Python 3.10+ Tkinter desktop tool that reads and writes system DNS settings, so
correctness and recoverability outrank speed.

---

## 1. Roles

| Role | Owns | Must not |
| --- | --- | --- |
| **Planner** | Scope, acceptance criteria, task breakdown in `TASKS.md` | Edit production code without a stated goal |
| **Implementer** | `core/`, `ui/`, `diagnostics/`, `i18n/`, tests | Change platform backends without a regression test |
| **Reviewer** | Diff review, architecture invariants, security of command construction | Approve with failing lint/tests |
| **Release** | `packaging/`, manifests, signing, installer, CI | Publish unsigned or untagged artefacts silently |

One task, one owner. Parallel agents must not edit the same file concurrently.

---

## 2. Non-Negotiable Rules

1. **Never leave the network broken.** Any DNS write path must preserve a
   recovery route (DHCP reset or previous servers) and report partial failure
   through `ApplyResult`.
2. **No destructive Git.** Forbidden: `git reset --hard`, `git push --force`,
   `git clean -fd`, `git checkout .`. Use additive commits.
3. **No fake data.** Tests use real parsers and fixtures; telemetry, latency and
   provider results must come from actual probes. No placeholder numbers in
   docs or UI.
4. **No swallowed errors.** Empty `except: pass` blocks are forbidden. Return a
   structured error or log with context. `contextlib.suppress` is acceptable
   only for explicitly optional cleanup.
5. **No GUI imports in `core/`.** Cross-platform importability is a tested
   invariant, not a preference.
6. **Docs stay under 200 lines.** One responsibility per root document.
7. **Single source of truth.** Providers in `core/providers.py`, colours and
   fonts in `ui/theme.py`, translations in `i18n/catalog.py`.

---

## 3. Coding Guidelines

### Python

- Target 3.10+, `from __future__ import annotations`, type hints on public APIs.
- Prefer frozen `dataclass` / `slots` value objects over mutable dicts.
- Keep functions small and side effects explicit; core functions must be
  testable without a display or real network.
- Use `pathlib.Path`, not string path concatenation.
- Follow the existing ruff rule set (`E,F,W,I,B,UP,C4,SIM`, line length 120).

### Platform code

- Route subprocesses through `core.system.run_hidden()` and PowerShell through
  `run_powershell()`; never pass `CREATE_NO_WINDOW` on non-Windows.
- Quote external strings with `quote_powershell_literal()`; never interpolate
  adapter names or user input into a command.
- Validate addresses with `ipaddress` through `is_valid_ip()`.

### UI code

- Read every colour/font from `ui/theme.py`; add a token to `DESIGN.md` first.
- All blocking work goes to the executor; UI updates are posted through the
  inbox queue. Never call Tk from a worker thread.
- Localize all visible text through `t()`; no hardcoded Turkish or English
  strings in widgets, reports or CLI help.
- Keep the window at 560×730 and the footer to five equal buttons unless
  `DESIGN.md` is updated.

### Tests

- Put offline tests in `tests/`; use `@requires_network` for real probes.
- Add a regression test for every platform or parsing bug fixed.
- Do not depend on a specific adapter name, locale or DNS provider response in
  an offline test.

---

## 4. Verification Commands

Run from the repository root.

```bash
# Lint and formatting
python -m ruff check .
python -m ruff format --check .

# Offline test suite (default)
python -m unittest discover -s tests -t . -v

# Cross-platform import guard
python -c "import core.system, core.providers, core.resolver, core.dns_service, core.elevation, core.settings, core.updater, diagnostics.report, i18n, ui.app; print('imports ok')"

# Translation parity
python -c "import i18n.catalog as c; tr,en=set(c.TRANSLATIONS['tr']),set(c.TRANSLATIONS['en']); assert tr==en, sorted(tr^en); print(f'{len(tr)} keys')"

# CLI smoke
python main.py providers
python main.py --locale en providers
python main.py adapters
python main.py diagnostics --quick

# GUI without UAC
python main.py --no-elevation

# Network tests (opt-in)
APEX_DNS_NETWORK_TESTS=1 python -m unittest discover -s tests -t . -v
```

### Windows packaging

```powershell
pwsh -File packaging/build.ps1 -Clean
python tools/check_manifest.py dist/ApexDNSChanger.exe dist/ApexDNSDiagnostics.exe
./dist/ApexDNSDiagnostics.exe --version
python tools/make_icon.py   # must leave packaging/icon.ico unchanged
```

Set `APEX_CERT_THUMBPRINT` before building to sign. Use
`packaging/sign.ps1 -RequireSignature` in CI when signing is mandatory.

---

## 5. Change Workflow

1. Read `KNOWLEDGE.md` and the relevant module before editing.
2. State the goal and acceptance criterion in `TASKS.md`.
3. Make the smallest change that satisfies it; keep unrelated formatting out.
4. Run lint and the offline suite once; fix the root cause, not the symptom.
5. Update `CHANGELOG.md` (Keep a Changelog) and `TASKS.md`.
6. For UI work, refresh `screenshots/main.png` and check `DESIGN.md`.
7. Commit with a scoped message, then push additively.

---

## 6. Environment Switches

| Variable | Purpose |
| --- | --- |
| `APEX_DNS_CONFIG_DIR` | Isolate settings during tests/CI |
| `APEX_DNS_LOCALE` | Force `tr` or `en` |
| `APEX_DNS_NETWORK_TESTS=1` | Enable real DNS/DoH/ICMP tests |
| `APEX_DNS_UI_TESTS=1` | Enable Tk controller tests |
| `APEX_CERT_THUMBPRINT` | Signing certificate thumbprint |

---

## 7. Escalation

Stop and ask before:

- Changing DNS on more than one adapter in a non-interactive path.
- Adding a privileged helper, driver or service.
- Introducing a new runtime dependency or bundled binary.
- Rewriting a platform backend without a rollback path.
- Publishing a release, signing certificate or installer.

Escalation is not a failure; an unrecoverable network change is.

---

## 8. Reference

- [ARCHITECTURE.md](ARCHITECTURE.md) — layers and invariants
- [KNOWLEDGE.md](KNOWLEDGE.md) — gotchas and lessons
- [DESIGN.md](DESIGN.md) — visual contract
- [TASKS.md](TASKS.md) — active work
- [ROADMAP.md](ROADMAP.md) — milestones
- [CHANGELOG.md](CHANGELOG.md) — shipped changes

## Hafıza
- Oturum başında .agents/memory/MEMORY.md indeksini oku.
