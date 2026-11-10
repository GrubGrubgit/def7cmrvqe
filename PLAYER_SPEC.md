# Blaster Master Player Harness - Build Spec (2026-11-10)

## 0. Why this exists (read once)
The Live-letter treadmill (AT..BX, +9000 parks/letter, full-trace dumps) is CANCELLED by user order.
It filled the phone (15GB -> 3GB; sibling session deleted 10.8GB of regenerable traces with user approval).
It also never learned to play: its own sigscan proved the fixed left-probe policy cannot reach new rooms,
and it ran the same policy 250k+ parks further anyway. New goal: a CLOSED-LOOP player harness -
observe state, choose inputs, step, observe again - with savestates, so this agent can LEARN to play
(dungeon with control) instead of diffing blind tapes. This spec is the build order.

## 1. Goals and non-goals
- G1: Step the lifted engine interactively: run N frames with a chosen pad mask, get state back.
- G2: Savestates: save/load numbered slots, instant retry (die, reload, vary inputs).
- G3: Tiered observation: cheap text every step, full pixels only when needed.
- G4: Disk-bounded by construction: no trace files, ever. Budgets in section 7.
- NON-GOAL: no parity proofs, no oracle compares, no new Live letters, no .bin archives.
- NON-GOAL: no Android/X11/GUI in the agent loop. Optional human dashboard is section 8.

## 2. Verified building blocks (all on this device, all tested 2026-11-10)
- work/g4_loop19x[.c] - LIVE driver (tape cap 16384, -O1). 600 parks in seconds. THIS is your engine base.
- work/g4_loop[.c] - STALE, DO NOT USE (wedges at C978). Only useful as a PATTERN reference:
  it returns to the driver after every park via alarm/siglongjmp (run_pending). Copy that pattern, not the binary.
- work/combined_g4h.c + work/dispatch_g4.c - lifted banks linked into the driver. Rebuild with -O1
  (-O2 OOMs under memory pressure; -O0 fallback if the build dies).
- Snapshot record = 4160 bytes: ram[0:2048], vram[2048:4096], footer[4096:4160] =
  pal[0:32], scx, scy, reg2000, chr0, chr1, mmc_ctrl, 0x36/0xE9 marker, A, X, Y, S, P, swbank, frame_lo, frame_hi.
- recomp/tools/trace/snap2png.py SNAP PARK OUT.png work/chr.bin - pure-stdlib 256x240 renderer
  (background + all 64 OAM sprites). Verified visually: real side-view room. No dependencies.
- work/ascii.py SNAP PARK - 64x60 text room render. Fits in one exec output. Your navigation eyes.
- work/scan_live.py SNAP LO HI STEP - one line per park: park, frame, B7 mode, bank, chr, XY regs,
  scroll, vram-md5. The vram-md5 IS the room id (reuse the old sigscan idea as your novelty signal).
- work/poc/PIPELINE.md + work/poc/gallery/ - PoC notes and rendered proof frames left by the sibling session.
- work/tmU.txt, work/tapeLive1.txt - working boot recipes. Live1 head: Start held 0-315, release,
  then directional play. Start-forever HANGS the title. B7 byte 00 means title/boot, not gameplay.
- Pad mask bits (hex): 01=A 02=B 04=Select 08=Start 10=Up 20=Down 40=Left 80=Right. Example 42=Left+B.
- Proven headless shot recipe (for the optional dashboard only):
  chromium-browser --headless=new --no-sandbox --disable-gpu --screenshot=shot.png --window-size=1280,800 URL

## 3. Architecture: stepper daemon + command FIFO + per-park return to driver
Why a daemon: the lifted game runs as native C with a native call stack. A flat 4160-byte snapshot
captures all NES state but NOT the native stack, so cross-exec resume-by-snapshot cannot re-enter mid-game.
The fix is the old g4_loop.c pattern: at every park boundary, longjmp back out to the driver loop
(native stack unwinds; ALL game state now sits in ram/vram/regs), handle one command, re-enter fresh.
Driver-visible boundary = save/load point. Slots persist as flat files so a daemon restart costs one reboot.
- Copy work/g4_loop19x.c to work/player/stepper.c (new file, old driver untouched).
- Replace the run-to-target main loop with a command loop reading lines from player/cmd.fifo:
  boot | step FRAMES PADMASK | save SLOT | load SLOT | slots | state | png PATH [PARK] | ascii [PARK] | quit
- Park hook: in the G4_advance position, dump the frame record to a per-command temp (NOT a kept file),
  then siglongjmp to the driver loop instead of counting to a far target.
- Re-entry: initial entry is b7_entry_F23B. Continuation entry after a load (the post-NMI park-loop entry,
  b7_LE93A in the old driver) must be found in the combined sources by grepping who follows NMI fire
  in the E936 loop. Verify by test A3 below; if the first guess wedges, the log line names the site.
- result.json (overwritten per command): {ok, cmd, parks, frame, b7, bank, chr, x, y, s, scroll, room, msg}.
  room = vram md5 first 8 hex. Compute room in C (md5 of vram) or shell out to scan_live.py - your call.
- latest.png (overwritten): rendered on png commands only, via an in-C port of snap2png.py logic
  (CHR data: load work/chr.bin at boot; palette table copy from snap2png.py). Pixels stay out of the
  default path: state/ascii answer most questions for free.

## 4. Observation tiers (hard rule: cheapest tier that answers the question)
- T0 every command: result.json one-liner (park/frame/B7/room/scroll). Bytes. Free.
- T1 navigation: ascii command, 64x60 chars to stdout. Sees walls, ladders, doors, open paths.
- T2 vision on demand ONLY: png command, then view via exec base64 (fits the 200KB cap) into read_image.
  Trigger on: room id never seen, stuck-suspect (same room 3+ segments), boss/door/text tiles, B7 change.
- NEVER dump traces, nmilogs, uwlogs, per-park files. If a debug need arises, one temp file, read it,
  delete it in the same command batch.

## 5. Savestate discipline (this is the Metroid trick - retries beat scripts)
- 8 slots max, each one 4160-byte snapshot + small meta (park, frame, tape-pos, note).Slots dir: work/player/slots/.
- Always save BEFORE a risky segment (door, jump, boss, death-suspect). On death/menu-trap: load, vary ONE input.
- Slot 0 = known-good boot-into-gameplay (Live1 head). Never overwrite slot 0 except to improve boot.
- Determinism check: load slot, step same segment twice -> identical result.json (except wall-clock). If not,
  stop and report: the engine has uncaptured state (find it: likely mmc shift regs or pad_pos - both are
  driver-side and must be saved in the slot meta).

## 6. First closed-loop mission (do this before ANY exploration)
- M1: boot with Live1 head, step until B7 leaves 00. Expect gameplay mode. Save slot 0. png once, view it:
  you must SEE the tank in a room. If B7 stays 00 or output wedges, the continuation entry is wrong -
  fix it before anything else. No exploration without a seen tank.
- M2: from slot 0, three 300-frame segments (Right held; Right+A taps; Up held at any ladder-like ascii).
  Log T0 lines to work/player/log.jsonl (ONE line per segment, append). Confirm rooms change and B7 stays game.
- M3: report: boot recipe used, continuation entry name, three segment outcomes, disk used by work/player
  (must be under 5MB), and what you will try next (doors need Up; dungeon is the goal, control required).
- Definition of done for the harness: M1+M2+M3 green + a second session-readable paragraph in CURRENT_TASK.md.

## 7. Retention and disk guard (violations stop work immediately)
- work/player budget: 5MB total (slots ~40KB, logs KBs, latest.png KBs, binaries outside the count).
- No *.bin snapshot archives, no *.gz, no nmilog/uwlog, no run/trace logs. Ever. One temp snapshot per command max.
- Disk guard: every command batch starts with df check; if device free under 6GB, do not launch any run -
  report instead. (The phone filled to 3GB once; user approval is required for any write over 100MB.)
- Keep forever: tapes, mk scripts, cmp/scan outs, disasm/ + recomp/ repos, docs, work/chr.bin, work/snaps*.bin.

## 8. Build and test
- Build: gcc -O1 -o player/stepper player/stepper.c (needs the combined sources on the include path exactly
  as g4_loop19x.c uses them). If OOM/LMK-killed, retry -O0. Byte-check the driver first: rebuild UNMODIFIED
  19x and rerun 600 parks of the Live1 head, cmp against the old recipe result (must be identical parks).
- Acceptance, in order (stop at first red):
  A1 rebuilt-19x 600-park run matches known-good output.
  A2 stepper boots Live1 head, B7 leaves 00, slot 0 saves.
  A3 load slot 0 + step 300 twice -> identical result.json.
  A4 ascii shows non-empty room; png renders and matches ascii layout.
  A5 work/player under 5MB after A1-A4; device free space unchanged within noise.
- Then M1-M3. Then play: new-room-first policy (prefer inputs that change the room id; Up at doors/ladders;
  record dead rooms; menu traps get Start-hold recovery per the old notes).

## 9. Prohibitions
- No new Live letters, no full-length tapes, no oracle compares, no trace.c runs over 5000 frames
  without user approval. The parity era is OVER; its verdicts (cmp*.out) are kept as history.
- Do not touch SM / SuperMetroidRecomp / supermetroid-disasm paths (another agent's project).
- Do not touch the stale work/g4_loop binary except reading its source as a pattern.
- Do not rewrite history: append to CURRENT_TASK.md and CHANGELOG.md, newest entry on top of CHANGELOG.
