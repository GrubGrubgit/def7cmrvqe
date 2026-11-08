# Blaster Master (NES) static recompilation

Goal: statically recompile Blaster Master (USA, NES) into portable higher-level code.

Working environment: on-device Termux ONLY, via the Bridge Console bridge. The perchance generator exists solely as the bridge to the device — its workspace (main.pjs / index.html / src) is never touched.

Layout (AiAgent/def7cmrvqe/ — own working git repo for docs/task tracking):
- CURRENT_TASK.md — this file. CHANGELOG.md — newest entry on top.
- disasm/ — INDEPENDENT git repo: 6502 disassembly of the game (da65-based).
- recomp/ — INDEPENDENT git repo: recompiled higher-level code (portable C).
- work/roms-dev/blaster-master-usa.nes — device-local ROM copy, git-ignored, never committed.
- Top-level .gitignore ignores disasm/ + recomp/ (nested repos) plus ROMs/build outputs.
- Identity is repo-local placeholder (AiAgent <aiagent@example.com>) in all three repos.

Source ROM (extracted from NES Fullset.zip in Downloads; zip itself untouched):
- file: work/roms-dev/blaster-master-usa.nes (from zip entry \u201cUSA/Blaster Master (USA).nes\u201d)
- size 262160B, md5 98c8be4cdd522586a31b993e2e224c39
- header 4e45531a081010080000000700000000: PRG 8x16KB=131072B, CHR 16x8KB=131072B
- mapper 1 (MMC1), mirror horiz (mapper-controlled), NES 2.0 header (F7=0x08)
- PRG sha1 0bc1a4345439acd29921afd4becaeb5683a42acb, CHR sha1 84c210e7e5167d7f6b1b57cbf16b9db0cff76dc8

Toolchain (device-wide, Termrix apt): cc65 2.19-1 (da65/ca65/ld65 report V2.18), make, gcc, git 2.56.0, python3 3.14.8. Verified: da65 disassembles the MMC1 fixed bank; gcc builds the recomp hello scaffold.

Status 2026-11-07: step 1 DONE — folders created, ROM extracted + hashed, toolchain installed + smoke-tested, all three repos initialized with one commit each, trees clean.

Next:
1. User to show the Google-AI tooling suggestions; decide final disasm/recomp tooling against them.
2. disasm: bank split (8x PRG 16KB + CHR), da65 .info with vectors/labels, full disassembly, ca65/ld65 reassembly must be byte-identical to ROM PRG (and CHR via incbin).
3. recomp: define static-recomp architecture (6502->C per-bank translation vs hand-lifted engine + asset extraction), PPU/APU/runtime shim plan, byte-parity test harness.
