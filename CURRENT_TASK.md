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
## Update 2026-11-07 (tracer BUILT + first feed -- parity holds)
Tracer at recomp/tools/trace/trace.c (gcc -O2 -Wall -Wextra, one benign
vram warning): own minimal 6502 (documented + full undoc ALU incl ISB FF
hit in real init code), MMC1 (shift reg, PRG mode, bank switch + reset),
PPU stub (2002 vblank/sprite0 on cycle counter, NMI at vblank edge when
2000.7 set, 4014 DMA, 2KB VRAM stub), APU/controller stubs, scripted
input tape (FRAME MASK-hex lines), watchpoints (-w), edge-log mode -e (8B
records type/src/dst/bank/frame, ~60x smaller than full 3B/insn log),
shadow-stack RTS/RTI mismatch detection, STALL + UNDOC halt reporting.
CRITICAL BUG fixed: JSR pushes PC-1 (hw pushes PC+2, RTS adds 1); before,
every return landed one byte too far. tracecheck.py validates with the hw
convention: only legit manual-RTS trampolines. 600f no-input run: 5.8M
insns, 596 NMIs, 17882 MMC writes, ends in real code (EC70), no
HALT/STALL/BRK-slide. Start at frame 300 verified: 25 new JSR/JMP targets
post-320 incl live JSR BFE8 from DEF5 while bank5 mapped (proves BFE8 is
bank5 code; dropped from bank0). ATTRIBUTION BUG fixed: log bank byte is
ALWAYS prg_bank; earlier code wrote 7 whenever src >= C000, misattributing
8xxx targets to bank7. 06A9 RAM trampoline proven never-written
(full-RAM watch) -- fallout of the JSR bug, closed. tracefeed.py feeds
full and/or edge logs (auto-detect by record size), attributes Cxxx to
bank7 and 8xxx to the mapped bank, collects JMP-ind resolutions +
jump-table sites + mismatched-RTS returns, writes per-bank .tentries.
rebuild.sh consumes tentries (bank loop + bank7 union incl fixed refs).
Merged feed (trace0+edge0+trace1): 24 new entries (bank5: 8013 821D BFE5
BFE8 BFF1; bank7: 19). Parity holds everywhere; bank7 75.7 pct, bank5
8.3 pct. Da65 quirks banked in README: undoc opcodes emit as .byte
(parity-safe but listing lies); analyzer LEN extended (abx RMW xF, idy xB
exc RRA 73). Next: long edge-mode playthrough (tape2, about 36000f),
feed, rebuild, grow coverage toward dungeon entry; then recompiled-C
lifter per TRACER.md.
## Update 2026-11-08 (10-min playthrough feed2 + edge-src fix)
tape2.txt: 208-entry blind playthrough (Start@300, 4s B+dir holds cycling
R/D/L/U, A on odd blocks, Start taps every 5th block; 36000f). Fixed tracer:
346,225,922 insns, 35,948 NMIs, 2.4M MMC writes, final EC6F. Feed of all 4
logs: 56 new entries (bank5:8 bank6:11 bank6:37); bank6 47.7->50.1 pct
(+382B); bank5/bank7 labels only (new entries inside known runs). Parity
holds everywhere + ROM. Bank mapping census: gameplay maps 0/2/3/4/5/6;
bank3 switches 16k times but only for data reads (its $8xxx code entered via
already-known JMPs -- 0 new entries; no JSR-into-8xxx with b=3... actually
440k JSRs with b=3 all target fixed bank). BUGFIX: edge src for
JSR/JMP/JMP-ind was insn+1 (opcode fetch advanced PC); now PC-1 = true insn
addr; old logs regenerated. Consequence found by the fix: the single
indirect site is NOT a ROM table but fixed-bank JMP (007A) at C9D2 -- a
zero-page RAM vector dispatching (bank6 mapped) to 6 routines
(8124/8127/815C/815F/92DB/92DE from ~fr1501). tracefeed now reports
RAM@addr sites and attributes ROM-table sites by mapped bank. Commits:
recomp@cd3e26d, disasm@0b03bc9. Next: tapes toward dungeon entry / other
game states to light banks 0-3; then recompiled-C lifter.
## Update 2026-11-08 (exploration tapes + clean-attribution refeed)
Four new blind tapes (A wide-wander 180f, B slow-sweep 360f, C straight
3000f legs, D twitchy 60f; all Start@300): C hit new territory -- 29
distinct RAM-vector targets (9770-B2EF range) vs 6-15 in others. Still no
bank1 anywhere (all runs map only 0/2/3/4/5/6): dungeon/side mode unreached.
Feed of 8 logs: bank6 50.1->56.3 pct (+1018B). TAINT FOUND + FIXED: old
full logs trace0/trace1 carried fake bank byte 7 (98 pct of records, from
pre-fix tracer) -- their $8xxx targets all misfiled to new[7] (ignored by
analyze, so missed seeds not wrong decode). Regenerated both with fixed
tracer (identical insn counts: 5815190 / 11612116 -- deterministic). Added
to tracefeed: covered-range exclusion (seeds inside current Code ranges no
longer reported) + b==7 $8xxx translation (+0x4000 into bank7-load space;
dead in practice, prg_bank never 7). PROOF: deleted all tentries, rebuilt
static-only (bank5 7.6 / bank6 47.7 / bank7 74.6), re-fed clean logs only:
104 true seeds restore bank5 8.3 / bank6 56.3 / bank7 75.8 EXACTLY. Chain is
provably clean. Commits: disasm@0bbd69b. Next: reach dungeon (bank1) --
needs directed navigation (blind wandering maps only overworld banks);
consider PPU-frame or RAM-position feedback; then recompiled-C lifter.
## Update 2026-11-08 (pad fix verified + DUNGEON REACHED)
Pad bug fixed (separate shift registers per port) + committed (recomp@3b2f5c7
with PPU regs/CHR/snapshot-footer + snap2png renderer + TRACER.md lessons).
Eyes confirm: Start@500 begins game, tank drives, scroll live, every frame
differs. Old logs dropped as stale (inputs meant different buttons); swept
work/ of stale bins. Regenerated trace0/trace1 with fixed tracer (identical
insn counts: deterministic) + rebuilt static baseline, re-fed clean: 11 true
seeds (bank5 8.3, bank6 49.1). NEW wander tape3 (Start@500, B-movement,
A-blocks, Up taps, Start taps; 230 entries/35785f): 10-min edge run (345M
insns, 11.2M edges, 89MB) maps bank1 first time (10k switches from fr4163).
Analysis: ZERO control edges originate in bank1 window (169k b=1 edges all
from fixed bank) => bank1 is DATA for the dungeon. Rendered frames prove
side-view dungeon gameplay (transition fr4100-4800, settled rooms after).
Feed: 209 new (bank4:85 bank6:97 bank7:27); bank4 44.7->51.7pct, bank6
49.1->55.5, bank7 74.6->76.1; 72 RAM-vector targets; parity holds + ROM.
Commits: disasm@f660a4d. Old edgeA-D bins deleted (will re-run equivalents
with working pad). Next: more dungeon rooms/runs for banks 0/2/3 + deeper
dungeon code; then recompiled-C lifter.
## Update 2026-11-08 (3-run dungeon feed + tentries fix)
tape4/5/6 (Start@500 variants, working pad): all reach dungeon (bank1 maps
in each; 88-89 RAM-vector targets each). Feed of trace0/1+edge3/4/5/6 exposed
a tracefeed bug: tentries files were OVERWRITTEN per feed (only fresh), so
edge3-only seeds were LOST (bank4/6/7 coverage REGRESSED). Fixed: union with
existing file (accumulate). Re-feed recovered everything and more: bank4
51.7->52.5pct, bank6 55.5->60.9 (+885B), bank7 76.1->76.2; 229 fresh;
parity holds + ROM. Lesson: feed outputs must be cumulative; covered-exclusion
only governs reporting, never storage. Commits: disasm (this).
## Update 2026-11-08 (pause + game-over states, color renderer)
Pause (Start during gameplay: new screen state, +3 bank6) and game-over
paths covered: death run (enter dungeon, stand still) died 6x back to
title; feed +20 (bank6:19 bank7:1) => bank6 60.9->63.2pct. Parity holds.
Renderer upgraded to color (embedded NES palette) + CHR-bank aware (tracer
now logs chr0/chr1/mmc_ctrl in snapshot footer; verified Area 1 in full
color, correct tiles). Fixed a self-inflicted PNG bug (dropped chunk data).
snap2png.py synced to recomp (17bf3c3). Commits: disasm (this).
## Update 2026-11-08 (edge7-9 feed + lifter prototype DONE)
Background runs finished (ALLDONE): edge7/8/9 edge-mode 36000f tapes.
Feed of the 3 logs: 5 new entries (bank6:4 bank7:1) + new RAM-vector
targets 89E8/8A12/8A1D/8A20; rebuild merges small gaps (8867-8A2D,
9C1F-9D0B, A7CE-A86C), parity holds + ROM. Coverage steady: bank6
63.2pct, bank7 76.2pct, bank4 52.5pct. Commits: disasm@9c3312f.
Lifter prototype COMPLETE: lift.py fixed for label+insn on one line
(da65 emits LE914 with code on same line) + wrap-safe inx/dex/and;
runtime.h CPU state + split-port pad MMIO; fixtures/input_snip.s is the
real bank7 input-strobe routine LE914; make test lifts + runs 9 pad
vectors, ALL PASS (Left gives F7=F8=02). Cross-checked vs tracer -w F7
on sL tape: same 02 written from E929 under Left. Found + fixed tracer
-w CLI footgun (single -w LO ate tape path as HI; now HI needs full hex
parse). Docs: TRACER.md -w lesson, tools/lift/LIFTER.md arch sketch.
Commits: recomp@237ce7b. Next: wider op coverage + parity harness;
more dungeon rooms/runs for banks 0/2/3/5.
## Update 2026-11-08 (lifter round 2 DONE)
lift.py v2: multi-entry files with forward decls, Lxxxx operands,
(zp),y with page-wrap, indexed lda/sta, lda/ora imm, iny, inc zp,
branch family emission; runtime.h include guard. Fixture misc_snip.s
(real LE895/LE89F/LE996); make test 13/13 PASS incl. E996 indirect
both paths. Census over all 9 edge logs: banks 0-3 NEVER execute
(0 xsrc edges everywhere; they map for data reads only) => data banks.
bank5 8.3pct holds a hot loop (779k-959k xsrc, fully covered).
Commits: recomp@4af8d30. Next: jsr-as-call (LE8A9-head target), then
parity harness; dungeon boss/new-mode hunting for any bank0-3 code.
## Update 2026-11-08 (lifter round 3 DONE)
jsr-as-C-call + 6502 stack (stk+S in runtime.h): pha/pla, sec, sbc-imm
with full N/Z/C/V, label-target jsr (same-file fwd decls, cross-file
via TU order, numeric targets fail fast). Fixture jsr_snip.s: real
E974 countdown loop through jsr-E996 + jsr-LE9A2 (PPU write dropped).
make test 14/14 PASS with exact-flags check (A=0 P=0x27 S balanced).
Commits: recomp@40bab61. Next: parity harness, whole-function lift.
## Update 2026-11-08 (op survey for whole-bank lift)
Decoded-op census per bank (prg7: 5764 ops) sets round-4 order:
transfers, shifts, adc/eor/clc, compares, bit/branches, ldy/sty,
jmp-goto (indirect stays trace-fed). Commits: recomp@d3de744.
Next: round 4 group-by-group with fixtures; then whole-function lift
across info Code ranges + parity harness vs tracer watches.
## Update 2026-11-08 (lifter round 4 group 1 DONE)
Transfers (tax/txa/tay/tya/tsx/txs/dey/dec-mem) + eor-imm + asl/lsr-a;
runtime RD serves real PRG bytes (fixed + switchable window). Fixtures
LC7C7 + CA14 (ROM tables). make test 17/17 PASS. Commits: recomp@0d21c5c.
Next: shifts-mem/ror + adc + ldy/sty + cpx/cpy group.
## Update 2026-11-08 (lifter round 4 group 2 DONE)
Arithmetic + mem shifts + bit: clc/adc/sbc/cmp mem, ror/asl/lsr mem,
bit. Fixtures D136 + D151/D161 + full 73-line D02D divide. py65 oracle
(pip-installed, runs real ROM bytes) caught ADC-V bug + fallthrough
break; both fixed (tail-call rule). make test 21/21 PASS, py65-agreeing.
Commits: recomp@9cf5581. Next: ldy/sty/cpx/cpy + jmp-goto, then
whole-function lift + parity harness.
## Update 2026-11-08 (lifter round 4 group 3 DONE)
ldy/sty/cpx/cpy/jmp + complete control rules (fall-through tail-call,
branch/jmp-to-entry call+return, self top-labels, unref labels skipped).
Fixtures D7C0/D7CF/D804+D81C/LE2AB. make test 28/28 PASS, oracle-clean.
Commits: recomp@3b0e507. Next: whole-function lift + parity harness.
## Update 2026-11-08 (whole-bank liftability survey DONE)
py65 linear-sweep of all 130 bank7 Code ranges (6268 insns): 122 lift
today, 8 blocked and categorized (data-with-label x3, RAM-call stub,
cross-bank calls to bank5, RAM-vector switch with known targets,
RTI/BRK stubs, CLD added). Whole-bank path is clear. Commits:
recomp@0ab6880. Next: whole-function lift (bank-switch calls, vector
switch, stubs) + parity harness.
## Update 2026-11-08 (whole-bank bank7 TU milestone DONE)
gen_bank.py slices bank7 .s into Code groups, lifts one 910-function TU
(9673 lines) incl. 10 loud trap stubs for excluded refs. Compiles RC=0
zero warnings, 517KB object. New ops: bvs/bvc, rol/ror-a, mem logic,
+/- addr exprs, entry_/bare-hex operands. 28/28 still pass. Excluded:
data x3, RAM-vector site, RAM-call, system, cross-bank region (each has
a next step). Commits: recomp@591d0dc. Next: bank-switch calls, vector
switch with trace targets, stub bodies, parity harness, banks 6/4.
## Update 2026-11-08 (RAM-vector switch DONE)
jmp (L007A) at bank7 C9D3 lifts to b7_vec_007A() switch (6th lift argv:
spec file lines VECADDR BANK TGT...). Edge census: 1 site, 735770
hits, 112 distinct targets bank6 (76) + bank4 (36), no overlap.
gen_bank.py forwards VEC:path; TU regen with 7 excludes (C9D2-C9D4 kept):
912 fns, 10045 lines, 9 stubs, RC=0 zero warnings. make test 28/28 +
4/4 vec (same-bank probe executes; unknown + cross-bank trap).
## Update 2026-11-08 (cross-bank calls + MMC runtime DONE)
Tagged spec args (VEC:/XBANK:). xbank_b5.txt maps LBFE5/8/F1 to bank5.
runtime.h WR emulates MMC1 (shift/commit, reg3 selects swbank, bit7 reset).
gen_bank col-0 := alias fix (LDFFF, LBFE5/8/F1 aliases no longer groups).
Bank7 TU regen 6 excludes: 949 fns, 10364 lines, 7 stubs, RC=0 clean.
make test 28/28 + 8/8 (xbank trap + 3 MMC). Commits: recomp@d633ff6.
Next: stub bodies (RTI/BRK/RAM-call), minimal entries, parity harness, banks 6/4.
## Update 2026-11-08 (bank7 complete except data/dead/traps)
RTI/BRK verdict: dead vectors + data table stay excluded. LC3AA live via
jsr L0000 RAM alias (no new lift code; trap stub). TU 5 excludes: 950 fns,
10384 lines, 7 stubs, RC=0. make test 28/28 + 9/9. Commits: recomp@44a9312.
Next: minimal entries, parity harness, banks 6/4, stub bodies only if reached.
## Update 2026-11-08 (whole-bank bank6 DONE)
Bank-prefix parameterized (bank7 regen identical). xbank TARGET by address
(77 refs to bank7). gen data-drop (bank7 regen identical). Bank6 survey all
clean; TU 0 excludes: 875 fns, RC=0, 0 b6 stubs. make test 30/30 + 9/9.
Commits: recomp@063fe20. Next: bank5, combined-TU link, parity harness, bank4.
## Update 2026-11-08 (whole-bank bank5 DONE)
Music engine + JAM-guarded data (0 execs in 17.4M insns) excluded x4. BFE5/8/F1
trampolines; xbank TARGETs; bank7 regen calls b5_entry_* (RC=0). Bank5 TU:
91 fns, RC=0, 0 b5 stubs. make test 32/32 + 9/9. Commits: recomp@2071bd4.
Next: combined-TU link, parity harness, bank4.
## Update 2026-11-08 (combined-TU link + parity sweep DONE)
ADDARMAP auto-resolution + PROV trap-skip replace xbank specs (retired,
fail-fast): lift resolves label-form cross-bank refs by address (unique or
assert), vec targets use real kept names (bank4 falls back to L-form traps),
C labels are bank-namespaced. Committed: gen_addr.py, ADDRMAP.txt (1916),
PROV_ALL.txt, fixtures/addrmap_mini.txt; deleted xbank_*.txt + xbank_mini.
make test 32/32 + 9/9 with zero test-main changes. Combined TU work/combined.c
(7t+6+5 prov-flavored, 1962 fns) compiles RC=0 with zero warnings under
plain -Wall -Wextra. Closure analysis: 33/76 bank6 vec targets trap-free.
Parity sweep work/parity.py: 33/33 agree with py65 on real ROM bytes (regs +
RAM exact modulo guarded stack-residue mask; oracle logs $01xx reads + MMC).
Model bug found by the sweep and fixed: stk[] was split from ram[] (broke
bank7 absolute stack-page traffic like LCACA); now #define stk (ram + 0x100).
Remaining gap G1 (jsr leaves no residue) is mask-guarded, not assumed.
Next: bank4 whole-bank lift (extend gen_addr inputs, regen maps + TUs), then
wider parity (tracer-snapshot inits, game-loop routines), then stub bodies only
if reached.
## Update 2026-11-08 (whole-bank bank4 TU + parity sweep DONE)
Bank4 survey: 102 ranges / 4224 insns, single exclude 80C9-80DE (proven
DATA: 0 execs over 82M+ edge recs + 17.4M full-trace insns). New lift
features: PLP+PHP py65-exact (bits forced stk[S]|0x30), jsr S-move
(S-=2/+2 around every C call), JMPTAB slot map (C015/C024/C0C0 ->
D37D/D324/D7B6, each verified JMP-to-kept; gen_bank forwards JMPTAB:).
Census: only those 3 C-window refs lack bank7 kept names; all 76 stubs
C-window (no SW-window hazard). Fixture fixtures/b4_snip.s (real B1F9
php/plp block, 2 oracle-locked tests); xbank fixture renamed addrmap.
make test 34/34 + 9/9. Regen byte-reproduced from committed sources
(gen_bank rerun -> snip + C identical). Maps 1916->2529; all 4 TUs
RC=0 (613 kept groups); combined -Wall -Wextra zero warnings; traps
down to 6 (b7_L0000/LCE02/LCEB1/LEB91 honest + deferred b6_L9B98/L9BDB
vec-into-gap, 625 cold hits). Closure: bank6 33/41, bank4 28/10
(path-insensitive; analysis pitfall documented in LIFTER.md -- trap
regex must use a capture group, else a bogus 'void' trap yields 38).
Open targets confirmed live: 9B67/970F trap-hit b7_LCEB1 at runtime.
Sweep (shadow-stack oracle, current build): bank6 33/33 PASS re-verified
(3 exact + 30 masked, max 10 residue, 0 MMC). Bank4 28: 26 PASS
(7 exact + 19 masked-sound, max 4, 0 MMC) + 2 zero-state artifacts of
one crash family, both proven in hardware semantics, both SKIP: 9A8E
(cap, depth 1 -- unbalanced return wanders into BRK vector, spins in
EB97 handler) and 8FC3 (gap G2 -- entry_9007 with $46==0 does pla/pla
eating the live 8FD3 return, rts pulls outer frame; zero-state pulls
$0000 -> PC=$0001 -> BRK; lifter clean-returns to 8FD4 instead).
G2 (new, gameplay-relevant, deferred): pla-n-plus-rts stack-unwind
abort is not modeled; needs explicit return-stack/longjmp design.
Commits: recomp@a023633. Next: wider parity
(tracer-snapshot inits, game-loop routines), boss/dungeon-mode hunting
for bank0-3 code, stub bodies only if reached.
## Update 2026-11-08 (snapshot-init parity + D7A0-class disassembly fix DONE)
Snapshot harness (work/smoke_snap.c + oracle_snap.py + sweep_snap.py, footer v2): 73 tracer snapshots (4160B: RAM+VRAM+64B footer, bytes 38..47 = PC lo/hi A X Y S P prg_bank frame lo/hi; trace.c wipe-index bug 35->38 fixed so CHR banks + mmc_ctrl survive, snap2png unaffected). Snapshot bank dist {0:4, 3:45, 6:12, 2:2, 4:10}; all snapshot PCs in fixed-bank scheduler loop with live regs and stacks.
D7A0-class bug (found via snapshot FAIL cluster, proven by C-side stderr + oracle traces): da65 ByteTable gaps INSIDE live code (D7A9-D7B5, D795-D797, D7BA-D7BF) lift as phantom fall-through calls (missing 8 insns + rts, wrong-body D7B6) and phantom double-jsr-D798. Root cause: analyze.py LEN table missing 17 standard ops (all (zp),x/(zp),y ALU ops 01/11/21/31/41/51/61/71/C1/D1/E1/F1, STA zp,x 95, ROL/LSR abs,x set 2E/3E/4E/5E). Staged fix: +0x95 only. Full rollout BLOCKED: 0x3E descent plows through bank0 data region (undoc-NOP-decodable slide) and fails ca65 with a range error; bank0-3 are proven data banks and need an explicit exclusion mechanism first. Remaining LEN work (analyze.py + work/trispan.py): indirect-ALU set, ROL/LSR-abs set, undoc abs lengths, TOP/KIL lengths, 73/93/B3, A0/C0/E0, DOP-zp. Rebuild green ROM-PARITY-OK (rebuild_95.log in work/; prg7 76.2->77.6pct +230B, prg4 52.5->53.0pct, bank0 intact at 1.6pct).
Bank7 regen excludes recovered (5): FB10-FB12 FDA5-FDAF FDF4-FDF4 (data x3) + EB96-EB97 EBF4-EBF4 (rti/brk system; lift.py has no rti support, LEBF4 brk is a palette-table head). Recovery method: old-info Code ranges minus old-snip kept labels (rebuild.sh only seeds descents, excludes live in the regen recipe). LCE02/LCEB1 now real code as a side effect (9B67/970F parity-validated); honest traps 6->4+default (b7_L0000/LEB91 + deferred b6_L9B98/L9BDB + vec default).
Regen (two-pass: bank7/bank4 with old maps, gen_addr, all four with new maps): ADDRMAP/PROV 2529->2558 pure additions, no removals. Bank7 971, bank6 875, bank5 91, bank4 621 kept groups, all RC=0; bank6/bank5 byte-reproducibility re-verified before regen. Combined -Wall -Wextra zero warnings, b4 fns present. make test ALL LIFT TESTS PASS + ALL VEC TESTS PASS.
Zero-state sweep: bank6 33/33 PASS (3 exact + 30 masked, max 10 residue). Bank4 32 closed (newly: 970C/970F/9B64/9B67 via real LCEB1; lost: none): 28 PASS + 9A8E/970C/9B64 cap-SKIP (crash family; 5M-step probes still cap -- 970C wanders to /data/data/com.termux/files/usr/bin/sh04B, 9B64 spins in EB97 RTI handler) + 8FC3 FAIL (G2 exemplar: C clean-returns S=FF vs hardware BRK-path S=F8/A=30). 8FC3 old-vs-new C output byte-identical (smoke_prev), old closed set did contain 8FC3; SKIP-vs-FAIL flip is driver-labeling only, same G2 shape.
Snapshot sweep (73 snaps, 22 relevant): bank6 396/396 PASS; bank4 290 PASS + 20 cap-SKIP (9B64/9B67 x10 snaps) + 10 FAIL (9A8E crash family, mmc=mmc from BRK-path stores). 9B64/9B67 = G2 class PROVEN by dual-trace: 4311 in-closure steps then unbalanced/shared-tail rts at 9C22 pops live snapshot stack bytes 4B EC -> EC4C into main-loop input poll (E920) + NMI-wait (E936, spins without NMI). C agrees on all state, differs only in rts semantics (C-return vs stack-pop). Snapshot-15 pilot: 11 old FAILs -> 10 fixed, 1 remains (9A8E).
G2 generalized (deferred, needs return-stack/longjmp design): any unbalanced/shared-tail rts, pla-eaten frames, interpreter RTS-dispatch, or mid-function entries break the rts-as-C-return model. Not a lift bug: C and hardware agree step-for-step until the unbalanced rts.
Census refresh on new inputs: 19->3 FALLOFF flags (bank4 B2FF-B313 JUNK, bank7 EB91-EB97 NMI system code intentionally excluded, bank7 F095-F09F JUNK); triresult single-byte spans only. Execset census running (slice bug fixed: glob of empty-slice dir crashed it). Harness fix: sweep.closed_targets WARNs+skips unknown roots (vacuous-closure guard; all current roots resolve, sets unchanged 33/32).
Commits: disasm@? recomp@? (pending). Next: execset verdicts for the 3 flags, G2 return-stack design, bank0-3 code hunting, stub bodies only if reached.
## Update 2026-11-08 (indirect-ALU LEN completion + census closure, same unit)
Exec census (execset.txt: 5541 distinct PCs over all traces+edges; execset.py slice bug fixed) gave interior-exec verdicts on two more ByteTable gaps: bank7 F095-F09F (5 addrs, 0x51 EOR (zp),y) and bank6 A355-A35B (0xD1 CMP (zp),y) -- both clean manual decodes, both D7A0-class. Added the 12 indirect-ALU ops (01/11/21/31/41/51/61/71/C1/D1/E1/F1) to analyze.py LEN2; rebuild green ROM-PARITY-OK (prg4 +21B, prg6 +7B, prg7 +21B; F095/A359/B2FF correctly absorbed as code, all previously flagged regions merged).
Two false descents carved via new analyze.py --excl (range subtraction) + rebuild.sh per-bank EX: bank0 806D-807E (0x95-slide into brk/byte-island, zero exec) and bank2 B2C6-B2CC (ora x3 into JAM 12, caller unreached, zero exec). Bank0 1.8->1.6pct and bank2 0.4->0.3pct restored; lifted banks untouched by carves. analyze.py cov now counts carved runs.
Maps 2558->2560 (+B30F bank4, +F0FD bank7, both real); full two-pass regen RC=0 (bank7 972, bank6 875, bank5 91, bank4 622); combined clean; make test ALL PASS. Zero-state re-verified identical (bank6 33/33, bank4 28+3SKIP+1G2-FAIL); snapshot-15 identical (29+1+2). Full 716-run snapshot sweep re-running on final build.
Final census: 1 FALLOFF flag (EB91-EB97 NMI system, excluded by design, fully executed in traces). Interior-exec ByteTable: only C021-C026 (C024 JMPTAB trampoline slot, by design) and EB91 system. Remaining lo-singleton hits are dispatch/table-adjacent artifacts (e.g. 9D6F JAM-table read by lda L9D6F,x), G2/interpreter class, not linear gaps. D7A0 linear-gap hunt COMPLETE. FDB0-FDB7 is unlabeled dead Code (no groups/refs/exec), inert.
Final-build full snapshot sweep COMPLETE (716 runs): bank6 396/396 PASS; bank4 290 PASS + 20 G2-SKIP (9B64/9B67) + 10 crash-FAIL (9A8E). Identical shape to pre-carve build. Unit closed.
## Update 2026-11-08 (G2 stack-unwind safety net DONE -- full parity)
Stack-unwind (G2) root-caused to two escape shapes via py65 step traces: entry_9007 pla/pla+rts at 9010 (zero-state $46==0 eats the 8FD3 frame, pops $0000 into BRK slide; C clean-returns) and the bank7 D710 shared-tail rts (balanced direct-branch returns plus a pla/pla + lda #$FF unwind eating one frame via chains like D711->LD6CD, resuming mid-code at D773). Dead-path census on the full 5541-PC execset: 900E/900F/9010, the 9434 trailing pla/pla, the 91A1 abort cluster and the 903A chain never execute in real gameplay; only synthetic zero-state forces the unwind.
Mechanism: lift.py UNWIND:off/log/enforce at jsr sites (S snapshot, first mismatch sets runtime uw_abort, every level unwinds to the driver preserving S; balanced paths bit-identical; gen_bank.py forwards UNWIND:; fixtures stay off). Oracle escape-stop (work-local oracle_esc.py/oracle_snap_esc.py): first rts with popped+1 != shadow top reports done pre-rts. Sound residue-taint (G1 extension, oracle-side only): JSR/BRK pushes mark, pha/php/stores and loads/transfers/ALU propagate A/X/Y taint, sticky flag-source taint, snapshot/zero inits clean; sweep_esc.py masks tainted regs/P/RAM on escape-dones, never S. LIFTER.md documents design + regen recipe v4 (UNWIND:enforce on all four TUs).
Phased verification: log build reproduces baseline verdicts exactly with UNWIND only on the 4 known targets and silence on all 61 PASS; txs owners proven unreached by every closed closure. Enforce build: zero-state 65/65 PASS (10 exact + 55 masked; 8FC3 FAIL->PASS maskA1P1, 9A8E/970C/9B64 SKIP->PASS maskP1) and snapshot 716/716 PASS (106 exact + 610 masked; all 20 SKIP + 10 FAIL convert), zero regressions, C-oracle escapes agree 1:1 with no one-sided escapes. Parity now means agreement up to the first stack escape; escape logs carry exact resume PCs for future game-loop target-resume work.
Bank0-3 verdict on full corpus: zero exec/xsrc/dst. Islands catalogued but unreached (bank0 111 ops, bank1 one jmp, bank2 $BF53-$BF8A with jsr into carved JAM duplicated in bank3, bank3 slides). Not lifted, no blind tapes; next hunt is a directed boss/deep-dungeon tape with position feedback. Stub verdict: no bodies (traps silent across both esc sweeps; L0000/LEB91 harness-unreached by design, 9B98/9BDB noexec).
Commits: recomp@9a5e697 top@55af466 (closed). Next: any follow-ups the user wants (game-loop driver, asset identification, deeper dungeon coverage).

## Update 2026-11-08 (G4 game-loop pilot DONE -- title parity 28/28 parks)

Cooperative frame-boundary driver (work-local g4_loop2.c + hook_g4.py):
G4_dump() first in b7_entry_E936 (tracer-exact dump point, zero masking),
stores, G4_advance() (pad, nested-guard, HANG check, NMI fire, frame++),
then the normal LE93A spin which exits at once (NMI took the palette
branch, $12 released). No alarm/longjmp/dispatch; deterministic. The
earlier pop-and-dispatch design died at first park release (STUCK 7 C978):
lifted jsr leaves no stk[] residue, so the popped resume is garbage;
hw-accurate pushes were rejected (no per-jsr addresses in lift.py).

Tracer bug fixed (recomp/tools/trace/trace.c): do_bit mask 0x3A->0x3D
(BIT must preserve I/D/C). Found via park1 P divergence (I-bit).

Results, no-input title: 28/28 parks EXACT-mod-stack vs the
no-pre-park-NMI reference (work trace_park_nonmi.c; frames 3..30; only
$0100-$01FF masked -- C stack cannot mirror 6502 pushes, S exact). Vs the
standard reference the only diffs are the one pre-park NMI's effects:
$EA-$ED=FF (sound tick), $10 counter lagging by exactly 1. All-parked
NMIs measured 1 park/frame + 1 NMI/park, nested-guard 0.

Gameplay probe (tape3 600f): title parity holds to ~park 402 (2-frame
nominal/HW slip from NMI-disabled loader frames); driver stops at nominal
frame ~500 (Start) on a G2 unwind in game-start code (LE3DC->E4AB,
S=FD vs F7). Gameplay continuation needs G2 target-resume + cycle timing
(next unit, not chased here).

Re-verify on canonical build: make test ALL PASS, esc zero 65/65 PASS,
esc snap 716/716 PASS. disasm: rebuild.sh +76 bank7/+4 bank5 dispatch
seeds (ADDRMAP 2560->2643 pure-add, ROM-PARITY-OK). LIFTER.md has the full
G4 section. Commits: disasm (this), recomp (this).
## Update 2026-11-09 (G2 target-resume gameplay DONE -- 2000-park tape3 run)

Resume mode (lift.py UNWIND:resume + runtime.h uw_caller/uw_callee) drives
gameplay past Start: row1 LE3DC/E4AB -> C2AC S=FF (txs entry, root resume
exact); row2 D697/LD6CD -> A314 S=F9 needed in-function resume because
A314 is A30A's fall-through tail (root re-entry DONEs at 1004 parks).
Work-local catch at the A30A->D697 site (clear abort, fall through S+=2
to F9, run A314 in-frame; outer mismatch chains outward). Vec-gap stubs
9B98/9BDB inlined work-locally (tails of L9B95/L9BD8 minus 3 nops).

Driver: g4 done parks=2000 nmis=1999 nested=0, no ESC-UNKNOWN/traps.
Alignment vs parksT3b.bin: title exact off=+1 ($10 lag), overworld +2-frame
phase offset ($10+frame footer), game-start transient reconverges, dungeon
stable off=-1 with NMI-timing residuals only (counters/palette/X/frame;
driver 1 boundary NMI/park vs hardware mid-compute NMIs). No drift over
1900+ joined parks.

Disasm: bank6 A314 seeded (rebuild.sh + info, ROM-PARITY-OK, 63.3pct).
Maps 2643->2644 pure-add; enforce+resume regen (1050/876/96/622, clean).
Canonical re-verify: make test ALL PASS, esc zero 65/65 PASS, esc snap
716/716 PASS. Next: commit disasm (rebuild.sh, prg6_auto.info), recomp
(lift.py, runtime.h, ADDRMAP.txt, PROV_ALL.txt, LIFTER.md), top (this file
+ CHANGELOG). Cycle-timed mid-compute NMIs deferred.


## Update 2026-11-09 (cycle-timed mid-compute NMIs DONE -- bit-exact 2000-park gameplay)

NMI census on traceT3b.bin (20M recs, 1984 parks): 1904x1, 79x2, 1x11.
Singles all fire from the E93A/E93C boundary spin; only ~80 parks take
scattered mid-compute NMIs. Committed fix: lifted cycle counting (per-op
`cycles`, verified vs tracer: jsr/rts/rti 6, jmp 3/5, NMI entry 7, DMA
+512, branches 2+1+pagecross; `; gap N` markers keep addresses exact) +
poll points (entries, jsr pre/post, branch-taken gotos, jmp sites) firing
nested EB7E at vblank edges via runtime nmi_poll/nmi_next_edge. RD($2002)
= 0xC0-in-vblank and live per-cycle pad sampling mirror the tracer (fixed
a 1-frame title lag and a 1-frame Start transient).

Driver work/g4_loop4.c (work-local): frame/pad from cycles, per-fire
(park, frame, cycles, site) log, same escape table. Results (tape3):
parks=2000 nmis=2089 nested=0, no ESC-UNKNOWN/traps. Title 28/28
EXACT-mod-stack vs standard reference. All six alignment zones real=0
with equal frames, no drift (off=+1 is the rec0 frame-0 snap artifact).
NMI histogram {1:1920, 2:79, 11:1} with bit-identical multi indices
(incl 11-NMI park 898). Phase vs tracer at E936 within ~30 cycles/15M.

Stale-build lesson: a `-nt` poll reported BUILT from the old binary while
the real build still ran; the bad 2000-run (extra Start frame) was
replaced after rebuild; reruns deterministic (510-park byte-identical).

Regen enforce+resume (1050/876/96/622, clean); work-local A30A/vec/E936
patches re-applied. Canonical re-verify: make test ALL PASS, esc zero
65/65 PASS, esc snap 716/716 PASS. Next: hygiene/generalization (real
9B98/9BDB seeds, in-function resume into lift.py), boss/bank0-3 coverage,
snaps.bin regen.


## Update 2026-11-09 (vec-gap entries 9B98/9BDB seeded in disasm DONE)

Proper fix for the vec-into-gap stubs: rebuild.sh bank6 entries +9B98
+9BDB (mid-function tails of L9B95/L9BD8), ROM-PARITY-OK, maps 2644->2646
pure-add, vec cases now call real lifted entries (work-local inline
deleted). sweep.py enumerated from stale combined.c (new entries
WARN-skipped); now reads tested combined_enf.c. Zero-state esc 67/67 PASS
(35+32). Gameplay re-verified: title 28/28 EXACT, 2000-park bit-exact
(zones real=0, NMI hist identical), esc snap 740/740 PASS. Commits:
disasm (rebuild.sh, prg6_auto.info), recomp (maps + LIFTER.md), top.
Next: generalize in-function resume (A30A catch) into lift.py; boss/bank0-3
coverage; snaps.bin regen.


## Update 2026-11-09 (in-function resume generalized into lift.py DONE)

UNWIND:resume jsr sites carry their lexically-next call (fall-through
backpatch, jsr-final guard); runtime uw_local_fn hook lets the driver
clear+continue in-frame when escrow resolves the recorded escape to that
next call. Work-local A30A catch deleted. Bug found by testing: first
version passed the site pair instead of the recorded escape pair, so the
dungeon escape root-resumed and the run DONEd at park 1002 -- fixed,
rerun bit-exact (zero D697 RESUMEs, 2000 parks nmis=2089). Canonical:
make test ALL PASS, esc zero 67/67, esc snap 740/740. Commits: recomp
(lift.py, runtime.h, LIFTER.md), top. Next: boss/bank0-3 coverage;
snaps.bin regen.
## Update 2026-11-09 (boss/bank0-3 coverage: bank0 family lifted + verified DONE)

Full-corpus re-census (trace0/1/T3/T3b/phase + all edge logs, 6720 distinct PCs, incl. 20M-rec dungeon trace): zero bank0-3 execution. Mode dispatch on $B7 (bank7 C465): modes 4/6 (C55D/C56D) map bank0; mode-forcing from title ($B7=1..9, py65) and from a dungeon park ($B7=0..9) maps bank0/bank2 for data reads in every run, zero 8xxx exec anywhere.
Static verdicts: bank1 8630 = jmp $4D4C inside data (BRK at target, probe-verified); bank2/3 BF53 = family copy whose B2C6 callee is JAM/slide data (dead variants, not lifted); bank0 8080/BFE5/BFF1 = data (JAM at 80A5, BRK at 807E slide, jmp-into-data stubs; excluded from TU).
Bank0 holds 4 instances (BD99/BE0A/BE91/BF4E) of a prologue family byte-identical to ~40 live bank4 instances + 1 bank5 (prologue lda imm, sta $40/$41, jsr LC0FF, beq, jmp LC17A; per-instance payloads differ, BD99 calls the seeded BE3A). Zero-state probes execute BE3A/BDDC/BF82 cleanly to balanced rts; majors take fixed tails in zero-state (LC0FF nonzero) with data-callee paths untaken.
Disasm: BD99 seeded (rebuild.sh bank0 entries + fixed-refs extra dict), ROM-PARITY-OK, prg0 1.6->2.1pct (+75B, BD99-BDDE merged range, entry_BD99 label).
Lift: bank0 TU, 20 kept groups (8080-80A0/BFE5-BFE7/BFF1-BFF3 excluded as data; LB310/LB2C1/LB2F3/L93BB data-callees auto-dropped to honest traps). Lifter soundness fix (lift.py xresolve): switch-window (8000-BFFF) targets with no same-bank amap entry now resolve to None (trap) for banknum 0-6; bank7 keeps cross-bank resolution (fixed-window + DEC2-to-bank5 vector intent). Without the fix, bank0's data-callees silently called real bank6 code (b6_L93BB/b6_entry_B2C1). Cross-call census proved no other TU affected (all other cross-calls are fixed-bank or intended vectors).
Verify on canonical build: make test ALL PASS; esc zero 68/68 (35+32+BE3A PASS masked=2; banks 4/6 verdicts byte-stable across the fix); esc snap 744/744 (740 + 4 bank0-snap BE3A: s0/s1/s31/s65); gameplay bit-exact (g4 2000 parks nmis=2089; NMI hist {1:1920,2:79,11:1} with 80/80 bit-identical multi indices incl 11-park 898; all 6 zones real=0; title 30/30 EXACT-mod-stack). Maps +20 pure-add (2646->2666). Gameplay driver + snapshots need no changes.
Commits: disasm (rebuild.sh, prg0_auto.info), recomp (lift.py, vec007A bank0 line, ADDRMAP/PROV, LIFTER.md), top (this file + CHANGELOG). Next: snaps.bin regen (I-bit hygiene; harmless, behavior-neutral).
## Update 2026-11-09 (snaps.bin regen DONE -- I-bit hygiene)

Regenerated the 73 snapshot inits with the current tracer (do_bit fix era): edge-mode 36001-frame tape2 run (36001 400 -e -r snaps_new.bin 500; 345M insns, 35908 NMIs; old file kept as work/snaps_orig_preI.bin). 73 records, frames 0..36000 step 500 exact; bank dist {0:17, 3:39, 6:10, 4:6, 2:1} (same phases as before, pad-fix trajectory shift; dungeon/bank1 still unreached). I-bit now set in all 73 inits (old file had 72/73 I-clear from the pre-do_bit tracer; behavior-neutral either way).
Re-verify on canonical build: esc snap 559/559 PASS (17 bank0 x BE3A + 10 bank6 x 35 + 6 bank4 x 32; count differs from 744 only by the new bank distribution). No code changes; work-local swap only.
Commits: top (this file + CHANGELOG). All units complete: cycle NMIs, vec-gap seeds, in-function resume, boss/bank0-3 coverage, snaps regen.

## Update 2026-11-09 (cycle-count root cause FOUND + fixed)

Symptom: g-gen still forked at footer 5718 with a 1-frame step at 5510; lock and rewind only flipped other knife-edges.
Tooling (work-local): instrument-functions func-entry plus cycle trace (g4_proftrace.c) vs tracer HIT stream
(trace_early.c + entries.txt, 2672 entries) with nearest-time pairing (cmpstream2.py).
Finding: smooth +1 per iter climb in NMI-handler bank5 8071/8086 loop + 372-cycle boot seed, same lifter bug.

Root cause: num_of_term checked isdigit before the 4-hex check, so all-decimal-digit labels
(L8086, L8006, L8071, L9780, ...) parsed as DECIMAL (L8086 -> 8086 dec = 0x1F96, not 0x8086).
Effect A: taken branches to such targets always took page-cross +1, emitting cycles += 2 not +1
(285 sites over banks 7t/6/5/4). Effect B: 9 indexed-load bases miscomputed
(e.g. lda L9780,x read 0x2634 not 0x9780; latent, unexecuted paths).
Fix (lift.py + lift_g4.py, same reorder: 4-hex before isdigit). Same-page now +1, true cross-page still +2.
Census: zero bare-4-digit-decimal operands in any snip, so reorder is safe.

Rebuild: regen all 5 g4g banks via gen_bank_g4 (args validated byte-identical pre-fix on bank0).
TU diff g->h is ONLY the 147 same-page fixes + 9 indexed-base corrections (138 true page-cross +2 kept).
Combine: runtime.h + 5 TUs + E936 hook (G4_dump/G4_advance) + 12 MID + 3 MID2 marks
(keys in work/combine_g4h.py) -> work/combined_g4h.c; drivers g4_loop19.c + g4_dbg19.c.

Verify ALL GREEN: (1) pairing delta flat (-9 preamble + +-2 spin noise, 4689/4689, no climbs);
E936 delta -2 at park 0 (was +372), bounded +-25, no growth to 6000; transients recover.
(2) gT19 6000 parks nmis=6279: cmp6 vs T4 5719 common 0 differing (fork + step GONE).
(3) Index frames 0 mismatches. (4) NMI frame multiset identical incl 5999 (5973 = 5973).
(5) Canonical: regen enf 7/6/5/4 + bank0, esc zero 68/68, esc snap 559/559, make test OK.
End: park 6000 mode B7=08 frame 6307, no pending escapes.

Next unit: extend past frame 6307. tape3 ends at frame 35785 hold; needs new input tape for 6300+,
then HW trace + g4h run + escape dissection toward dungeon/boss.
Notes: g4_loop18 phase-lock ABANDONED (any small clamp flips knife-edges); f-gen superseded by g4h;
big-TU driver builds need -O0 on device (OOM at -O2); work/ is git-ignored, no committed stale artifacts.

## Update 2026-11-09 (store-cost fix: STA abs,Y + LDA abs,Y small-base; D711 resume row; 11400-park bit-exact)

Symptom: g4h forked past park 6669 (E936 transients from 6670, first state diff frame 7002, G NMI misses 6993/6999, ESC-UNKNOWN D711/LD6CD at park 6934).
Hunt: 2000-write watch showed one gap mismatch (F1CA-end to F1CA-start, G 9258 vs HW 10431). 06-write span analysis: 10 chunks of type 06:20-to-00 each exactly 10 short in G (HW 1965/1974, G 1955/1964). Call counts match everywhere: pure cycle-cost error.
Per-instruction HIT trace (trace_hitc, gate cycles 208181000-208185000, PC D800-F400) vs G proftrace aligned 219 ops 1:1, localizing to D95E-DA15.
Root cause: lifter cyc_pre/op_len treated small-base ,y stores/loads as zero-page. 6502 has no zp,Y form for STA/LDA/CMP/AND/EOR/ORA/ADC/SBC: small-base ,y is always absolute (3 bytes). LD981 loop (10 iters, sta 0025,y) charged 4 not 5 per iter: minus 10 per row.
ROM proof: D983 = 99 25 00 (STA abs,Y). Census of all 59 small-base indexed sites in 5 snips vs ROM opcodes: 8 STA abs,Y + 5 LDA abs,Y wrong; all small ,x confirmed zp; stx EA,y confirmed zp,Y; L0000,x confirmed zp.
Fix (lift_g4.py + canonical lift.py, identical): sta ,y always 5; LDA-family zp+Y uses abs cross-page formula; op_len returns 3 for sta/lda/cmp/and/eor/ora/adc/sbc small ,y. WR/RD addresses unchanged; LIFTER.md note pending.
Rebuild: regen 5 g4g TUs (TU diff ONLY the 13 cycle lines, no branch flips); combine_g4h; drivers -O0.
D711 escape: LD6CD pla/pla/rts skips one stack level. HW edgeT5: RTS-U D711-to-993D bank4 (jsr 993A C141; bne taken; rts 9944; land C98A S=FD). Fix: ESCTAB row (D711,LD6CD to resume_993D, S=FD, cycles+9 for bne-taken 3 + rts 6) reusing resume_C98A. 48 root-resumes (parks 6934-65, 7013-20, 7068-75), all bit-exact.
Verify ALL GREEN to park 11400 (tape3, T5 ref 11393): cmp6 11392 common 0 differing (single 1-frame wobble HW8424/G8425, self-corrects, known transient class); NMI frames: 0 HW frames missing incl 6993/6999 (+6 G-only past HW trace end); E936 deltas mean +5 pre-existing bias, no step at 6934, min -13 max 41, no growth; index-footer match.
Canonical: lift fixtures make test ALL PASS; regen enf (diff same 13 lines); esc zero 68/68 PASS (same expected ESCs); esc snap 744/744 PASS (superset of old 716); recomp make test OK.
End state: park 11400, no pending escapes. Next: extend past frame 12000 (new tape beyond 35785 hold / boss-hunt input), then HW trace + run + dissect.
Commits: recomp (lift.py store-cost fix), top (this file + CHANGELOG).
## Update 2026-11-09 (GitHub backup: bm-disasm + bm-recomp live)
User created two GitHub repos (GrubGrubgit/bm-disasm, GrubGrubgit/bm-recomp). Token copied from main HOME gh hosts to sandbox gh hosts; sandbox gh auth status OK. Local disasm pushed to bm-disasm master, local recomp pushed to bm-recomp master; both set to track origin/master. Rule from now on: every disasm/recomp commit gets pushed to its GitHub repo as well (git push after commit). Top-level tracking repo stays local-only (no GitHub repo for it).
## Update 2026-11-09 (branch page-cross (PC+2) fix -- 22800-park BIT-EXACT, T6 CLOSED)
T6 fork at 1794 (gT24) dissected by HIT-vs-proftrace pairing (trace_hit1699 gate [53222619,53300800],
g4_proftrace_1700 rebuilt with cycles=9 + new combined TU; 'tape loaded' prefix ate first HIT until
fixed; matcher needed ti+=1 on success). Root cause: lifter page-cross rule compared OPCODE page
with target page; HW compares (PC+2) page. Branch opcode at XXFF with next-page target (BEQ
D3FF->D418) overcharged +1 (4 not 3); backward XXFF loop (BMI F6FF->F6F8) undercharged -1. G gained
+3/park in D418 segment (3 groups x -1 D418-visit) -- absorbed per-park by E93A NMI-wait re-sync,
but shifted NMI landings onto knife-edges (frame-1793 LE633 epilogue E639-vs-entry; old 14821 fork
same class). Fix: `_px` uses ((cur_addr+2)&0xFF00) in lift.py + lift_g4.py. Regen diff exactly 17 sites
(7t:7, 6:6, 4:4, 5/0 clean; 16 over + 1 under), ROM-verified both directions.
Verify ALL GREEN (gT25 22800 parks nmis=23964, 0 ESC-UNKNOWN): cmp6 vs parksT6ref 22748 common
0 differing (was 1620 differing); E936 deltas within +-100 all 22751 parks (was +892/-809 cliffs);
NMI frames 0 HW missing (+48 G-only past HW end). Canonical: make test ALL PASS; regen_b0 enf+rs +
smokes OK (maps byte-stable); esc zero 68/68; esc snap 559/559.
Commits: recomp@81ec65a (lift.py + LIFTER.md: ,y-abs, read-before-charge, branch-px notes) pushed to
GitHub bm-recomp master. disasm untouched/clean. Next: T7 extension (HW trace 36000 frames + G
~34000 parks; tape3 holds to 35785) then deliberate boss-hunt tapes.

## T7 28788 fork — TRUE KNIFE-EDGE (bit-exact through park 28787 / frame 30382)

Blocked step from last session: G-side micro-dump in [904863560,904863660]
to test the BIT $12 / BVS race hypothesis (G tail unpaired from #1912).
Was blocked by ungated proftrace log volume.

Method: gated the cyg-profile hook instead of logging from boot.
g4_proftrace_1700w.c = g4_proftrace_1700.c + env-gated writes
(PROF_LO/HI, default [904863000,904868000]). Trap on first build:
__attribute__((no_instrument_function)) must precede the function, not
the added globals (else enter() gets instrumented = infinite recursion).
Fixed, rebuilt clean. Re-ran to park 28790 with the gate: gTmicro.bin == gH27.bin on all 28790 parks (logging is passive).

G path CONFIRMED (nm + profslide + fprofwin decode):
EB7E@639 -> LEB8D@658 (BVS TAKEN, short path) -> LEB91 -> EA44 ->
EA4C/4E/51/53 -> EB51 -> LEB57 -> CA81 -> CA8B-loop -> EC73 -> C642 ->
C402/C411/C430 -> C3D5 -> E936@904866646.
T path (hit27.log): EB98@664 (BVS NOT taken) -> DEED x8 -> bank5 dispatch
8071/8076/8086/8089/808C/BDF6/BE16 -> 80A2/82CE/80A9/835B/80AC -> EC59 ->
CA81 x6 -> CA8B x17 -> E936@904867530 (G 879 shorter).

Pairing (pair27w, gate [904800000,904875000]): 36/36 pre-fork entries
pair with constant delta (d=1 at EB7E, drift <=2) — no persistent
body-code steps. Post-fork G tail (163 entries thru E936) all unpaired =
the path split itself; T dispatch keys have no G counterparts by
construction. census27 agrees (only 4 deltas, all NMI/wait region).

Deciding input: NMI landed 1 cycle apart (G EB7E@639 vs T @640) across
the LE633 $12-clear (T E635@630, G LE633@632). $12 protocol
re-confirmed from both traces: LE61B sets 0x40, E62A checks bit5, LE633
clears 0x00. E936 deltas: +3/+3 pre, -879 once, +9 post (no growth).
State diff at 28788 small (E2/sprite + X class). Stack-page diffs
(0100-01FF) proven systematic from park 0 (G dumps at G4_advance with
C-stack layout vs tracer snapshot; cmp6 correctly excludes the page) —
not fork-related. 28786/28787 stack residue = earlier benign races that
converged (same class as T6 1693/1699).

Both handler paths run bit-exactly in thousands of other parks. The EB8D
short path is normal-operation code, correctly lifted. No lifter fix
exists; phase-lock stays banned.

VERDICT: lockstep holds through park 28787 / frame 30382. True $12-bit6
NMI-landing race. Ceiling documented, not a bug.

Next: deliberate boss-hunt input tapes from boot (steer/dodge/shoot the
crab/dungeon bosses); verify each as far as it goes. The race lands
wherever it lands under new inputs.

## T8: tapeE boss-hunt probe — verified 0-8528, fork at 8529 (same race class)

tapeE = tape3 prefix (<4600, identical trajectory into crab arena frame
4815) + strafe/fire block 4600-7000 (Up+Left/Right+A+B alternating every
40f) + Up+fire hold. G-only probe to 11500 parks: rc=0, no unknown
escapes. Renders confirm: crab arena fight (tank firing up, enemy
projectiles), arena-clear transition ~frame 5311, frog room (intro
portrait + contained frog, then breakout), side rooms, SNAKE boss with
full HP bar ~frame 6900, climb, lava cave + tank pickup, death -> title
~frame 7829, continue restarts Area 3 (blue dungeon 03/0A).

Verification: HW trace 12000f (trace_park2 -> edgeE12/parksE12ref, rc=0)
vs gTapeE (11500 parks): cmp6 11273 common, FIRST DIFF frame 8529, 2992
differing after. State diff at 8529 = same NMI-landing signature
($10/$75-77/$BE/$E2/$731/X). Frames 0-8528 identical INCLUDING
the death/title/continue/Area-3-re-entry sequence — continue logic
verified bit-exact for the first time. Ceiling: frame 8528 (covers crab
kill, frog + snake regions, Area 3 entry, death, continue).

Fork 8529 triage: same state signature as 1794/14821/28788 class;
pre-fork region clean, one-time step (post-fork runs grow). Treated as
same-class NMI-landing race; full pairing reserved for forks with a
DIFFERENT signature. Next: smarter Area-3 inputs (survive lava) to push
verified new content further; keep full-boot tapes, record ceilings.

## Status 2026-11-09 (LATEST — input mystery SOLVED; E-tapes were ATTRACT, live play recipe found + verified)

The post-arena "input-dead" finding is fully explained: NO tapeE-family
tape ever started the game. Start@500-515 (15f) is MISSED (most likely
NMI-strobe poll corruption eats short presses); the run then plays the
ATTRACT loop (title/demo-overworld/textboxes/death/title/story/Area-3),
which ignores all pad input except Start (demo-exit). Evidence:
- tmU/tmL/tmR (Start held 0-315 + direction from 400): vid DIVERGES per
direction by park 700; controllable Jason/tank gameplay (mU/mL renders).
- L2 (Start@500 + Right from 515, zero idle): vid IDENTICAL to E thru
2500 (demo). L4 (Start@500 + Up@400): vid==E thru 900 (demo). So neither
post-Start input nor zero-idle prevents demo: Start TIMING (0-315 vs 500)
decides. L3 (LONG Start 500-750): third path — tunnel (Area-1 start) at
600-700, side-view cliff at 900 = REAL GAME. So long holds register;
short presses are eaten. F7!=F8 observations confirm polls are routinely
NMI-corrupted, consistent with short-press loss.
- N (Start tap at frame 4600 inside demo): HW (edgeN/parksNref to 4800f)
vid-diverges from E EXACTLY at park 4433/frame 4600 (title at 4450, new
game tunnel at 4500 via still-held Start). Start EXITS attract. G traps
at the demo-exit (__builtin_trap at park 4433): demo-exit executes code
no prior tape ever reached (unlifted). Lifting it is PENDING (needed to
verify attract-exit paths in G; HW ref parksNref.bin 4629 exists).
- V3 re-run (Left from 3000, G to 5000): RAM diff from frame 3000 (pad
mirrors), first VID diff at park 3606 (story-branch effect: no A/B
edges -> different text/room branch), confirming demo ignores directions
but story branches on button history. Old V3b file gone; claim that
V3b==V3 stale (not re-verified).
- T5/T6/T7/T8 lockstep results STAND as determinism verification (attract
paths execute the same engine/NMI/sprite code), but are ATTRACT, not
gameplay. The 8529 fork stays same-signature NMI-landing class.

LIVE recipe (proven): Start held from boot (0 8 / 300 8 / 315 0) +
direction from 400. Live0 (Right held): tank drives Area-1 side-view
rightward across top ledge, falls down right side (v-storyboard). Live1
(Right + alternating A/B taps every 60f): B FIRES (projectiles w664+),
vid-diverges from Live0 at park 664; death ~1000-1300 (LEFT 1), respawn
at checkpoint, continues. Live1 G (3000 parks) vs HW (parksLive1ref
3019): cmp6 3000 common / 0 differing — live gameplay (shoot, death,
respawn, drive) is BIT-EXACT. A-tap effect (jump?) not yet isolated
from B (interleaved); next: A-only / B-only probes + dungeon route.

## Next steps (device)
1. Isolate A (jump?) vs B (fire): LiveA (Right + A-taps only), LiveB
(Right + B-taps only), short runs + renders.
2. Scout the death at Live1 ~1000-1300 (dense renders) to learn the
hazard; then script route: Right-drive + jumps + fire, find dungeon
entrance, enter (Up at door?), fight crab WITH control (dodge + aim).
3. Lift the demo-exit trap (identify PC via HW HIT gate
[136980997,137100000] all-PCs + map to lifted fn; add escape/resume or
lift the missing site) so G can verify attract-exit paths (parksNref).
4. Extension tapes must ALL use working Start (held from boot or 250f+
hold) + zero long idles; never trust short Start presses.

## Status 2026-11-09 (LIVE boss-hunt running; F2 verified 8000/0)
- Controls mapped: Right/Left drive; B FIRES (held or tapped);
A = hop + menu-confirm; Start (250f+ hold) starts game, pauses ingame
(SELECT-WEAPON subscreen), continues at continue-menu.
- Live1 sparse-B died ~1150 (LEFT 1). LiveB6 dense-B survived to the
pole stuck-spot (~2000, needs jump). LiveA died ~2000 (LEFT 0, game
over) then auto-continued via A-taps, stuck at CONTINUE/END (A cannot
confirm; Start required).
- LiveF (Start-taps from 950): tap1 paused (subscreen), tap2 unpaused,
TRAP at park 1872 (pause desync -> unlifted branch). LiveF2 (Start from
2650 only): clean to 8000. Pauses at 3600/5600/6800, LEFT 2 at 7400
(continue worked), driving at 7900. Still Area-1 side-view.
- VERIFIED: cmp6 LiveF2 G vs HW 7714 common / 0 differing (fire, jump,
death, pause, subscreen, continue, respawn bit-exact to park 8000).
- Backlog: demo-exit trap (parksNref 4629) + pause-desync trap (LiveF
1872) need lifting when pushing those paths.

## Status 2026-11-09 (LiveI verified 12629/0 incl. continue)
- CONTINUE menu: cursor stays on CONTINUE (held-Right does not move it),
but short A/Start taps do NOT confirm (eaten). LONG Start hold (from
park 11500) continued the game (gameplay at 11600+). Post-continue
falls/moves without input (spawn drop?).
- cmp6 LiveI G vs HW: 12629 common / 0 differing — menu-continue path
verified bit-exact (deaths, game-over menu, continue, respawn play).
- Coverage gap: policy never presses Up/Down (doors/ladders/shafts
missed?) and A-effect (jump vs exit) unconfirmed. Next: LiveJ policy
(Right+B base, A-taps, periodic Up/Down taps, rare Start-holds).

## Status 2026-11-09 (segmented hunt works; LiveO verified 12500/0)
- Menu mechanics decoded: cursor stays on CONTINUE (held-Right harmless);
confirm needs LONG Start hold overlapping the menu (taps eaten); pause
toggles with Start (subscreen SOPHIA THE 3rd NORA MA-01); unpause needs
its own hold. nk3800 showed cursor can sit on END (still stuck).
- Segmented line B6->SegJump->K->L->M->N->O: jump escaped the pole
stuck-spot (new room 08801468); deaths/menus continued via holds;
pause/unpause cycled; reached upper ledges (p12000+) with statues.
- VERIFIED: cmp6 LiveO G vs HW (parksLiveOref 12553): 12500 common /
0 differing — menu-continue, pause-subscreen, unpause, exploration
all bit-exact to park 12500. (Covers K/L/M/N segments retroactively.)
- Open: dungeon/crab with control not yet reached; LiveJ 16000-line
(Up/Down exploration) unverified; demo-exit + LiveF pause-desync
traps still need lifting.

## Status 2026-11-09 (LiveQ verified 14500/0; segmented loop stable)
- Cursor CAN drift to END (r13600) under held-Right; recovery holds
still continued the game (gameplay at 13600/13900). Pause/unpause via
paired holds works (Q ended paused at 14500-subscreen).
- VERIFIED: cmp6 LiveQ G vs HW 14500/0 — full segmented line
(B6/SegJump/K/L/M/N/O/P/Q) bit-exact: exploration, deaths,
game-over menus, continues, pauses, subscreens, recoveries.

## Status 2026-11-09 (LiveS autonomy; tower + crab-like enemy sighted)
- Autonomous policy (Right+B, A/120f, Up-Down/400f, Start pairs/2000f)
runs 20000 parks unassisted: explores, dies, menus, self-recovers
(a17000 menu -> a18000 gameplay). Sighted: tower structure (a13500),
large red enemy (a14500), water areas. No dungeon/crab yet.

## Status 2026-11-09 (LiveS verified 19728/19729, 1 transient)
- cmp6 LiveS G vs HW: 19729 common / 1 differing (frame 15641,
RAM-only 0//2D-30/32, isolated, self-corrects). Same
NMI-landing transient class as T5/T6/T8 wobbles. ACCEPTED.
- Frontier at park 20000 (water area). Extending with same policy.

## Status 2026-11-09 (LiveT verified 29000/1 transient; x-driver + x-tracer built)
- Tape-entry 512 cap hit (LiveT needs 710). Fix: g4_loop19x.c (arrays + loop bound 512->2048; original g4_loop19.c untouched) built -O0;
- Smoke test tapeLiveQ 14500 with g4_loop19x: BYTE-IDENTICAL to gLiveQ.bin (cmp6 14500/0). Same 512 cap also in trace_park2.c -> trace_park2x.c built -O0.
- LiveT = same autonomous policy, tapeLiveT.txt 710 entries, G gLiveT.bin 29000 parks rc=0 (only known D697/LD6CD root-resumes). HW edgeLiveT.bin/parksLiveTref.bin (29901 parks, 31000 frames, trace_park2x).
- VERIFIED: cmp6 gLiveT vs HW 29000 common / 1 differing (frame 15641, RAM-only, same accepted NMI transient as LiveS). Bit-exact to park 29000.
- Frontier park 29000. NOT YET DONE: storyboard 20000-29000, renders of new vram hashes, stuck/menu/pause ID + segment-recovery, push to tower/red-enemy/water/dungeon/crab.

## Status 2026-11-09 (LiveU verified 38000/1 transient; frontier park 38000)
- Same autonomous policy extended (tapeLiveU.txt 930 entries, loops to frame 39600). G gLiveU.bin 38000 parks rc=0. HW edgeLiveU.bin/parksLiveUref.bin (38559 parks, 40000 frames, trace_park2x).
- VERIFIED: cmp6 38000 common / 1 differing (frame 15641, same accepted transient). End-menu from LiveT recovered via Start holds; pauses/menus cycle as before.
- Storyboard: pause=SELECT-WEAPON subscreen (vram a9e3bea8, sc 0,0); menu=CONTINUE/END cursor on CONTINUE (vram 45438beb); gameplay=new side-view lava/night rooms (bank3 chr0008) + chr1D1D room revisited at 36000.
- NOT YET DONE: dungeon interior / crab boss with control not reached. Keep extending.

## Status 2026-11-10 (LiveV verified 47000/1; MAIN-LOOP tail-call wall found at ~46k)
- G segfaulted at park ~45962 (deterministic, both runs). ASan build: stack-overflow, C3D5>LC402>LC411>LC42A>LC430>C3D5 nesting. ROM proof (bank7t.snip): LC430 ends bit LFFF3 / bvc C3D5 / jmp C3D5; LC45F ends jsr D1EF / jmp C3D5. Lifter emits call+return for jmp-to-entry: every park nests 4-5 C frames (~174B) permanently.
- 8MB stack = wall at ~46k parks (all long runs will hit it). WORKAROUND (work-local, run wrapper): ulimit -s 1048576. G passed to 47000 rc=0 with big stack.
- HW edgeLiveV/parksLiveVref (47333 parks, 49000 frames). VERIFIED: cmp6 47000/1 (same accepted transient). Frontier park 47000.
- PROPER FIX (backlog, canonical lift.py): tail-call handling for jmp-to-entry (longjmp trampoline to driver loop, or per-entry C-loop). Affects LC430(x2 paths), LC45F, C465 jmp C4C8, C3D5 tails if jmp. Needs regen + full re-verify. Until then ALL G runs must use big-stack wrapper.
- Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveW verified 56000/1; frontier park 56000)
- Same policy (tapeLiveW.txt 1356 entries, loops to frame 57600). G 56000 rc=0 (big-stack wrapper). HW ref 56593 parks, 58500 frames.
- VERIFIED: cmp6 56000/1 (same accepted transient). New dungeon rooms: bf3b4380, d8ac5c50, da1fc06b, 676ba525. Long pause/menu spans still self-recover.
- Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveX verified 65000/1; frame-counter wrap handled)
- Same policy (tapeLiveX.txt 1568 entries, loops to frame 66600). G 65000 rc=0 (big-stack). HW ref 65800 parks, 68000 frames.
- cmp6 naive showed 1572 diffs: 16-bit footer frame wraps at 65536 (park ~63450). New cmp6wrap.py unwraps (order-based) -> 65000/1 (same accepted transient). Use cmp6wrap for all future lines past park ~63450.
- Frontier park 65000. Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveY verified 74000/1; frontier park 74000)
- Same policy (tapeLiveY.txt 1782 entries, loops to frame 75600). G 74000 rc=0 (big-stack). HW ref 75458 parks (78000 frames; first 76000-frame run covered only 73458).
- VERIFIED: cmp6wrap 74000/1 (same accepted transient). New rooms: 0fcecd30, 5d06f97c, f139a815, 29d75a59, a70cbd9e, 25e38178, ad821cb1.
- NOTE: tape entries 1782/2048. Next extension (+9000 parks) fits (~1998); the one after needs 4096 bump.
- Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveZ verified 83000/1; frontier park 83000)
- Same policy (tapeLiveZ.txt 1994 entries, loops to frame 84600). G 83000 rc=0 (big-stack). HW ref 84232 parks, 87000 frames.
- VERIFIED: cmp6wrap 83000/1 (same accepted transient). New rooms: c02f4752, c0a0e8bb (+ revisits). Wander cycles known rooms; no boss yet.
- Tape budget 1994/2048: NEXT bump arrays to 4096, extend to 92000.
- Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAA verified 92000/1; tape-prefix false alarm resolved)
- Rebuilt x-drivers to 4096 entries (same code, .text identical). Tape AA 2208 entries. G 92000 rc=0 (big-stack). HW ref 92992 parks, 96000 frames.
- VERIFIED: cmp6wrap 92000/1 (same accepted transient).
- FALSE ALARM note: byte-cmp of gLiveAA prefix vs gLiveZ diverged at park 81932/frame 84700 - this is EXACTLY where tapeLiveZ ends (bound 84600, pads freeze) while tapeLiveAA continues. Real input divergence, not a driver bug. Lesson: prefix-cmps valid only below min tape end.
- New rooms 83000-92000: 25eda693, 9a2c00bd, 9e7fae95, 56044124, 50fad9f2.
- Frontier park 92000. Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAB verified 101000/1; frontier park 101000)
- Same policy (tapeLiveAB.txt 2420 entries, loops to frame 102600). G 101000 rc=0 (big-stack). HW ref 101699 parks, 105000 frames.
- VERIFIED: cmp6wrap 101000/1 (same accepted transient). New rooms: 46ead906, 6b2ba020. Long menu 98000-101000 (recovers via holds).
- Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAC verified 110000/1; frontier park 110000)
- Same policy (tapeLiveAC.txt 2634 entries, loops to frame 111600). G 110000 rc=0 (big-stack). HW ref 110357 parks, 114000 frames.
- VERIFIED: cmp6wrap 110000/1 (same accepted transient). New rooms: 4a56b874, 0fb5347b.
- Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAD verified 119000/1; frontier park 119000)
- Same policy (tapeLiveAD.txt 2846 entries, loops under 4096 cap). G 119000 rc=0 (big-stack ulimit -s 1048576). HW ref 119631 parks, 123500 frames.
- VERIFIED: cmp6s.py 119000/1 (same accepted transient). Old loader OOM-killed; streamer is now the standard verifier.
- Storage recovered 7.8G->2.2G (all history as verified .gz). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAE verified 128000/1; frontier park 128000)
- Same policy (tapeLiveAE.txt 3130 entries, bound 132600). G 128000 rc=0 (big-stack). HW ref 128264 parks, 132500 frames.
- VERIFIED: cmp6s.py 128000/1 (same accepted transient). Trace-invocation lessons recorded in CHANGELOG (MAXM, -r 0, /dev/null pcout, tape arg).
- AF launched (tape 3348 entries, bound 141800; G 137000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAF verified 137000/1; frontier park 137000)
- Same policy (tapeLiveAF.txt 3348 entries, bound 141800). G 137000 rc=0 (big-stack). HW ref 137027 parks, 141500 frames.
- VERIFIED: cmp6s.py 137000/1 (same accepted transient). AE set gzipped (fallback kept). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAG verified 146000/1; frontier park 146000)
- Same policy (tapeLiveAG.txt 3564 entries, bound 151000). G 146000 rc=0 (big-stack). HW ref 146031 parks, 150800 frames.
- VERIFIED: cmp6s.py 146000/1 (same accepted transient). AF set gzipped (fallback kept). AH launched (tape 3784 entries, bound 160200; G 155000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAH verified 155000/1; frontier park 155000)
- Same policy (tapeLiveAH.txt 3784 entries, bound 160200). G 155000 rc=0 (big-stack). HW ref 155289 parks, 160400 frames (160000 fell 111 short; lesson: ref frames = G nmis + ~500).
- VERIFIED: cmp6s.py 155000/1 (same accepted transient). AG set gzipped (fallback kept). AI launched (tape 4004 entries, bound 169500; G 164000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAI verified 164000/1; 8192 drivers live; frontier park 164000)
- Same policy (tapeLiveAI.txt 4004 entries, bound 169500). G 164000 rc=0 (big-stack). HW ref 164348 parks, 169700 frames.
- VERIFIED: cmp6s.py 164000/1 (same accepted transient). AH set gzipped (fallback kept).
- DRIVERS: tape cap 4096->8192 in g4_loop19x.c + trace_park2x.c, rebuilt -O1 (-O2 OOMs under current memory pressure). Smoke-proven byte-identical on full AI rerun.
- AJ launched with new drivers (tape 4222 entries, bound 178800; G 173000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAJ verified 173000/1; frontier park 173000)
- Same policy (tapeLiveAJ.txt 4222 entries, bound 178800; first line on 8192 drivers). G 173000 rc=0 (big-stack). HW ref 173423 parks, 179000 frames.
- VERIFIED: cmp6s.py 173000/1 (same accepted transient). AI set gzipped (fallback kept). AK launched (tape 4442 entries, bound 188100; G 182000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAK verified 182000/1; frontier park 182000)
- Same policy (tapeLiveAK.txt 4442 entries, bound 188100). G 182000 rc=0 (big-stack). HW ref 182286 parks, 188200 frames.
- VERIFIED: cmp6s.py 182000/1 (same accepted transient). AJ set gzipped (fallback kept). AL launched (tape 4666 entries, bound 197400; G 191000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAL verified 191000/1; frontier park 191000)
- Same policy (tapeLiveAL.txt 4666 entries, bound 197400). G 191000 rc=0 (big-stack). HW ref 191263 parks, 197500 frames.
- VERIFIED: cmp6s.py 191000/1 (same accepted transient). AK set gzipped (fallback kept). AM launched (tape 4882 entries, bound 206700; G 200000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAM verified 200000/1; frontier park 200000)
- Same policy (tapeLiveAM.txt 4882 entries, bound 206700). G 200000 rc=0 (big-stack). HW ref 200267 parks, 206800 frames.
- VERIFIED: cmp6s.py 200000/1 (same accepted transient). AL set gzipped (fallback kept). AN launched (tape 5104 entries, bound 216000; G 209000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAN verified 209000/1; frontier park 209000)
- Same policy (tapeLiveAN.txt 5104 entries, bound 216000). G 209000 rc=0 (big-stack). HW ref 209234 parks, 216000 frames.
- VERIFIED: cmp6s.py 209000/1 (same accepted transient). AM set gzipped (fallback kept). AO launched (tape 5324 entries, bound 225300; G 218000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAO verified 218000/1; frontier park 218000)
- Same policy (tapeLiveAO.txt 5324 entries, bound 225300). G 218000 rc=0 (big-stack). HW ref 218270 parks, 225300 frames.
- VERIFIED: cmp6s.py 218000/1 (same accepted transient). AN set gzipped (fallback kept). AP launched (tape 5544 entries, bound 234600; G 227000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAP verified 227000/1; frontier park 227000)
- Same policy (tapeLiveAP.txt 5544 entries, bound 234600). G 227000 rc=0 (big-stack). HW ref 227162 parks, 234500 frames.
- VERIFIED: cmp6s.py 227000/1 (same accepted transient). AO set gzipped (fallback kept). AQ launched (tape 5764 entries, bound 243900; G 236000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAQ verified 236000/1; frontier park 236000)
- Same policy (tapeLiveAQ.txt 5764 entries, bound 243900). G 236000 rc=0 (big-stack). HW ref 236220 parks, 243900 frames.
- VERIFIED: cmp6s.py 236000/1 (same accepted transient). AP set gzipped (fallback kept). AR launched (tape 5986 entries, bound 253200; G 245000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAR verified 245000/1; frontier park 245000)
- Same policy (tapeLiveAR.txt 5986 entries, bound 253200). G 245000 rc=0 (big-stack). HW ref 245190 parks, 253100 frames.
- VERIFIED: cmp6s.py 245000/1 (same accepted transient). AQ set gzipped (fallback kept). AS launched (tape 6202 entries, bound 262500; G 254000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAS verified 254000/1; frontier park 254000)
- Same policy (tapeLiveAS.txt 6202 entries, bound 262500). G 254000 rc=0 (big-stack). HW ref 254154 parks, 262300 frames.
- VERIFIED: cmp6s.py 254000/1 (same accepted transient). AR set gzipped (fallback kept). AT launched (tape 6426 entries, bound 271800; G 263000).
- NOTE: 245000-254000 segment had zero new rooms (all revisits). Next: steer probes at 500+park repeat rooms. Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAT verified 263000/1; frontier park 263000)
- Same policy (tapeLiveAT.txt 6426 entries, bound 271800). G 263000 rc=0 (big-stack). HW ref 263117 parks, 271600 frames.
- VERIFIED: cmp6s.py 263000/1 (same accepted transient). AS set gzipped (fallback kept). AU launched (tape 6646 entries, bound 281100; G 272000).
- Recon: ascii.py renders rooms as text; side-view cave rooms confirmed. Next: sigscan full line for unknown chr/bank combos (dungeon transitions). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAU verified 272000/1; LEFT-PROBE line AV launched)
- Same policy (tapeLiveAU.txt 6646 entries, bound 281100). G 272000 rc=0 (big-stack). HW ref 272119 parks, 280900 frames.
- VERIFIED: cmp6s.py 272000/1 (same accepted transient). AT set gzipped (fallback kept).
- BREAKTHROUGH ANALYSIS: full-line sigscan proves 272k parks never left known room signatures - policy provably cannot reach dungeon. Pad map: bit0=A first, so 42=Left+B. AV adds Left+B 100f holds/1000f (tape 7404 entries, bound 290400; G 281000). Watch AV sigscan for new chr/bank combos. Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAV 281000 verified w/ 12 same-signature transients; STORY SCREENS FOUND)
- Left-probe policy (tapeLiveAV.txt 7404 entries, bound 290400). G 281000 rc=0 (big-stack). HW ref 281500 parks, 292400 frames.
- VERIFIED: cmp6s.py 281000 common / 12 differing, all byte-identical accepted transient at 24000f spacing. Benign (isolated, immediate re-convergence).
- BREAKTHROUGH: chr1604/1605/1607 story sequence reached via leftward movement (11 visits, ~23104-park period, first park 28296). Renders confirm text pages + frog. Resume = side-view gate room. Next: identify trigger room, probe past story. AW launched (tape 7642 entries, bound 299700; G 290000). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAW verified 290000/12-benign; frontier park 290000)
- Left-probe policy (tapeLiveAW.txt 7642 entries, bound 299700). G 290000 rc=0 (big-stack). HW ref 290448 parks, 301700 frames.
- VERIFIED: cmp6s.py 290000 common / 12 same-signature. AV set gzipped (fallback kept). AX launched (tape 7932 entries, bound 311000; G 299000). Story sequence recurs (left probes working). Dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAX verified 299000/13-benign; 16384 drivers live)
- Left-probe policy (tapeLiveAX.txt 7932 entries, bound 311000). G 299000 rc=0 (big-stack). HW ref 299396 parks, 311000 frames.
- VERIFIED: cmp6s.py 299000 common / 13 same-signature (13th = frame 300141, confirmed identical via targeted check). AW set gzipped (fallback kept).
- DRIVERS: tape cap 16384, -O1 rebuilt, smoke-proven identical. AY launched on new drivers (tape 8174 entries, bound 320400; G 308000). Story sequence recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAY verified 308000/13-benign; frontier park 308000)
- Left-probe policy (tapeLiveAY.txt 8174 entries, bound 320400). G 308000 rc=0 (big-stack). HW ref 308340 parks, 320300 frames.
- VERIFIED: cmp6s.py 308000 common / 13 same-signature (13th = f300141 confirmed). AX set gzipped (fallback kept). AZ launched (tape 8412 entries - exceeds old 8192 cap, 16384 drivers required; bound 329700; G 317000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveAZ verified 317000/14-benign; frontier park 317000)
- Left-probe policy (tapeLiveAZ.txt 8412 entries, bound 329700; needs 16384 drivers). G 317000 rc=0 (big-stack). HW ref 317351 parks, 329700 frames.
- VERIFIED: cmp6s.py 317000 common / 14 same-signature (300141 + 324141 confirmed targeted; series extends predictively). AY set gzipped (fallback kept). BA launched (tape 8652 entries, bound 339000; G 326000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBA verified 326000/14-benign; frontier park 326000)
- Left-probe policy (tapeLiveBA.txt 8652 entries, bound 339000). G 326000 rc=0 (big-stack). HW ref 326285 parks, 339000 frames.
- VERIFIED: cmp6s.py 326000 common / 14 same-signature. AZ set gzipped (fallback kept). BB launched (tape 8890 entries, bound 348300; G 335000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBB verified 335000/14-benign; frontier park 335000)
- Left-probe policy (tapeLiveBB.txt 8890 entries, bound 348300). G 335000 rc=0 (big-stack). HW ref 335419 parks, 348500 frames.
- VERIFIED: cmp6s.py 335000 common / 14 same-signature. BA set gzipped (fallback kept). BC launched (tape 9130 entries, bound 357600; G 344000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBC verified 344000/15-benign; frontier park 344000)
- Left-probe policy (tapeLiveBC.txt 9130 entries, bound 357600). G 344000 rc=0 (big-stack). HW ref 344404 parks, 357800 frames.
- VERIFIED: cmp6s.py 344000 common / 15 same-signature (extras confirmed). First verify attempt LMK-killed under device memory pressure; rerun clean. BB set gzipped (fallback kept). BD launched (tape 9366 entries, bound 366900; G 353000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBD verified 353000/15-benign; frontier park 353000)
- Left-probe policy (tapeLiveBD.txt 9366 entries, bound 366900). G 353000 rc=0 (big-stack). HW ref 353309 parks, 367000 frames.
- VERIFIED: cmp6s.py 353000 common / 15 same-signature. BC set gzipped (fallback kept). BE launched (tape 9608 entries, bound 376200; G 362000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBE verified 362000/16-benign; frontier park 362000)
- Left-probe policy (tapeLiveBE.txt 9608 entries, bound 376200). G 362000 rc=0 (big-stack). HW ref 362319 parks, 376400 frames.
- VERIFIED: cmp6s.py 362000 common / 16 same-signature (4 extras confirmed). BD set gzipped (fallback kept). BF launched (tape 9846 entries, bound 385500; G 371000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBF verified 371000/16-benign; frontier park 371000)
- Left-probe policy (tapeLiveBF.txt 9846 entries, bound 385500). G 371000 rc=0 (big-stack). HW ref 371287 parks, 385700 frames.
- VERIFIED: cmp6s.py 371000 common / 16 same-signature. BE set gzipped (fallback kept). BG launched (tape 10084 entries, bound 394800; G 380000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBG verified 380000/16-benign; frontier park 380000)
- Left-probe policy (tapeLiveBG.txt 10084 entries, bound 394800). G 380000 rc=0 (big-stack). HW ref 380226 parks, 395000 frames.
- VERIFIED: cmp6s.py 380000 common / 16 same-signature. BF set gzipped (fallback kept). BH launched (tape 10322 entries, bound 404100; G 389000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBH verified 389000/17-benign; frontier park 389000)
- Left-probe policy (tapeLiveBH.txt 10322 entries, bound 404100). G 389000 rc=0 (big-stack). HW ref 389242 parks, 404400 frames.
- VERIFIED: cmp6s.py 389000 common / 17 same-signature (5 extras confirmed). BG set gzipped (fallback kept). BI launched (tape 10564 entries, bound 413400; G 398000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBI verified 398000/17-benign; frontier park 398000)
- Left-probe policy (tapeLiveBI.txt 10564 entries, bound 413400). G 398000 rc=0 (big-stack). HW ref 398225 parks, 413700 frames.
- VERIFIED: cmp6s.py 398000 common / 17 same-signature. BH set gzipped (fallback kept). BJ launched (tape 10798 entries, bound 422700; G 407000). Story visit ~398k in progress at frontier; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBJ verified 407000/18-benign; frontier park 407000)
- Left-probe policy (tapeLiveBJ.txt 10798 entries, bound 422700). G 407000 rc=0 (big-stack). HW ref 407170 parks, 423000 frames.
- VERIFIED: cmp6s.py 407000 common / 18 same-signature (6 extras confirmed). BI set gzipped (fallback kept). BK launched (tape 11040 entries, bound 432000; G 416000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBK verified 416000/18-benign; frontier park 416000)
- Left-probe policy (tapeLiveBK.txt 11040 entries, bound 432000). G 416000 rc=0 (big-stack). HW ref 416210 parks, 432400 frames.
- VERIFIED: cmp6s.py 416000 common / 18 same-signature. BJ set gzipped (fallback kept). BL launched (tape 11278 entries, bound 441300; G 425000). Story recurs; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBL verified 425000/18-benign; frontier park 425000)
- Left-probe policy (tapeLiveBL.txt 11278 entries, bound 441300). G 425000 rc=0 (big-stack). HW ref 425098 parks, 441600 frames.
- VERIFIED: cmp6s.py 425000 common / 18 same-signature. BK set gzipped (fallback kept). BM launched (tape 11516 entries, bound 450600; G 434000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBM verified 434000/19-benign; frontier park 434000)
- Left-probe policy (tapeLiveBM.txt 11516 entries, bound 450600). G 434000 rc=0 (big-stack). HW ref 434094 parks, nmis=450096.
- VERIFIED: cmp6s.py 434000 common / 19 same-signature (7 extras confirmed). BL set gzipped (fallback kept). BN launched (tape 11756 entries, bound 459900; G 443000). Story recurs on schedule; dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBN verified 443000/19-benign; frontier park 443000)
- Left-probe policy (tapeLiveBN.txt 11756 entries, bound 459900). G 443000 rc=0 (big-stack, nmis=459316). HW ref 443165 parks, 460400 frames.
- VERIFIED: cmp6s.py 443000 common / 19 same-signature (7 extras confirmed). BM set gzipped (fallback kept). BO launched (tape 11996 entries, bound 469200; G 452000). Story visit at parks 421050-422656; next due ~445.8k (inside BO window); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBO verified 452000/20-benign; frontier park 452000)
- Left-probe policy (tapeLiveBO.txt 11996 entries, bound 469200). G 452000 rc=0 (big-stack, nmis=468664). HW ref 452088 parks, 469700 frames.
- VERIFIED: cmp6s.py 452000 common / 20 same-signature (8 extras confirmed incl 468141). BN set gzipped (fallback kept). BP launched (tape 12230 entries, bound 478500; G 461000). Story visit 12 at parks 444154-445760 (period 23104 exact); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBP verified 461000/20-benign; frontier park 461000)
- Left-probe policy (tapeLiveBP.txt 12230 entries, bound 478500). G 461000 rc=0 (big-stack, nmis=477918). HW ref 461124 parks, 479000 frames.
- VERIFIED: cmp6s.py 461000 common / 20 same-signature (8 extras confirmed incl 468141). BO set gzipped (fallback kept). BQ launched (tape 12474 entries, bound 487800; G 470000). No story visit in 452k-461k (next due ~468.9k, inside BQ window); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBQ verified 470000/20-benign; frontier park 470000)
- Left-probe policy (tapeLiveBQ.txt 12474 entries, bound 487800). G 470000 rc=0 (big-stack, nmis=487212). HW ref 470101 parks, 488300 frames.
- VERIFIED: cmp6s.py 470000 common / 20 same-signature (8 extras confirmed incl 468141). BP set gzipped (fallback kept). BR launched (tape 12712 entries, bound 497100; G 479000). Story visit 13 ends park 468864 (period 23104 exact); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBR verified 479000/21-benign; frontier park 479000)
- Left-probe policy (tapeLiveBR.txt 12712 entries, bound 497100). G 479000 rc=0 (big-stack, nmis=496601). HW ref 479098 parks, 497700 frames.
- VERIFIED: cmp6s.py 479000 common / 21 same-signature (9 extras confirmed incl 492141). BQ set gzipped (fallback kept). BS launched (tape 12948 entries, bound 506400; G 488000). No story visit in 470k-479k (next due ~492.0k, inside BS window); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBS verified 488000/21-benign; frontier park 488000)
- Left-probe policy (tapeLiveBS.txt 12948 entries, bound 506400). G 488000 rc=0 (big-stack, nmis=505952). HW ref 488036 parks, 507000 frames.
- VERIFIED: cmp6s.py 488000 common / 21 same-signature (9 extras confirmed incl 492141). BR set gzipped (fallback kept). BT launched (tape 13186 entries, bound 515700; G 497000). No story visit in 479k-488k (next due ~492.0k, inside BT window); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBT verified 497000/21-benign; frontier park 497000)
- Left-probe policy (tapeLiveBT.txt 13186 entries, bound 515700). G 497000 rc=0 (big-stack, nmis=515275). HW ref 497084 parks, 516400 frames.
- VERIFIED: cmp6s.py 497000 common / 21 same-signature (9 extras confirmed incl 492141). BS set gzipped (fallback kept). BU launched (tape 13426 entries, bound 525000; G 506000). Story visit 14 ends park 491968 (period 23104 exact); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBU verified 506000/22-benign; frontier park 506000)
- Left-probe policy (tapeLiveBU.txt 13426 entries, bound 525000). G 506000 rc=0 (big-stack, nmis=524586). HW ref 506062 parks, 525700 frames.
- VERIFIED: cmp6s.py 506000 common / 22 same-signature (10 extras confirmed incl 516141). BT set gzipped (fallback kept). BV launched (tape 13664 entries, bound 534300; G 515000). No story visit in 497k-506k (next due ~515.1k, inside BV window); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBV verified 515000/22-benign; frontier park 515000)
- Left-probe policy (tapeLiveBV.txt 13664 entries, bound 534300). G 515000 rc=0 (big-stack, nmis=533884). HW ref 515037 parks, 535000 frames.
- VERIFIED: cmp6s.py 515000 common / 22 same-signature (10 extras confirmed incl 516141). BU set gzipped (fallback kept). BW launched (tape 13904 entries, bound 543600; G 524000). Story visit 15 in progress at frontier (visit spans ~513.5k-515.1k); dungeon/crab with control NOT yet reached.

## Status 2026-11-10 (LiveBW verified 524000/23-benign; frontier park 524000)
- Left-probe policy (tapeLiveBW.txt 13904 entries, bound 543600). G 524000 rc=0 (big-stack, nmis=543258). HW ref 525147 parks (extended trace, FRAMES 545500).
- VERIFIED: cmp6s.py 524000 common / 23 same-signature (11 extras confirmed incl 540141). BV set gzipped (fallback kept). BX launched (tape 14140 entries, bound 552900; G 533000). Story visit 15 completes park 515072 (period 23104 exact); dungeon/crab with control NOT yet reached.
- RUNBOOK CHANGE: FRAMES rule now G nmis + 1500 (was +1000); no-NMI deficit ~1100 and growing. First short trace (FRAMES +1042) missed 53 parks; extended trace used.
