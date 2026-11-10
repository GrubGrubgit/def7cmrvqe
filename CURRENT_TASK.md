# Blaster Master (NES) static recompilation

Goal: statically recompile Blaster Master (USA, NES) into portable higher-level code.

Working environment: on-device Termux ONLY, via the Bridge Console bridge. The perchance generator exists solely as the bridge to the device — its workspace (main.pjs / index.html / src) is never touched.

Layout (AiAgent/def7cmrvqe/ — own working git repo for docs/task tracking):
- CURRENT_TASK.md — this file. CHANGELOG.md — newest entry on top.
- PLAYER_SPEC.md — closed-loop player harness build spec. This is the mandated testing method.
- tools/guard.sh — disk-guard preflight. Run `sh tools/guard.sh` before any engine/test session (refuses when /data free < 6GB).
- disasm/ — INDEPENDENT git repo: 6502 disassembly of the game (da65-based).
- recomp/ — INDEPENDENT git repo: recompiled higher-level code (portable C) + tools/trace/snap2png.py.
- work/ — git-ignored scratch. ONLY the kept set belongs here (see work/README.md): roms-dev/ (ROM), player/ (stepper frontend), poc/ (pipeline notes), boot_head.txt, chr.bin, ascii.py, scan_live.py, g4_loop19x.c, combined_g4h*.c + other lifter sources. Everything else is purged on sight.
- Top-level .gitignore ignores disasm/ + recomp/ (nested repos), ROMs/build outputs, and all banned treadmill artifact patterns (see file).
- Identity is repo-local placeholder (AiAgent <aiagent@example.com>) in all three repos.

Source ROM (extracted from NES Fullset.zip in Downloads; zip itself untouched):
- file: work/roms-dev/blaster-master-usa.nes (from zip entry \u201cUSA/Blaster Master (USA).nes\u201d)
- size 262160B, md5 98c8be4cdd522586a31b993e2e224c39
- header 4e45531a081010080000000700000000: PRG 8x16KB=131072B, CHR 16x8KB=131072B
- mapper 1 (MMC1), mirror horiz (mapper-controlled), NES 2.0 header (F7=0x08)
- PRG sha1 0bc1a4345439acd29921afd4becaeb5683a42acb, CHR sha1 84c210e7e5167d7f6b1b57cbf16b9db0cff76dc8

Toolchain (device-wide Termrix apt): cc65 2.19-1 (da65/ca65/ld65 report V2.18), make, gcc, git 2.56.0, python3 3.14.8. Verified: da65 disassembles the MMC1 fixed bank; gcc builds the recomp hello scaffold.

## Status: lifting DONE (2026-11-07..08)
- Static side COMPLETE: full disassembly, ca65/ld65 rebuild byte-identical to the 262160B ROM (ROM-PARITY-OK, reproducible via disasm/tools/rebuild.sh). Bank split 8x PRG + CHR, da65 .info with vectors/labels.
- Headless tracer + lifter rounds consumed runtime traces for jump tables / bank states; all rounds committed in recomp/ (see its log). Lifting is done — remaining work is PLAYING/VERIFYING via the stepper, not more lifting.
- Pre-purge detail (per-bank coverage, tooling lessons, survey results): git history of this file + CHANGELOG entries before 2026-11-10. Preserved as record, NOT as instructions.

## BANNED — the tape-streaming treadmill (permanent user order 2026-11-10)
What it was: chained "Live-letter" verification runs (AT..BX, +9000 parks/letter) with full per-iteration trace/parks dumps, cmp/scan verdict scripts, and "fallback kept" archives. It twice filled the phone (15GB->3GB, then to a storage crisis + forced restart). Its own sigscan had already proved the fixed left-probe policy cannot reach new rooms — the loop then ran the same policy 250k+ parks further anyway.
Purged 2026-11-10 by session0 (sibling session, user order): ~800MB deleted from work/ — ALL tape*.txt (incl. 80 tapeLive files), ALL edge/parks/trace/gTape/gSeg dumps (*.bin, *.bin.gz), ALL loop binaries, ALL mkLive/mktape/cmp/scan/an/probe/align/dumpedge/walk scripts, ALL logs/outputs, sb/ gallery, snapshot backup dirs, top-level phaseG.log. Kept: ROM, player/, poc/, boot_head.txt (86-line boot recipe), chr.bin, ascii.py, scan_live.py, engine + lifter sources. work/: 870M -> 63M.
NEVER AGAIN (no exceptions, no "just one more letter"):
- No mkLive/mktape/cmp6s/scan scripts. No tapeLive/edgeLive/parksLive/gLive files. No *.bin.gz trace archives. No per-letter Live runs. No blind batch loop that writes dumps per iteration. No "fallback kept" archives.
- Budgets (PLAYER_SPEC section 7, binding): work/player writes under 5MB, 6GB free minimum on device (tools/guard.sh enforces), no trace files ever, user approval for any single write over 100MB.
- If a future task seems to need bulk traces: STOP, re-read this section, use the stepper instead. Blind tapes + full-trace diffs prove the translation matches; they cannot learn to play.

## MANDATED METHOD — closed-loop stepper (the only approved testing)
- Engine base: work/g4_loop19x.c (tape cap 16384, -O1). Frontend: work/player/stepper — interactive closed-loop driver (per-park checkpoints, savestate slots, tiered observation, "No trace/log archives are ever written" — see player/stepper.c header).
- Build: `cd work/player && gcc -O1 -o stepper stepper.c` (needs ../combined_g4h.c + liftfix_inc.c + md5lib.h; exact recipe also in work/README.md).
- Boot: `boot ../boot_head.txt PARKS` (86-line recipe: Start 0-315, release, then inputs). Obs text: `ascii`/`state` (via ../ascii.py, ../scan_live.py). Pixels: recomp/tools/trace/snap2png.py (needs ../chr.bin). Protocol: one command per line on player/cmd.fifo; results in player/result.json.
- Reference: poc/PIPELINE.md (verified PoC notes + render proof) + PLAYER_SPEC.md sections 3-5 (build) + acceptance A1-A5 and missions M1-M3.
- Preflight every session: `sh tools/guard.sh`. If it refuses, free space first — never bypass.

## Next
Continue PLAYER_SPEC acceptance (A1-A5) then missions (M1-M3), then new-room-first play toward the dungeon WITH control. Log one JSONL line per segment. Obey the budgets above.
