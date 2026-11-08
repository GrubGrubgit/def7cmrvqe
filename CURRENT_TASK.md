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

## Update 2026-11-07 (user note: bank-switching + indirect jumps)

User relayed the Google-AI suggestion: for multi-bank titles, static
control-flow discovery breaks on JMP ($xxxx) tables + dynamic bank swaps;
fix = log runtime traces (PC + active PRG bank) with a headless C emulator
core compiled in Termux, then feed exact targets/bank states to the lifter.
Adopted. Plan: (1) full da65 disassembly + byte-identical rebuild proves
the static side; (2) survey indirect jumps + MMC1 switch sites by count;
(3) minimal headless 6502+MMC1 tracer in C (own code, PPU stub) to log
PC+bank traces through init and gameplay; (4) lifter consumes traces for
jump tables + bank states. Porting QuickNES/Mesen is the fallback, not
the default -- own 200-line tracer is cheaper and fully understood.

Mapper correction: the AI said Mapper 69, but that is the JAPANESE board
(Meta Fight = Sunsoft FME-7). Measured on-device: USA and Europe dumps
are BOTH mapper 1 (MMC1), PRG 8x16KB + CHR 16x8KB. Verified: EU and USA
share byte-identical CHR; PRG differs (localization). So this project
targets MMC1 banking (16KB swap at $8000, last bank fixed at $C000).

## Update 2026-11-07 (static side COMPLETE -- full ROM parity)

Reproducible pipeline in disasm/tools/rebuild.sh (plain make runs it):
split -> harvest entries -> recursive descent -> da65 -> ca65 -> ld65 ->
per-bank cmp -> full ROM cmp. Result: ALL 8 PRG banks + full 262160B ROM
rebuild byte-identical (ROM-PARITY-OK, verified from clean checkout state
by rebuild.sh). Coverage: prg7 74.6, prg4 44.7, prg6 47.7, prg5 7.6,
prg0 1.6, prg1-3 under 1 percent. 126 fixed-bank call targets confirmed
from switchable banks, fed back as bank7 entries.

Tooling lessons recorded in disasm/README.md: da65 V2.18 silently drops
info SEGMENTs whose START differs from the load address (always pass
--start-addr to match); da65 emits the last word of an end-of-segment
WordTable as two bytes (parity-safe); grep on device lacks BRE
alternation with backslash-pipe (use -E); page_eval JS layer eats dollar
and backslash sequences (write device files via quoted heredocs only,
never printf with escapes).

Survey: 0 JMP-indirect + 10 MMC1-area writes in all decoded code (the 10
are two 5x CHR serial sequences at $9FFF/$BFFF). Everything else hides in
unreached regions. Next: build the headless tracer per recomp/TRACER.md,
feed traces back as entries, grow coverage. Tracer scaffold not started.
