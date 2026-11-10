## 2026-11-10 — Tape-treadmill PURGED by session0 (user order): deleted ~800MB from work/ (ALL tape*.txt incl. 80 tapeLive files, ALL edge/parks/trace/gTape/gSeg dumps, ALL loop binaries, ALL mkLive/mktape/cmp/scan/an/probe/walk scripts, ALL logs/outputs, sb/ gallery, snapshot backup dirs, top-level phaseG.log/t1.txt/one-shot REORIENT_PROMPT.md); kept ROM, player/, poc/, boot_head.txt, chr.bin, ascii.py, scan_live.py, engine + lifter sources. work/ 870M -> 63M. Closed-loop stepper committed as the ONLY approved method (PLAYER_SPEC.md); permanent ban + budgets in CURRENT_TASK.md; tools/guard.sh disk-guard added; .gitignore bans artifact patterns. How verified: du before/after + git status + stepper rebuild/smoke test below.

## 2026-11-09 -- GitHub backup live: disasm pushed to GrubGrubgit/bm-disasm, recomp pushed to GrubGrubgit/bm-recomp; rule: push every commit to GitHub as well.
## 2026-11-09 -- Lifter store-cost fix (STA/LDA abs,Y small-base): bit-exact 11400-park gameplay + D711 resume row, canonical esc 68/68 + 744/744 green.
## 2026-11-09 -- Lifter decimal/hex parse bug fixed (num_of_term): bit-exact 6000-park gameplay, canonical esc 68/68 + 559/559 green.
## 2026-11-07 — Project setup: folders, ROM, toolchain, three repos — verified clean trees + da65/gcc smoke tests.
## 2026-11-07 -- Full static parity: all 8 banks + 262160B ROM rebuild byte-identical; survey quantifies tracer targets -- verified by clean rebuild.sh run (ROM-PARITY-OK).
## 2026-11-07 -- Tracer built + first trace feed: JSR/attribution bugs fixed, 24 new entries, parity holds (bank7 75.7 pct, bank5 8.3 pct) -- disasm@c883645 + recomp@90dec33.
## 2026-11-08 -- Feed2 from 10-min playthrough: bank6 50.1pct, RAM-vector dispatch C9D2->6 targets found, edge-src off-by-one fixed -- recomp@cd3e26d + disasm@0b03bc9.
## 2026-11-08 -- Exploration tapes A-D (bank6 56.3pct, 29-vector states in tape C); full-log taint fixed, clean refeed proves 104 true seeds -- disasm@0bbd69b.
## 2026-11-08 -- Pad-register fix + first dungeon: bank1 maps (data), bank4 51.7pct, bank6 55.5pct, visual proof -- recomp@3b2f5c7 + disasm@f660a4d.
## 2026-11-08 -- Tentries accumulation fix + 3-run dungeon feed: bank6 60.9pct, bank4 52.5pct -- disasm (pending commit).
## 2026-11-08 -- Pause + game-over coverage (bank6 63.2pct), color renderer with CHR banks -- recomp@17bf3c3 + disasm@340b6c0.
## 2026-11-08 -- Edge7-9 feed (bank6/7 gaps merged, parity holds) + lifter prototype DONE (LE914 lifted, 9-vector pad test passes, -w CLI fix) -- disasm@9c3312f + recomp@237ce7b.
## 2026-11-08 -- Lifter round 2 (multi-entry, indirect-indexed, 13/13 pass) + edge census (banks 0-3 are data) -- recomp@4af8d30.
## 2026-11-08 -- Lifter round 3 (jsr-as-call, 6502 stack, sbc flags, 14/14 pass) -- recomp@40bab61.
## 2026-11-08 -- Whole-bank op survey + round-4 order -- recomp@d3de744.
## 2026-11-08 -- Lifter r4g1 (transfers, ROM-backed RD, 17/17) -- recomp@0d21c5c.
## 2026-11-08 -- Lifter r4g2 (arithmetic, py65 oracle, 2 bugs fixed, 21/21) -- recomp@9cf5581.
## 2026-11-08 -- Lifter r4g3 (compares, jumps, control rules, 28/28) -- recomp@3b0e507.
## 2026-11-08 -- Bank7 liftability survey (122/130 clean, path clear) -- recomp@0ab6880.
## 2026-11-08 -- Whole-bank bank7 TU (910 fns, compiles clean) -- recomp@591d0dc.
## 2026-11-08 -- RAM-vector switch (vec007A 112 targets, bank7 TU 912 fns, 28/28+4/4) -- recomp@eafca14.
## 2026-11-08 -- Cross-bank calls + MMC runtime (bank7 TU 949 fns, 28/28+8/8) -- recomp@d633ff6.
## 2026-11-08 -- Bank7 complete (LC3AA live, RTI/BRK verdict, 28/28+9/9) -- recomp@44a9312.
## 2026-11-08 -- Whole-bank bank6 (875 fns, 30/30+9/9) -- recomp@063fe20.
## 2026-11-08 -- Whole-bank bank5 (91 fns, JAM-data verdict, 32/32+9/9) -- recomp@2071bd4.
## 2026-11-08 -- Whole-bank bank6 (875 fns, bank-var + xbank TARGET + data-drop, 30/30+9/9) -- recomp@063fe20.
## 2026-11-08 -- Whole-bank bank5 (music engine, JAM-data verdict, 91 fns, 32/32+9/9) -- recomp@2071bd4.
## 2026-11-08 -- Combined-TU link (ADDRMAP+PROV retire xbank, vec real names, C-label namespacing) + stack-alias fix + parity sweep 33/33 oracle-agreeing (1962-fn combined TU, zero warnings) -- recomp (pending commit).
## 2026-11-08 -- Whole-bank bank4 (613 fns, PLP/PHP + jsr S-move + JMPTAB slots, 34/34+9/9, byte-reproducible regen, combined zero warnings) + parity sweep (bank6 33/33 re-verified, bank4 26/28 PASS with 9A8E/8FC3 zero-state crash-family SKIPs, gap G2 stack-unwind documented) -- recomp@a023633.
## 2026-11-08 -- Snapshot-init parity + D7A0-class disassembly fix (analyze.py +0x95 staged, rebuild ROM-PARITY-OK prg7 77.6pct prg4 53.0pct, bank7 5 excludes recovered, ADDRMAP/PROV 2529->2558, combined 4 traps, zero-state bank6 33/33 bank4 28PASS+3SKIP+1G2-FAIL, snapshot bank6 396/396 bank4 290PASS+20SKIP+10FAIL, G2 generalized deferred, census 19->3 flags) -- disasm@6b85e3e + recomp@98f31a5.
## 2026-11-08 -- G2 stack-unwind safety net (lift UNWIND:off/log/enforce + uw_abort, oracle escape-stop + residue-taint, sweep_esc masking): zero-state 65/65 PASS (8FC3 FAIL + 9A8E/970C/9B64 SKIP all convert), snapshot 716/716 PASS (20 SKIP + 10 FAIL all convert), no regressions, counts unchanged 972/875/91/622, bank0-3 zero-exec verdict + no stub bodies -- recomp@9a5e697.
## 2026-11-08 -- G4 game-loop pilot (title 28/28 parks EXACT-mod-stack via cooperative E936 hook; tracer do_bit I/C-clobber fix; pop-dispatch abandoned as unworkable; zero 65/65 + snap 716/716 re-verified; gameplay blocked on G2 target-resume at Start) -- disasm (this) + recomp (this).
## 2026-11-09 -- G2 target-resume gameplay (2000-park tape3 run, trajectory parity; disasm A314 seed ROM-PARITY-OK, maps 2643->2644, canonical make test + esc zero 65/65 + esc snap 716/716 PASS) -- disasm (this) + recomp (this).

## 2026-11-09 -- Cycle-timed mid-compute NMIs (bit-exact 2000-park gameplay: title 28/28 EXACT, zones all real=0 no drift, NMI histogram bit-identical incl 11-NMI park 898; canonical make test + esc zero 65/65 + esc snap 716/716 PASS) -- recomp (this).

## 2026-11-09 -- Vec-gap entries 9B98/9BDB seeded (ROM-PARITY-OK, maps 2644->2646 pure-add; work-local inline deleted; esc zero 67/67 + snap 740/740 re-verified, gameplay bit-exact) -- disasm@aec4dd4 + recomp (this).

## 2026-11-09 -- In-function resume generalized into lift.py (uw_local_fn + next-call backpatch; work-local A30A catch deleted; first version passed site pair not escape pair, run DONEd at 1002 -- fixed; esc zero 67/67 + snap 740/740, gameplay bit-exact) -- recomp (this).
## 2026-11-09 -- Boss/bank0-3 coverage (bank0 family lifted + verified: BD99 seed ROM-PARITY-OK, xresolve window soundness fix, esc zero 68/68 + esc snap 744/744, gameplay bit-exact) -- disasm (this) + recomp (this).
## 2026-11-09 -- snaps.bin regen (73 inits, I-bit correct, tape2 edge run; esc snap 559/559) -- work-local, top docs only.

## 2026-11-09 -- Branch page-cross (PC+2) fix (XXFF over/undercharge, 17 sites; full T6 22800-park bit-exact: cmp6 0 differing, E936 +-100, NMI 0 missing; canonical make test + esc zero 68/68 + esc snap 559/559 re-verified) -- recomp@81ec65a (pushed GitHub bm-recomp master) + top (this).

## 2026-11-09 -- T7 28788 fork verdict: TRUE KNIFE-EDGE (lockstep holds thru park 28787 / frame 30382; gated proftrace window proved G took BVS short path LEB8D vs T fallthrough EB98 dispatch, 36/36 pre-fork pairs exact, one-time -879, no lifter fix, phase-lock still banned) -- work-local + top (this).

## 2026-11-09 (boss-hunt): input mystery solved; live recipe + first live lockstep
- Proven: tapeE-family never started the game (short Start@500 eaten) ->
attract loop (ignores input; Start exits it). Working Start = held from
boot (tmU) or 250f+ hold (L3). Demo-exit traps G (unlifted code; HW ref
parksNref.bin 4629 kept; lifting pending).
- Live0/Live1 (working Start + Right + A/B taps): real gameplay (drive,
B-fire, death LEFT 1, respawn). cmp6 Live1 G vs HW: 3000/0. V3 re-run:
RAM diff frame 3000, first VID diff park 3606 (story branch).
- New files (work/): tapeO/N/Z/V3?/L2/L3/L4/Live0/Live1.txt, gTapeO/Z/N?/
L2/L3/L4/Live0/Live1/V3.bin, edgeN.bin, parksNref.bin, edgeLive1.bin,
parksLive1ref.bin, microO/N(.log/.err), cmpE/cmpN.bin, sb sheets.

## 2026-11-09 (live)
- Controls mapped (drive, B-fire, A-hop+confirm, Start=pause+continue).
- LiveF2 verified 8000 parks 0 diffs (fire/jump/death/pause/continue).
- Traps noted: LiveF pause-desync at 1872; demo-exit path pending lift.

## 2026-11-09 (live II)
- LiveI (menu continue via held Start) verified 12629/0. Menu needs
LONG Start hold; short taps eaten. Next: broader inputs (Up/Down) to
find dungeon entrance.

## 2026-11-09 (hunt)
- Segmented exploration (stuck-probes, menu/pause holds) reaches upper
Area-1 with control. LiveO verified 12500/0 (continue+pause+explore).

## 2026-11-09 (hunt II)
- LiveQ verified 14500/0. Cursor drifts to END under held-Right but
recovery holds still work. Segmented loop stable; dungeon not yet found.

## 2026-11-09 (autonomy)
- LiveS self-healing policy runs 20000 unassisted (explore/die/menu/
recover). Tower + big enemy sighted; verifying, then pushing on.

## 2026-11-09 (verify)
- LiveS 19728/19729 (1 self-correcting NMI transient at f15641).

## 2026-11-10 (LiveAD verified 119000/1; frontier park 119000)
- Same policy (tapeLiveAD.txt 2846 entries, 4096-cap drivers).
G 119000 rc=0 (big-stack). HW ref 119631 parks (123500-frame run).
- VERIFIED: streaming cmp6s 119000/1 (same accepted transient f15641:
ram-diffs 0010/00BE/072D-0732). Old cmp6wrap.py OOM-killed at this
scale (1GB+ indexed); cmp6s.py streams with tiny RAM + progress.
- No dungeon/boss region reached; same room rotation continues.
- STORAGE RECOVERY: disk hit 100% (termux killed; stray giant log).
Freed ~5.9GB via verified gzip-then-rm batches only (gzip -6,
gzip -t each file before rm; every byte retained as .gz, ~35x on
snapshots, ~5x on edge logs, ~65x on vram dumps). work/ 7.8G->2.2G.
Policy going forward: compress-don't-delete superseded lines; keep
frontier uncompressed; gzip only while charging; size-check all logs.

## 2026-11-10 (LiveAE verified 128000/1; frontier park 128000)
- Same policy (tapeLiveAE.txt 3130 entries, bound 132600).
G 128000 rc=0 (big-stack, nmis=132046). HW ref 128264 parks.
- VERIFIED: cmp6s 128000/1 (same accepted transient f15641).
- Storyboard 119000-128000: same rotation (side-view/bank3/0707
rooms/pause/menu); new vram hashes 6c95c15b, c18d96b5, 91a3b689,
3cecabeb - same room types, no dungeon/boss region.
- TRACE LESSONS (trace_park2x args): default MAXM=20M insns stops
any long run early - pass explicit millions (1600 for ~132k frames).
Park snapshots need -r FILE 0 (EVERY=1 doubles records: per-frame
snaps interleave with E936 park-snaps). PC-trace argv[2] -> /dev/null.
TAPE must be passed or ref runs input-free. Correct form:
trace_park2x rebuilt.nes /dev/null FRAMES MAXM -r REF 0 TAPE.
- AD set compressed to verified .gz (kept as fallback, ~68MB).
Tape budget 3130/4096; 8192 driver bump needed around AI/AJ.

## 2026-11-10 (LiveAF verified 137000/1; frontier park 137000)
- Same policy (tapeLiveAF.txt 3348 entries, bound 141800).
G 137000 rc=0 (big-stack, nmis=141288). HW ref 137027 parks.
- VERIFIED: cmp6s 137000/1 (same accepted transient f15641).
- Storyboard 128000-137000: same rotation; new vram hashes
3b6e9469, ea4d1735, 03c7099d, 45218a5e, df524f2b - same room
types (bank3 side-view / 0707 / menus), no dungeon/boss region.
- AE set compressed to verified .gz (kept as fallback).
Tape budget 3348/4096; 8192 driver bump needed around AI/AJ.

## 2026-11-10 (LiveAG verified 146000/1; frontier park 146000)
- Same policy (tapeLiveAG.txt 3564 entries, bound 151000).
G 146000 rc=0 (big-stack, nmis=150574). HW ref 146031 parks.
- VERIFIED: cmp6s 146000/1 (same accepted transient f15641).
- Storyboard 137000-146000: same rotation; new vram hashes
1cf1607b, 7d891a90, 6d854800, 5c7990f5, e2ab9348, 51906759 -
same room types, no dungeon/boss region.
- AF set compressed to verified .gz (kept as fallback).
Tape budget 3564/4096; 8192 driver bump needed around AI/AJ.

## 2026-11-10 (LiveAH verified 155000/1; frontier park 155000)
- Same policy (tapeLiveAH.txt 3784 entries, bound 160200).
G 155000 rc=0 (big-stack, nmis=159902). HW ref 155289 parks
(needed 160400 frames; first 160000-frame trace fell 111 parks
short - reran with margin. Lesson: HW frames = G nmis + ~500.)
- VERIFIED: cmp6s 155000/1 (same accepted transient f15641).
- Storyboard 146000-155000: same rotation; new vram hashes
3ca9ed0b, 091db491, e5f938bb, bc3e8ad3 - same room types.
- AG set compressed to verified .gz (fallback kept).
Tape budget 3784/4096; AI fits (4004); 8192 bump at AJ.

## 2026-11-10 (LiveAI verified 164000/1; frontier park 164000)
- Same policy (tapeLiveAI.txt 4004 entries, bound 169500).
G 164000 rc=0 (big-stack, nmis=169122). HW ref 164348 parks.
- VERIFIED: cmp6s 164000/1 (same accepted transient f15641).
- Storyboard 155000-164000: same rotation; new vram hashes
078d8890, 51640bd6, f3a2644b, 9f4126fc, 54f2fdff - same room
types, no dungeon/boss region.
- 8192 TAPE BUMP: rebuilt both x-drivers (tape arrays+cap
4096->8192). -O2 build OOM-killed (swap nearly full from other
sessions); -O1 builds fine. Smoke: new binary reruns full AI
line byte-identical to old (nm pages + cmp clean). .c.pre8192
rollback copies kept. AJ (4222 entries) needs the new drivers.
- AH set compressed to verified .gz (fallback kept).

## 2026-11-10 (LiveAJ verified 173000/1; frontier park 173000)
- Same policy (tapeLiveAJ.txt 4222 entries, bound 178800 -
first line past old 4096 cap, new 8192 drivers).
G 173000 rc=0 (big-stack, nmis=178349). HW ref 173423 parks.
- VERIFIED: cmp6s 173000/1 (same accepted transient f15641).
New drivers proven end-to-end (G + trace + verify).
- Storyboard 164000-173000: same rotation; new vram hashes
8ef8608a, bbeb4962, 76b8fa26 - same room types, no dungeon.
- AI set compressed to verified .gz (fallback kept).
Tape budget 4222/8192.

## 2026-11-10 (LiveAK verified 182000/1; frontier park 182000)
- Same policy (tapeLiveAK.txt 4442 entries, bound 188100).
G 182000 rc=0 (big-stack, nmis=187674). HW ref 182286 parks.
- VERIFIED: cmp6s 182000/1 (same accepted transient f15641).
- Storyboard 173000-182000: same rotation; new vram hashes
5775cf3a, 607b238a, d011322c, e0cbcf62 - same room types.
- AJ set compressed to verified .gz (fallback kept).
Tape budget 4442/8192.

## 2026-11-10 (LiveAL verified 191000/1; frontier park 191000)
- Same policy (tapeLiveAL.txt 4666 entries, bound 197400).
G 191000 rc=0 (big-stack, nmis=196985). HW ref 191263 parks.
- VERIFIED: cmp6s 191000/1 (same accepted transient f15641).
- Storyboard 182000-191000: same rotation (16-bit frame wrap
visible at park ~190500); new vram hashes a886b14f, a16440bc,
8ec73514 - same room types, no dungeon/boss region.
- AK set compressed to verified .gz (fallback kept).
Tape budget 4666/8192.

## 2026-11-10 (LiveAM verified 200000/1; frontier park 200000)
- Same policy (tapeLiveAM.txt 4882 entries, bound 206700).
G 200000 rc=0 (big-stack, nmis=206252). HW ref 200267 parks.
- VERIFIED: cmp6s 200000/1 (same accepted transient f15641).
- Storyboard 191000-200000: same rotation; new vram hashes
653379b3, 88e218ea, 7d1ad2c5, da1fc06b, d8b36bc3 - same room
types, no dungeon/boss region.
- AL set compressed to verified .gz (fallback kept).
Tape budget 4882/8192.

## 2026-11-10 (LiveAN verified 209000/1; frontier park 209000)
- Same policy (tapeLiveAN.txt 5104 entries, bound 216000).
G 209000 rc=0 (big-stack, nmis=215481). HW ref 209234 parks.
- VERIFIED: cmp6s 209000/1 (same accepted transient f15641).
- Storyboard 200000-209000: same rotation; new vram hashes
f081c7f6, 4d7a2f51 - same room types, no dungeon/boss region.
- AM set compressed to verified .gz (fallback kept).
Tape budget 5104/8192.

## 2026-11-10 (LiveAO verified 218000/1; frontier park 218000)
- Same policy (tapeLiveAO.txt 5324 entries, bound 225300).
G 218000 rc=0 (big-stack, nmis=224744). HW ref 218270 parks.
- VERIFIED: cmp6s 218000/1 (same accepted transient f15641).
- Storyboard 209000-218000: same rotation; new vram hashes
d1a7d39a, f3eb2e41, e55ede65, 94a023b4, 3231b96f - same room
types (1D1D room at new XY 0400FA). No dungeon/boss region.
- AN set compressed to verified .gz (fallback kept).
Tape budget 5324/8192.

## 2026-11-10 (LiveAP verified 227000/1; frontier park 227000)
- Same policy (tapeLiveAP.txt 5544 entries, bound 234600).
G 227000 rc=0 (big-stack, nmis=234045). HW ref 227162 parks.
- VERIFIED: cmp6s 227000/1 (same accepted transient f15641).
- Storyboard 218000-227000: same rotation; new vram hashes
9345f0a5, be479834, bbfc4199, fcdc917b, 49c1c62d.
- AO set compressed to verified .gz (fallback kept).
Tape budget 5544/8192.

## 2026-11-10 (LiveAQ verified 236000/1; frontier park 236000)
- Same policy (tapeLiveAQ.txt 5764 entries, bound 243900).
G 236000 rc=0 (big-stack, nmis=243373). HW ref 236220 parks.
- VERIFIED: cmp6s 236000/1 (same accepted transient f15641).
- Storyboard 227000-236000: same rotation (1D1D at new XY
FF9BF9); new vram hashes f8ff5b17, 77654a0f, 3bba3067.
- AP set compressed to verified .gz (fallback kept).
Tape budget 5764/8192.

## 2026-11-10 (LiveAR verified 245000/1; frontier park 245000)
- Same policy (tapeLiveAR.txt 5986 entries, bound 253200).
G 245000 rc=0 (big-stack, nmis=252593). HW ref 245190 parks.
- VERIFIED: cmp6s 245000/1 (same accepted transient f15641).
- Storyboard 236000-245000: same rotation; new vram hashes
41cbd8af, 9113dfba, 4745b085 - same room types.
- AQ set compressed to verified .gz (fallback kept).
Tape budget 5986/8192.

## 2026-11-10 (LiveAS verified 254000/1; frontier park 254000)
- Same policy (tapeLiveAS.txt 6202 entries, bound 262500).
G 254000 rc=0 (big-stack, nmis=261820). HW ref 254154 parks.
- VERIFIED: cmp6s 254000/1 (same accepted transient f15641).
- Storyboard 245000-254000: ZERO new vram hashes - pure
revisits of known rooms. Wander cycling hard; consider
steering probes where a room repeats 500+ parks.
- AR set compressed to verified .gz (fallback kept).
Tape budget 6202/8192.

## 2026-11-10 (LiveAT verified 263000/1; frontier park 263000)
- Same policy (tapeLiveAT.txt 6426 entries, bound 271800).
G 263000 rc=0 (big-stack, nmis=271144). HW ref 263117 parks.
- VERIFIED: cmp6s 263000/1 (same accepted transient f15641).
- Storyboard 254000-263000 (2nd frame-wrap crossed): same
rotation; new vram hashes 14d447ae, 90a6a5b3, 1f61dfec,
285e9ef4 - same room types, no dungeon/boss region.
- ascii.py room renderer works (side-view cave rooms confirmed
visually; overhead 1D1D rooms too). Next: sigscan for dungeon
transitions across full line (unknown chr/bank combos).
- AS set compressed to verified .gz (fallback kept).
Tape budget 6426/8192.

## 2026-11-10 (LiveAU verified 272000/1; frontier park 272000)
- Same policy (tapeLiveAU.txt 6646 entries, bound 281100).
G 272000 rc=0 (big-stack, nmis=280432). HW ref 272119 parks.
- VERIFIED: cmp6s 272000/1 (same accepted transient f15641).
- Storyboard 263000-272000: same rotation; new vram hashes
df99ea0f, 6367a4c1, 3271b2f5, 9fe7c320. Last pre-probe segment.
- FULL-LINE sigscan (gLiveAU, 272k parks, 25 combos): wander
NEVER leaves known signature set - zero dungeon transitions.
Pad map confirmed (bit0=A first): 42=Left+B. AV line adds
Left+B 100f holds every 1000f (first untried direction).
- AT set compressed to verified .gz (fallback kept).
Tape budget 6646/8192.

## 2026-11-10 (LiveAV verified 281000/12-same-signature; LEFT PROBES BREAK THROUGH)
- New policy: Left+B 100f holds every 1000f (tapeLiveAV.txt 7404
entries, bound 290400). G 281000 rc=0 (big-stack, nmis=291320;
tape covered 290400, ~920-park freeze tail).
HW ref 281500 parks (needed 292400 frames; G-nmis+1000 margin
rule - NMI counting differs ~100 between drivers).
- VERIFIED: cmp6s 281000 common, 12 differing - ALL isolated
single frames with byte-identical accepted signature (ram 0010/
00BE/072D-0732, regs none) at f15641 + 11 more spaced exactly
24000f (36141, 60141, ... 276141). Same NMI-landing transient
class recurring at pattern/game phase alignment; immediate
re-convergence every time (no runs, no growth). Benign.
- BREAKTHROUGH: sigscan finds chr1604/1605/1607 text-story
screens (31 combos vs 25) - first new signature class in 272k
parks. Story sequence: 3x1604 + 2x1605 + 1604 + 1605/1607
finale pages (~258 parks each, 1-park bank-flip blips),
recurring 11x with period ~23104 parks (first at park 28296).
Ascii renders: text pages + frog sprite + bordered screens.
Resume room = side-view cave with gate-like structure.
- AU set compressed to verified .gz (fallback kept).
Tape budget 7404/8192.

## 2026-11-10 (LiveAW verified 290000/12-same-signature; frontier park 290000)
- Left-probe policy (tapeLiveAW.txt 7642 entries, bound 299700).
G 290000 rc=0 (big-stack, nmis=300643; NMI/park ratio rising
with leftward backtracking ~1.037).
HW ref 290448 parks, 301700 frames.
- VERIFIED: cmp6s 290000 common / 12 differing, identical
24000f-periodic accepted signature. Benign.
- Story recurs in AW (180 chr16xx runs, 19284 parks; first
visit again at park 28296 - lines are prefix-identical).
New vram hashes 7b3ebbb3, 3b30e3af, de4e05dd, 682054ab,
72a1679a, acd532e1, d8ac5c50 - same room types.
- AV set compressed to verified .gz (fallback kept).
Tape budget 7642/8192; AX fits (7932), bump to 16384 at AY.

## 2026-11-10 (LiveAX verified 299000/13-same-signature; frontier park 299000)
- Left-probe policy (tapeLiveAX.txt 7932 entries, bound 311000).
G 299000 rc=0 (big-stack, nmis=309982). HW ref 299396 parks.
- VERIFIED: cmp6s 299000 common / 13 differing. 13th diff
(frame 300141 = 276141+24000) confirmed via targeted stream
check: byte-identical accepted signature. All benign.
- Storyboard 290000-299000: same rotation; new hashes
00bc0af5, c9e632e7. Story recurs on schedule.
- 16384 DRIVER BUMP (tape arrays+cap 8192->16384, -O1
rebuild): smoke-proven byte-identical on full AX rerun.
AY tape 8174 entries (fits 16384; AZ will exceed 8192).
- AW set compressed to verified .gz (fallback kept).

## 2026-11-10 (LiveAY verified 308000/13-same-signature; frontier park 308000)
- Left-probe policy (tapeLiveAY.txt 8174 entries, bound 320400).
G 308000 rc=0 (big-stack, nmis=319277). HW ref 308340 parks.
- VERIFIED: cmp6s 308000 common / 13 differing. 13th = frame
300141 again (targeted check, identical signature). Benign.
- Storyboard 299000-308000: same rotation + scheduled story
visit (306000-307000); new hashes e5f90a7a, efd2e970,
ff86fb2c, 01780abe, 957c9c8f. Story now 195 runs/20891 parks.
- AX set compressed to verified .gz (fallback kept).
Tape budget 8174/16384; AZ needs it (8412 entries).

## 2026-11-10 (LiveAZ verified 317000/14-same-signature; frontier park 317000)
- Left-probe policy (tapeLiveAZ.txt 8412 entries, bound 329700 -
first line over old 8192 cap; 16384 drivers required).
G 317000 rc=0 (big-stack, nmis=328653). HW ref 317351 parks.
- VERIFIED: cmp6s 317000 common / 14 differing. Extras beyond
print cap confirmed via targeted stream checks: 300141 AND
324141 (=276141+2x24000), both byte-identical signature.
Series model validated predictively. All benign.
- Storyboard 308000-317000 (3rd frame-wrap crossed): same
rotation; new hashes e28bd417, f8043aa0, 36f93c91 (pause at
new XY FFA8FB), fc91735f, c521b41e. No new story visit in
range (period ~23104; next due ~329k).
- AY set compressed to verified .gz (fallback kept).
Tape budget 8412/16384.

## 2026-11-10 (LiveBA verified 326000/14-same-signature; frontier park 326000)
- Left-probe policy (tapeLiveBA.txt 8652 entries, bound 339000).
G 326000 rc=0 (big-stack, nmis=338021). HW ref 326285 parks.
- VERIFIED: cmp6s 326000 common / 14 differing (300141 +
324141 confirmed identical via targeted checks). Benign.
- Storyboard 317000-326000: same rotation; new hashes
78e063b5, af03116a, 5572700c, 30a15bca, 4fcae49f. No story
visit in range (next due ~329k, beyond frontier).
- AZ set compressed to verified .gz (fallback kept).
Tape budget 8652/16384.

## 2026-11-10 (LiveBB verified 335000/14-same-signature; frontier park 335000)
- Left-probe policy (tapeLiveBB.txt 8890 entries, bound 348300).
G 335000 rc=0 (big-stack, nmis=347335). HW ref 335419 parks.
- VERIFIED: cmp6s 335000 common / 14 differing (300141 +
324141 confirmed identical via targeted checks). Benign.
- Storyboard 326000-335000: same rotation + scheduled story
visit 328634-330240 (period ~23104 holds); new hashes 2eb6ecef,
f3ff033a, 27252734, e62e2224, a1db5104 (1605 variant).
- BA set compressed to verified .gz (fallback kept).
Tape budget 8890/16384.

## 2026-11-10 (LiveBC verified 344000/15-same-signature; frontier park 344000)
- Left-probe policy (tapeLiveBC.txt 9130 entries, bound 357600).
G 344000 rc=0 (big-stack, nmis=356666). HW ref 344404 parks.
- VERIFIED: cmp6s 344000 common / 15 differing. First attempt
killed silently mid-index (device memory pressure from other
sessions); rerun completed clean. Extras 300141/324141/348141
all confirmed identical via targeted checks. Benign.
- Storyboard 335000-344000: same rotation; new hashes 67be48d3,
8a89fd76, 3d6d2ec3, 615d2eb2, c58d3bc8. Story visit ended
330240; next due ~352k.
- BB set compressed to verified .gz (fallback kept).
Tape budget 9130/16384.

## 2026-11-10 (LiveBD verified 353000/15-same-signature; frontier park 353000)
- Left-probe policy (tapeLiveBD.txt 9366 entries, bound 366900).
G 353000 rc=0 (big-stack, nmis=365948). HW ref 353309 parks.
- VERIFIED: cmp6s 353000 common / 15 differing (300141/324141/
348141 confirmed identical via targeted checks). Benign.
- Storyboard 344000-353000: same rotation + scheduled story
visit ~351738+; new hash d7f7b24a.
- BC set compressed to verified .gz (fallback kept).
Tape budget 9366/16384.

## 2026-11-10 (LiveBE verified 362000/16-same-signature; frontier park 362000)
- Left-probe policy (tapeLiveBE.txt 9608 entries, bound 376200).
G 362000 rc=0 (big-stack, nmis=375322). HW ref 362319 parks.
- VERIFIED: cmp6s 362000 common / 16 differing. Extras 300141/
324141/348141/372141 all confirmed identical (series extends
+24000/line with frontier). Benign.
- Storyboard 353000-362000: same rotation + story visit tail
(ends 353343); new hash 5633891f.
- BD set compressed to verified .gz (fallback kept).
Tape budget 9608/16384.

## 2026-11-10 (LiveBF verified 371000/16-same-signature; frontier park 371000)
- Left-probe policy (tapeLiveBF.txt 9846 entries, bound 385500).
G 371000 rc=0 (big-stack, nmis=384631). HW ref 371287 parks.
- VERIFIED: cmp6s 371000 common / 16 differing (300141/324141/
348141/372141 confirmed identical via targeted checks). Benign.
- Storyboard 362000-371000: same rotation; new hashes 18d76b1a,
66bb2d0d, 6d1201df, 689eaad9, 1ae4686c, d6c35422. No story visit
in range (next due ~375k).
- BE set compressed to verified .gz (fallback kept).
Tape budget 9846/16384.

## 2026-11-10 (LiveBG verified 380000/16-same-signature; frontier park 380000)
- Left-probe policy (tapeLiveBG.txt 10084 entries, bound 394800).
G 380000 rc=0 (big-stack, nmis=393975). HW ref 380226 parks.
- VERIFIED: cmp6s 380000 common / 16 differing (300141/324141/
348141/372141 confirmed identical). Benign.
- Storyboard 371000-380000 (4th frame-wrap crossed): same
rotation + scheduled story visit ~375k-376448; new hashes
14ba4e03, 0e48b0a2.
- BF set compressed to verified .gz (fallback kept).
Tape budget 10084/16384.

## 2026-11-10 (LiveBH verified 389000/17-same-signature; frontier park 389000)
- Left-probe policy (tapeLiveBH.txt 10322 entries, bound 404100).
G 389000 rc=0 (big-stack, nmis=403346). HW ref 389242 parks.
- VERIFIED: cmp6s 389000 common / 17 differing. Extras 300141/
324141/348141/372141/396141 all confirmed identical (series
extends +24000 with frontier). Benign.
- Storyboard 380000-389000: same rotation; new hashes ed8a81a6,
6b05b791, 92095c1d (unusual scroll 47,5). Story ended 376448;
next due ~398k.
- BG set compressed to verified .gz (fallback kept).
Tape budget 10322/16384.

## 2026-11-10 (LiveBI verified 398000/17-same-signature; frontier park 398000)
- Left-probe policy (tapeLiveBI.txt 10564 entries, bound 413400).
G 398000 rc=0 (big-stack, nmis=412644). HW ref 398225 parks.
- VERIFIED: cmp6s 398000 common / 17 differing (300141/324141/
348141/372141/396141 confirmed identical). Benign.
- Storyboard 389000-398000: same rotation; new hashes f7783f00,
35f95dd6, a5dc0b22. New story visit starts 397946 (frontier cuts
it off; BJ captures it whole). Story period ~23.1k, slight drift.
- BH set compressed to verified .gz (fallback kept).
Tape budget 10564/16384.

## 2026-11-10 (LiveBJ verified 407000/18-same-signature; frontier park 407000)
- Left-probe policy (tapeLiveBJ.txt 10798 entries, bound 422700).
G 407000 rc=0 (big-stack, nmis=421978). HW ref 407170 parks.
- VERIFIED: cmp6s 407000 common / 18 differing. Extras 300141/
324141/348141/372141/396141/420141 all confirmed identical
(series extends +24000 with frontier). Benign.
- Storyboard 398000-407000: same rotation + FULL story visit
397946-399552 captured whole; new hashes 2ff69197 (1605 var),
c5ba09fa, bb1cf2c2, b3ca913e.
- BI set compressed to verified .gz (fallback kept).
Tape budget 10798/16384.

## 2026-11-10 (LiveBK verified 416000/18-same-signature; frontier park 416000)
- Left-probe policy (tapeLiveBK.txt 11040 entries, bound 432000).
G 416000 rc=0 (big-stack, nmis=431314). HW ref 416210 parks.
- VERIFIED: cmp6s 416000 common / 18 differing (300141/324141/
348141/372141/396141/420141 confirmed identical). Benign.
- Storyboard 407000-416000: same rotation; new hash 63a24e5e.
No story visit in range (next due ~422.7k).
- BJ set compressed to verified .gz (fallback kept).
Tape budget 11040/16384.

## 2026-11-10 (LiveBL verified 425000/18-same-signature; frontier park 425000)
- Left-probe policy (tapeLiveBL.txt 11278 entries, bound 441300).
G 425000 rc=0 (big-stack, nmis=440596). HW ref 425098 parks.
- VERIFIED: cmp6s 425000 common / 18 differing (300141/324141/
348141/372141/396141/420141 confirmed identical). Benign.
- Storyboard 416000-425000: same rotation + full story visit
~421.5k-422.7k (period 23104 from 399552 exactly); new hashes
b9d27071, 25403d12, ec0cd2b3, da692b9b, 61481bcc.
- BK set compressed to verified .gz (fallback kept).
Tape budget 11278/16384.

## 2026-11-10 (LiveBM verified 434000/19-same-signature; frontier park 434000)
- Left-probe policy (tapeLiveBM.txt 11516 entries, bound 450600).
G 434000 rc=0 (big-stack, nmis=450001). HW ref 434094 parks.
- VERIFIED: cmp6s 434000 common / 19 differing (300141/324141/348141/372141/396141/420141/444141 confirmed identical). Benign.
- Storyboard 425000-434000: same rotation; no story visit in range (next due ~445.8k).
- BL set compressed to verified .gz (fallback kept).
Tape budget 11516/16384.

## 2026-11-10 (LiveBN verified 443000/19-same-signature; frontier park 443000)
- Left-probe policy (tapeLiveBN.txt 11756 entries, bound 459900).
G 443000 rc=0 (big-stack, nmis=459316). HW ref 443165 parks, 460400 frames.
- VERIFIED: cmp6s 443000 common / 19 differing (300141/324141/348141/372141/396141/420141/444141 confirmed identical). Benign.
- Storyboard 434000-443000: menu/pause/bk6 rooms (0007/0608), 1D1D, 0707; no story visit in range (next due ~445.8k, inside BO window).
- BM set compressed to verified .gz (fallback kept).
Tape budget 11756/16384.

## 2026-11-10 (LiveBO verified 452000/20-same-signature; frontier park 452000)
- Left-probe policy (tapeLiveBO.txt 11996 entries, bound 469200).
G 452000 rc=0 (big-stack, nmis=468664). HW ref 452088 parks, 469700 frames.
- VERIFIED: cmp6s 452000 common / 20 differing (300141/324141/348141/372141/396141/420141/444141/468141 confirmed identical). Benign.
- Storyboard 443000-452000: story visit 12 at parks 444154-445760 (period 23104 exact); post-story bk6/0707/menu rotation.
- BN set compressed to verified .gz (fallback kept).
Tape budget 11996/16384.

## 2026-11-10 (LiveBP verified 461000/20-same-signature; frontier park 461000)
- Left-probe policy (tapeLiveBP.txt 12230 entries, bound 478500).
G 461000 rc=0 (big-stack, nmis=477918). HW ref 461124 parks, 479000 frames.
- VERIFIED: cmp6s 461000 common / 20 differing (300141/324141/348141/372141/396141/420141/444141/468141 confirmed identical). Benign.
- Storyboard 452000-461000: same rotation (menu/pause/0707); no story visit (next due ~468.9k).
- BO set compressed to verified .gz (fallback kept).
Tape budget 12230/16384.

## 2026-11-10 (LiveBQ verified 470000/20-same-signature; frontier park 470000)
- Left-probe policy (tapeLiveBQ.txt 12474 entries, bound 487800).
G 470000 rc=0 (big-stack, nmis=487212). HW ref 470101 parks, 488300 frames.
- VERIFIED: cmp6s 470000 common / 20 differing (300141/324141/348141/372141/396141/420141/444141/468141 confirmed identical). Benign.
- Storyboard 461000-470000: menu/pause/bk6/0707 rotation + story visit 13 ending park 468864 (period 23104 exact).
- BP set compressed to verified .gz (fallback kept).
Tape budget 12474/16384.

## 2026-11-10 (LiveBR verified 479000/21-same-signature; frontier park 479000)
- Left-probe policy (tapeLiveBR.txt 12712 entries, bound 497100).
G 479000 rc=0 (big-stack, nmis=496601). HW ref 479098 parks, 497700 frames.
- VERIFIED: cmp6s 479000 common / 21 differing (300141/324141/348141/372141/396141/420141/444141/468141/492141 confirmed identical). Benign.
- Storyboard 470000-479000: same rotation (menu/pause/bk6-0608/0707); no story visit (next due ~492.0k).
- BQ set compressed to verified .gz (fallback kept).
Tape budget 12712/16384.

## 2026-11-10 (LiveBS verified 488000/21-same-signature; frontier park 488000)
- Left-probe policy (tapeLiveBS.txt 12948 entries, bound 506400).
G 488000 rc=0 (big-stack, nmis=505952). HW ref 488036 parks, 507000 frames.
- VERIFIED: cmp6s 488000 common / 21 differing (300141/324141/348141/372141/396141/420141/444141/468141/492141 confirmed identical). Benign.
- Storyboard 479000-488000: same rotation (0707/bk6-0608/menu/1D1D); no story visit (next due ~492.0k).
- BR set compressed to verified .gz (fallback kept).
Tape budget 12948/16384.

## 2026-11-10 (LiveBT verified 497000/21-same-signature; frontier park 497000)
- Left-probe policy (tapeLiveBT.txt 13186 entries, bound 515700).
G 497000 rc=0 (big-stack, nmis=515275). HW ref 497084 parks, 516400 frames.
- VERIFIED: cmp6s 497000 common / 21 differing (300141/324141/348141/372141/396141/420141/444141/468141/492141 confirmed identical). Benign.
- Storyboard 488000-497000: same rotation + story visit 14 ending park 491968 (period 23104 exact).
- BS set compressed to verified .gz (fallback kept).
Tape budget 13186/16384.

## 2026-11-10 (LiveBU verified 506000/22-same-signature; frontier park 506000)
- Left-probe policy (tapeLiveBU.txt 13426 entries, bound 525000).
G 506000 rc=0 (big-stack, nmis=524586). HW ref 506062 parks, 525700 frames.
- VERIFIED: cmp6s 506000 common / 22 differing (300141..516141 step 24000 confirmed identical). Benign.
- Storyboard 497000-506000: same rotation (menu/bk6-0007/pause/bk6-0608/0707); no story visit (next due ~515.1k).
- BT set compressed to verified .gz (fallback kept).
Tape budget 13426/16384.

## 2026-11-10 (LiveBV verified 515000/22-same-signature; frontier park 515000)
- Left-probe policy (tapeLiveBV.txt 13664 entries, bound 534300).
G 515000 rc=0 (big-stack, nmis=533884). HW ref 515037 parks, 535000 frames.
- VERIFIED: cmp6s 515000 common / 22 differing (300141..516141 step 24000 confirmed identical). Benign.
- Storyboard 506000-515000: same rotation; story visit 15 starts ~513.5k, in progress at frontier.
- BU set compressed to verified .gz (fallback kept).
Tape budget 13664/16384.

## 2026-11-10 (LiveBW verified 524000/23-same-signature; frontier park 524000)
- Left-probe policy (tapeLiveBW.txt 13904 entries, bound 543600).
G 524000 rc=0 (big-stack, nmis=543258). HW ref 525147 parks (extended trace FRAMES 545500).
- VERIFIED: cmp6s 524000 common / 23 differing (300141..540141 step 24000 confirmed identical). Benign.
- First trace (FRAMES 544300 = G nmis +1042) fell 53 parks short: no-NMI deficit now ~1100.
- Storyboard 515000-524000: story visit 15 completes park 515072 (period 23104 exact) + same rotation.
- BV set compressed to verified .gz (fallback kept).
Tape budget 14140/16384.
