# Blaster Master (NES) static recompilation

Goal: statically recompile Blaster Master (USA, NES) into portable higher-level code, then play it through on device with a custom frontend.

Working environment: on-device Termux ONLY, via the Bridge Console bridge. The perchance generator exists solely as the bridge to the device — its workspace (main.pjs / index.html / src) is never touched.

Layout (AiAgent/def7cmrvqe/ — own working git repo for docs/task tracking):
- CURRENT_TASK.md — this file. CHANGELOG.md — newest entry on top.
- tools/guard.sh — run `sh tools/guard.sh` before any engine/frontend session (refuses when device free space is under 6GB).
- disasm/ — INDEPENDENT git repo: 6502 disassembly of the game (da65-based).
- recomp/ — INDEPENDENT git repo: recompiled higher-level code (portable C).
- work/ — git-ignored scratch for the frontend build only (see work/README.md): the ROM plus frontend sources and small run artifacts. Nothing else belongs here.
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

## Next
Build the play-frontend, FFV-style: a headless emulator for the ROM plus a custom frontend, played on this phone with real game inputs — a full playthrough of the game. Reference pattern for the setup: AiAgent/ffvport/scratch/emu. House rules: keep work/ to the ROM plus frontend sources plus small artifacts; guard.sh preflight before every engine/frontend session; user approval for any single write over 100MB.
