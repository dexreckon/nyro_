# Nyro: continue in a new session (read this first)

This file is a full briefing so a fresh Claude Code session (or a person) can pick up exactly where the work stands.
Written 2026-12-11 against branch `claude/compassionate-fermat-7tw05n`, latest commit `9a3c9cb` (2026-11-19).
Repo: https://github.com/dexreckon/nyro_

**Paste this to start the new session:**
> Read `CONTINUE.md`, then `HANDOVER_V2.md` and `README.md` in this repo. Don't change anything yet. Tell me in 10 lines what
> state the project is in and which "Open items" in CONTINUE.md section 8 you'd do first. Then wait for my go-ahead.

---

## 1. What Nyro is
A Windows desktop assistant you control by voice (hotkey / "Hey Nyro") or from your phone (chat app / APK), powered by the
**Claude Code CLI on a Claude Pro login** (no API key), pinned to `claude-haiku-5-5` at low effort to save plan usage.
It controls the PC, explains anything on screen with a red cursor/boxes overlay, reads/writes documents, organises files,
writes code, and drives mouse/keyboard, with a safety gate and phone approvals.

```
Phone app / browser --https--> Relay (FastAPI, WebSocket) <--outbound-- Windows host (tray app)
                                                                |- hotkey / barge-in -> Whisper -> intent router
                                                                |- instant commands run locally (0 AI requests)
                                                                |- everything else -> claude -p with ONE persona's scoped MCP tools
                                                                |- Dynamic Island pill + red-cursor overlay (separate Qt processes)
                                                                `- SQLite budget (400 AI req/day) + search index
```

## 2. The user and how they work (so you match their expectations)
- Wants working deliverables, not plans. Writes short, often ALL-CAPS messages. Asked for: build everything autonomously
  ("I'm going to sleep, you have my permission"), a ChatGPT-like phone UI, an APK, a Windows app, a handover file.
- Languages: **English, Urdu (script) and Roman Urdu** (voice and text). Windows laptop; Claude Pro plan.
- Hard cap they chose: **400 AI requests/day**; the app must keep working (local commands) after the cap.
- They have a **VPS (4 GB) already running QuickBites in Docker**; Nyro must coexist (see `docs/SHARED_VPS.md`).
  I never learned which reverse proxy QuickBites uses; that answer decides the exact proxy config.
- They could not get a free Picovoice account, so wake word = **openwakeword** (user said they are training a "Hey Nyro" model).
- They interrupted me once when I started writing local-build scripts; do not add unrequested files without asking.
- Honesty matters to them: always say what is verified and what is not.

## 3. Environment facts for whoever continues
- The Claude Code **cloud sandbox is Linux** and **cannot compile the APK**: network policy blocks `dl.google.com` (Android SDK + Google Maven).
  The APK is built by **GitHub Actions** (`.github/workflows/android.yml`, runs on pushes touching `mobile/**`, `pwa/**`, `tests/js/**`).
  Windows-only code (volume, capture, overlay, tray, mic, TTS playback, Explorer/desktop icons) can only be truly tested on the user's PC.
- GitHub access in sandbox: the GitHub MCP is retired; use `gh api` (REST). CI status: `gh api repos/dexreckon/nyro_/actions/runs`.
  Last CI runs were green (run 4 on `9a3c9cb`).
- Pushing to `mobile/` or `pwa/` triggers a rebuild that **cancels an in-progress build on the same branch** (concurrency group), so batch such pushes.
- Pins that matter: `mcp>=1.9,<2` (v2 renamed FastMCP), Capacitor **7.6** + `@capacitor-community/speech-recognition@7.0.1` (a tested pair), JDK 21.
- Never commit: `.token`, `nyro_config.local.json`, `nyro_data/`, `models/*.onnx` (all git-ignored). The committed `nyro-sideload.keystore` is intentional and
  public (personal sideload signing; **never** for Play Store).

## 4. History: what was built, in order
1. **Phase 1** scaffold, `nyro_config.json`, `firewall.py` (path jail, soft-delete to `.nyro_trash`, green/yellow/red risk tiers), `budget.py` (SQLite daily cap, refunds, override).
2. **Phase 2** PyQt6 click-through overlay (cursor, box, arrow, circle, step HUD), loopback HTTP bridge (browser-origin requests rejected), 800px WebP scaler + coordinate mapping, click-to-advance.
3. **Phase 3** four scoped MCP servers over stdio (ScreenCoach, SysOp, WebPilot, FileClerk), approval broker (fails closed), screenshots returned inline (no `Read` tool needed).
4. **Phase 4** local intent router (English/Urdu/Roman Urdu, zero AI), persona router, `claude -p` runner (stdin prompt, `--tools ""`, `--strict-mcp-config`, `--permission-mode dontAsk`,
   short `--system-prompt`), session reset every 5 turns, faster-whisper STT, edge-tts voice, hotkey + openwakeword engines, relay client, tray app.
5. **Phase 5** FastAPI relay (token in first WS message, constant-time compare, per-IP lockout, whitelisted message types, size/rate limits, approvals persisted + expiring, strict CSP),
   PWA, Docker/Caddy. **Shared-VPS mode**: relay-only on `127.0.0.1:8000` by default, Caddy behind `--profile caddy`, optional proxy-network override.
6. **Phone app v1** ChatGPT-style UI shared by web + Android; Capacitor Android wrapper; CI builds a signed sideload APK and publishes it to the rolling release `nyro-android-latest`.
7. **Later sessions (details in `HANDOVER_V2.md`)**: first real Windows run + fixes; phone voice (record on phone, laptop Whisper transcribes); instant open-site/app and close-tab commands;
   assignment PDF to Word; guarded mouse/keyboard control; Dynamic Island pill; file manager (organise Downloads/Desktop with undo, desktop icon arranger, search index); coder mode
   (writes files, opens IDE); interruptible voice (hotkey, spoken "stop", barge-in); act-by-default routing; mobile UI redesign (dark-first glass UI) + `scripts/mock_host.py`.

## 5. Current state (see `HANDOVER_V2.md` section 1 for the authoritative table)
- **Works, confirmed live by the user on Windows:** relay + host + app window + tray + Ctrl+Alt+N, instant commands, clean voice replies, Dynamic Island, file organise/undo, desktop icon arrange/restore, search.
- **Built but not confirmed live:** phone voice on a real phone, mouse/keyboard control end to end, voice barge-in with a real mic, the redesigned UI **inside the APK**, the phone app over a real HTTPS address.
- **Not built:** "Hey Nyro" model (needs training: `docs/WAKEWORD.md`), Play Store signing, a stop button for a running request, QR pairing, multi-user, a permanent public address (the Cloudflare quick tunnel is temporary).
- Tests: 233 Python passed / 15 skipped (browser e2e needs Playwright), 13 JS tests. (The browser E2E I wrote earlier used the old UI's element ids; the UI was redesigned since, so check it still passes.)

## 6. Key design decisions and why (don't undo these by accident)
| Decision | Reason |
|---|---|
| No `--bare` for `claude -p` | It skips keychain/OAuth reads, so it fails on a Pro login (API key only) |
| `--tools ""` + per-persona MCP tools + `--permission-mode dontAsk` | The model has no Bash/Read/Write at all; tested against a "run shell commands" prompt: refused |
| Prompt via **stdin**, not argv | `--allowedTools` is variadic and would swallow a positional prompt; also avoids quoting issues |
| Short custom `--system-prompt` per persona | The default Claude Code prompt is large; cuts tokens per request |
| Simple commands handled locally | Zero AI requests; works after the 400 cap |
| Refund the budget when the CLI fails before producing output | Failed calls must not burn the user's daily cap |
| One plan per task (multi-step guide in a single call; click-to-advance runs without extra AI calls) | Request budget; `recapture_after` re-plans only when the layout changes |
| No PyInstaller `.exe` (so far) | MCP servers are launched as `python -m ...`; in a frozen exe `sys.executable` is the app itself. Fixable with a multi-mode entry point |
| Relay SQLite calls in `asyncio.to_thread`; single uvicorn worker | Don't block the loop; hub keeps live sockets in memory |
| Strict CSP on the relay, no inline script/style, DOM via `textContent` | Relayed text can never inject markup; E2E proves the page runs under it |
| Android app: https/wss only, no cleartext, `allowBackup=false` | Token stays on the phone, no downgrade |

## 7. Pitfalls already hit (save yourself the time)
- Starlette `TestClient` gives each WebSocket its own event loop, so multi-socket relay tests hang. Use a **real uvicorn server + real WebSocket clients** (see `tests/test_relay.py`).
- Chromium has its own `window.SpeechRecognition`; E2E must stub **both** `SpeechRecognition` and `webkitSpeechRecognition`.
- `QColor(int)` drops alpha; use `QColor.fromRgba` when reading image pixels in tests.
- `android-actions/setup-android@v3` failed on GitHub runners; the Ubuntu runner already has the SDK (workflow just accepts licenses).
- Event envelope bug: orchestrator events carry their own `type`; wrap as `{"type":"event","event":<type>,...}` or the relay drops them.
- `node --test <dir>` doesn't work on Node 22; pass the file or a glob.
- Windows-side lessons are in `HANDOVER_V2.md` section 7 (pycaw API, `claude.cmd` shim, TTS format, hotkey needs a real desktop session, 260-char paths, PowerShell policy).

## 8. Open items (suggested order)
1. **Verify the redesigned UI inside a fresh APK** and on a real phone: install the latest `nyro.apk`, pair, check phone voice (mic permission, Urdu).
2. **Check the browser E2E** (`tests/e2e/pwa_e2e.js`) against the redesigned UI and update its selectors if needed; it should run in CI too.
3. **Stable address:** replace the Cloudflare quick tunnel with the VPS route. Needs: subdomain, and **which reverse proxy QuickBites uses** (ask the user; run `docker ps`).
4. **Windows installer** (unanswered question to the user): one-click `NyroSetup.exe` built by GitHub on `windows-latest`. Requires a multi-mode entry point so the exe can also launch the MCP servers;
   expect SmartScreen "unknown publisher". The user has not said yes.
5. **Wake word:** finish training "Hey Nyro" (`docs/WAKEWORD.md`), drop `models/hey_nyro.onnx`, add a start-at-login shortcut for `start_nyro.bat`.
6. Stop button for a running request; QR pairing; per-folder organiser rules (`organizer.extra_rules`); tune `bargein.py` thresholds after real-mic testing.
7. A local APK build script for Windows was **started and interrupted by the user**; nothing was written. Ask before adding it. (Needs Node 20+, JDK 21, Android SDK; `cd mobile && npm ci && npm run sync && cd android && gradlew assembleRelease`.)

## 9. Commands cheat sheet
```bash
# tests (Linux/sandbox or Windows)
python -m pytest tests -q                         # or: python -m unittest discover -s tests -t .
node --test tests/js/lib.test.js
NODE_PATH=$(npm root -g) python -m unittest tests.test_pwa_e2e     # real-browser E2E (needs Playwright)

# run locally on Windows (user's setup): C:\nyro\start_nyro.bat   (relay + host + app window; token in C:\nyro\.token)
# relay only:  NYRO_PAIR_TOKEN=<24+ chars> NYRO_DB=./relay.sqlite3 python -m uvicorn vps.relay:app --port 8000
# Android project:  cd mobile && npm ci && npm run sync    (CI then runs ./gradlew assembleRelease)
# CI / releases:    gh api repos/dexreckon/nyro_/actions/runs ; APK at releases/download/nyro-android-latest/nyro.apk
```

## 10. Where things are
| Path | What |
|---|---|
| `host/` | Windows program: `app.py`, `orchestrator.py`, `intent.py` (router), `firewall.py`, `budget.py`, `personas.py`, `claude_runner.py`, `voice/`, `overlay/`, `mcp_servers/` |
| `vps/` | `relay.py`, `Dockerfile`, `Caddyfile`, `requirements.txt` |
| `pwa/` | Chat UI used by web and APK (`app.js`, `nyro-lib.js`, `nyro-md.js`, `nyro-speech.js`, `style.css`, `sw.js`) |
| `mobile/` | Capacitor Android project + `scripts/build-web.mjs`, `scripts/brand_android.py` |
| `docs/` | `SHARED_VPS.md`, `WAKEWORD.md` |
| `scripts/` | `install_host.ps1`, `demo_overlay.py`, `mock_host.py` |
| Root | `README.md`, `HANDOVER.md` (v1 start guide), `HANDOVER_V2.md` (everything after first Windows run), `nyro_config.json`, `start_nyro.bat` |

Outside the repo on the user's PC (never commit): `C:\nyro\.token`, `C:\nyro\nyro_config.local.json`, `C:\nyro\nyro_data\`, `C:\nyro\tools\`, `C:\nyro_push` (clone used for pushing), `C:\nyro_showcase`.

## 11. Verified vs. inferred in this file
Verified by me directly this session: Phases 1 to 6 contents and tests, the APK CI pipeline, the shared-VPS compose modes, the real `claude -p` + MCP chain, repo state at `9a3c9cb`, CI green.
Taken from `HANDOVER_V2.md` (written in other sessions; I did not witness the Windows runs): everything in section 4 item 7 and the "confirmed live" claims in section 5.
