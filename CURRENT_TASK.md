# Blaster Master (NES) static recompilation

Goal: statically recompile Blaster Master (USA, NES) into portable higher-level code, then play it through on device with a custom frontend.

Working environment: on-device Termux ONLY, via the Bridge Console bridge. The perchance generator exists solely as the bridge to the device — its workspace (main.pjs / index.html / src) is never touched.

Layout (AiAgent/def7cmrvqe/ — own working git repo for docs/task tracking):
- CURRENT_TASK.md — this file (working state). CHANGELOG.md — newest entry on top.
- SPEC.md — the authority (goal, architecture, module map, platform interface, budgets). PLAN.md — the build order (P0..P7, each with acceptance checks). SPEC wins on any conflict.
- tools/guard.sh — run `sh tools/guard.sh` before any engine/frontend session (refuses when device free space is under 6GB).
- disasm/ — INDEPENDENT git repo: 6502 disassembly of the game (da65-based).
- recomp/ — INDEPENDENT git repo: recompiled higher-level code (portable C).
- frontend/ — created in P1: own repo for the JavaScript frontend (`src/` systems per SPEC section 4, `platform/` adapter + build script). References `../recomp` relatively at build time; never copies engine sources in.
- work/ — git-ignored scratch for the frontend build only (see work/README.md): the ROM plus frontend run artifacts. Nothing else lives here.
- Identity is repo-local placeholder (AiAgent <aiagent@example.com>) in all three repos.

Source ROM (extracted from NES Fullset.zip in Downloads; zip itself untouched):
- file: work/roms-dev/blaster-master-usa.nes (from zip entry \u201cUSA/Blaster Master (USA).nes\u201d)
- size 262160B, md5 98c8be4cdd522586a31b993e2e224c39
- header 4e45531a081010080000000700000000: PRG 8x16KB=131072B, CHR 16x8KB=131072B
- mapper 1 (MMC1), mirror horiz (mapper-controlled), NES 2.0 header (F7=0x08)
- PRG sha1 0bc1a4345439acd29921afd4becaeb5683a42acb, CHR sha1 84c210e7e5167d7f6b1b57cbf16b9db0cff76dc8

Toolchain (device-wide Termrix apt): cc65 2.19-1 (da65/ca65/ld65 report V2.18), make, gcc, git 2.56.0, python3 3.14.8. Verified: da65 disassembles the MMC1 fixed bank; gcc builds the recomp hello scaffold.

## Status
- Static side complete: full disassembly, ca65/ld65 rebuild byte-identical to the 262160B ROM (reproducible via disasm/tools/rebuild.sh).
- Engine lifting complete: rounds committed in recomp/ (see its log).
- Recomp recovered 2026-11-11 and vendored into recomp/gen/ (commit bc23616): disasm rebuild ROM-PARITY-OK, 5-bank lift 1050/878/96/622/20 = 2666 groups (static completion: NMI LEB91 + IRQ EB97 lifted, traps 7, no traces), combined_enf.c 1.8MB gcc -O0 -Wall -Wextra clean from committed gen files, work/ 13M, guard 20GB free. (no git checkout ever held full C; work/ was ignored): disasm rebuild ROM-PARITY-OK, 5-bank lift 1050/878/96/622/20 = 2666 groups (static completion: NMI LEB91 + IRQ EB97 lifted, traps 7, no traces), combined_enf.c 1.8MB gcc -O0 -Wall -Wextra clean, work/ 13M, guard 20GB free.
- Frontend plan moved to independent repo frontend/ (own remote GrubGrubgit/bm-frontend, commit 436e516, pushed): SPEC (wasm + ROM pack + WebGL + WebAudio + unified input + shell, not an emulator) + PLAN L0-L7 bottom-up, L0 green (29a4722). L1 green (ad9b24f: loader + pack v1 + IDB + wipe, zero errors). L2 green (fb61cad, pushed, SPEC section 5 frozen). L3 green (66f10aa, pushed, SPEC section 6 + PLAN L3 frozen). L4 green (0da1f79, pushed, PLAN L4 frozen). L5 green (9bd4a66, pushed, PLAN L5 frozen). L6 green (bc758ca, pushed, PLAN L6 frozen). PWA packaging b440fc3 pushed 2026-11-12 (manifest + sw.js bm-v1 + original icons + install UI + test=pwa green; L6 desktop + phone green, save/reload 3000:54633a37 exact with SW active; zero SEVERE). Next: user reinstalls BM-Web.apk (b042aa7 isolation fix) from downloads, taps Clear and start app, uninstalls old APK first, reinstalls (d2110ae SW-purge), Clear and start app, sends PROBE (expect coi:true); then L7 (opening area to first dungeon entry, touch-only; no new systems).

## Next (PLAN.md order — a phase is DONE only when all its acceptance checks pass on the phone)
1. P0: toolchain + host spikes — wasm build check, canvas/audio/gamepad/touch hellos with numbers; record the build in SPEC section 3.
2. Then P1..P7 in order. Newest status here, newest CHANGELOG entry on top, commit per phase.

House rules: keep work/ to the ROM plus frontend run artifacts; guard.sh preflight before every engine/frontend session; user approval for any single write over 100MB; no silent background jobs (every run started and killed explicitly).

## 2026-11-13 — repos synced (all pushed)
- disasm 45d5626 (pushed +9: vec seeds 8BE2/9347/938B/9395/938E/8FC0/9FB7/9A8B/9BD8).
- recomp 114dbf8 (pushed +10: 9 vec-missing lifts, OFF+ENF regen, gcc -O0 clean).
- frontend f9d4e64 (pushed: musttail fix + sliding cross + WDPORT + dbg build).
- Next: L5 headless no-profile on free WDPORT, full regression, APK rebuild.

## 2026-11-13 — APK rebuilt with all fixes (frontend rebuilt+pushed)
- game.wasm rebuilt from current tree (musttail 1329+2510 sites, 0 leftover), APK 289KB verified (fresh wasm + new app.js/touch.js inside), copied to Downloads/BM-Web.apk.
- Next: user uninstalls old, installs new, opens (Chrome launcher), picks ROM, plays.

## 2026-11-13 - Suspension stepping replaces SAB model (frontend 376284f, pushed)
- host_frame is a WebAssembly.Suspending import now: exact C stack preserved across edges, no worker, no SharedArrayBuffer, no WebView isolation needed. Chrome-launcher fallback and COOP/COEP/CORP APK work are obsolete.
- Spin-yield attempt built then REJECTED (node differential proof: unwind loses NMI P-restore, consumed spin releases, caller frames; audio 5 events, video diverges edge 1).
- Exactness fixes: pad before resume, visible state is last consumed edge, pad log at consumption, spawn quiesce, L4 prime steady-state gaps. Golden b31cbf03 bit-exact (node-verified).
- Verified: L1/L2/L3(tap)/L4/L5/L6 headless green zero SEVERE (wd gate), node test_game K=600 green. SPEC section 5 rewritten to suspension model.
- Next: MainActivity revert to in-app WebView, APK rebuild to Downloads, user single-window playtest, then L7.
## 2026-11-13 - Single-window APK in Downloads (frontend 9e9d305, pushed)
- MainActivity reverted to in-app WebView only. APK rebuilt signed 285KB, dex and assets verified, copied to Downloads/BM-Web.apk.
- Next (fe1383a in Downloads): user uninstalls old APK, installs fresh 289KB, picks ROM in-app, retests: player sprite visible, camera position/scroll, music glitches, SFX steal/restore, reset resets music; then L7 human playthrough.

## 2026-11-13 - Differential done, APK ready (frontend 7caa687)
- jsnes verdict above: world state exact (vram/scroll/bg-pal/OAM-title), entities butterfly-diverge (not a bug), screenshots prove playability to 7999.
- wasm 3618545B clean (93acd6b, no instrumentation), L5+L6 re-greened, APK 289315B rebuilt+signed in Downloads, committed+pushed.
- Next: user reinstalls, playtests touch-only, then L7.

## 2026-11-13 - Overscan shipped, shooting checked (frontend 614f01c)
- View 240x224 CRT crop (present layer only); L3/L5/L6 green; APK 289315B in Downloads, pushed.
- Fire-run differential: scroll +-8px phase only; no sprite-0/overflow reads in disasm. Old 2x-speed build is the likely cause of user deaths/camera; needs retest on new build.

## 2026-11-13 - Cordova APK primary (frontend bb665c4 pushed, user order)
- User forgot: their other project (dungeon-of-the-ancients, tools/packaging/cordova-build.sh + cordova-config.xml, cordova-android 15.1.0) built clean. Ported the same pattern to frontend/tools/packaging/ (make-www.py + cordova-config.xml + cordova-build.sh + README). Build needed zero patching: 2m45s, 50 tasks, APK 8204026B sha 8f7fabea, badging/badging/apksigner/www-hash all verified, in Downloads as BM-Web-cordova-debug.apk. Engine/wasm untouched (3618545B). MUST uninstall old BM-Web first (different debug key).
- Next: user installs Cordova APK, picks ROM in-app, touch-only playtest (shooting/camera, freeze+shell log, touch feel, gauge-hidden opinion), then L7.
