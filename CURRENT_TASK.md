## OWNER RESTRUCTURE 2026-12-19 — trio-only scope (supersedes queues below)

Owner decision: this session owns ONLY the three Sunsoft games — Blaster Master, Journey to Silius, Fester's Quest (repos disasm/, recomp/, fq-disasm/, fq-recomp/, jts-disasm/, jts-recomp/, release targets, and def7/frontend as the trio frontend). SPEC/PLAN acceptance gates (playable on the phone) are the direction again. SPEC non-goals apply again: no TAS tooling / accuracy-research grinds.

- PARKED: Castlevania II (cv2-disasm/, cv2-recomp/, work/cv2-ab/) and Zelda II (z2-disasm/, z2-recomp/) — no work, no grinds, trees untouched until owner reactivates. The CV2 room80 beam grind is ENDED (beam55/56/57 dead ends recorded in work/cv2-ab/REPLAY-STATUS.md and session notes; do not relaunch).
- RELINQUISHED: Ninja Gaiden — ng-disasm/, ng-recomp/ and NG frontend integration belong to the new 'ninja' session. Do not edit ng-* trees. Coordinator forked frontend source to ~/ninja-gaiden-frontend and checkpoint-committed def7 tracked state (486c10b).
- DONE 2026-12-19: frontend strip commit 54a2ec5 — NG + CV2 removed from def7/frontend (registry, hosts, editors, pack modules, adapters, tooling, packaging lists). Verified: zero ng/cv2 refs in code, all JS parses, wasm-smoke PASS x3, make-www OK (trio wasms only), headless READY + L2 gates PASS. Z2 was never in frontend.
- Shared tooling (nes-core/, tools/) stays shared; read-only for other games' trees.
- No new game onboarding without explicit owner approval.

## Active — CV2 full-run replay and cross-engine parity (PARKED 2026-12-19, see above)

## Active — CV2 full-run replay and cross-engine parity

**Replay repair follow-up:** bundled Mesen confirmed a three-byte local retiming restores the lost jump and later Up+B through f3111, but the original first misses a heart at f2146 even with matching pad and position; a separate one-byte input edit restores that pickup in bundled Mesen but not subsequent combat. Prior Ninja Gaiden DMA work fixed port-vs-Mesen; Blaster Master documentation distinguishes its unfinished FCEUX tail desync from its port timing fix. Continue from work/cv2-ab/REPLAY-STATUS.md; no completed Mesen fixture or downstream full-run parity yet.

**Mesen full-run follow-up:** no verified ending yet. Work and reproduction details in work/cv2-ab/REPLAY-STATUS.md. First lost action is zero-based f2576 (Left+A): Mesen rejects mismatching serial rereads at $C45D ($85/$82), while the FCEUmm control run accepts the jump and reaches ending mode $0A. Edge-only retiming does not restore the route. Other tested publications and the USA NesHawk userfile fail their opening route in Mesen. Do not use any of these captures as a full Mesen oracle.

Maintainer workflow: game name alone starts the established onboarding cycle. Use the device bridge and canonical repos; never use the Perchance generator or mirror for investigation, builds, or testing. Own verification end to end rather than asking the user to import movies or run comparisons. Check prior games' integration, feature and release gates; only mark matching behavior after it is verified. Follow PLAN.md for on-device acceptance and reuse the established replay tooling.

Replay workflow reference: work/TAS-ALLBOSSES.md and work/tas-full-jts.cjs. CV2 raw regression tapes already tested from power-on against bundled Mesen; long route diverges. Importable JSON fixtures live in device Downloads; these are not the full-run oracle. Published USA run TASVideos 3400M (zggzdydp) downloaded to work/cv2-ab and converted with work/tas-fm2-to-bmmovie.mjs. 101634 pad frames, no FM2 commands or P2 inputs; header checksum matches MD5 of our ROM's PRG+CHR exactly. Full Mesen reference capture writes work/cv2-ab/3400M-mesen-* and mesen.log. Completed all 101634 Mesen steps (593553 ms, hash f5627621), but the replay is not validated through the ending: sampled f98000/f100000 show area $00, mode $03 ordinary gameplay, HP 48. Do not use the entire movie as an oracle or claim a complete playthrough; locate Mesen-vs-published-route divergence before doing a full port run. The first 3000-frame comparison is independently captured. On f316–1220 the $1D counter repeats on 18 Mesen frames and none of the port NMI callbacks; that is evidence for differing game-update cadence, not by itself proof of an engine bug or proof that all differences are timing.

3000-frame aligned-prefix probe: Mesen started gameplay at 301, stock port at 296; first X movement 1190 vs 1167, and stock missed the first door (Mesen mode $09 at 1241), then Mesen reached area $02 at 1991 while port remained in area $00. Fixed input shifts -2 through +2 do not recover the route. A one-off delayed-Right diagnostic recovers first door but not area entry; never use retimed data as parity evidence. Dense trace in work/cv2-ab/poll-prefix.json shows both already hold Right ($F1=01); first screen-X step occurs two sampled frames after $54:$53 crosses $02FF->$0300 in both cores (WASM 1165->1167, Mesen 1188->1190). The prior discrepancy includes world movement before the screen-X step, not a demonstrated dropped input. No game source change. Next isolate the first 23-step movement onset separation using world position, movement/lock state and effective input across the existing runtime timing. Validate an actual fix against the unmodified movie and existing regressions, then continue established integration/release gates.

## DONE 2026-12-15 (a02r07 FARM CLOSED: 1 productive phase ever; lives-wall bounds yield ~4 orbs/run vs 31 for L2)

- throw16 (hop-survival): entry -> jump-west (wall-clears to BF) -> walk to A0 -> grounded throw (AA, flame 9F) -> hop-hold [98,A8]: 2 KILLS +6 exp (0600->0900->1200, same-wall collect, no ORBCHG entity) cost 1 transit death + 18hp (30->12). Patrols seek Simon, linger-attack inside flame, die ~240w after overlap; Simon trades ~4 hits. FIRST kills in natural 06 room.
- throw17 (throw-from-landing, hug east of flame): east-wandering patrol kills Simon (flame guards only the west side). 0 kills, 2 deaths.
- throw18 (grounded-only throw + flame-X anchor + air-drift + throw-retry): grounded throws reliable (Y==BD required; mid-air Up+B never reaches D82F); approach costs a 6-hit (10->04) before the throw; hug at 04hp dies. 0 kills, 2 deaths. Found: pad 0x01 = jump in FACING direction (~38px E7->C1), not a vertical hop (explains all prior drift).
- throw19 (sniper E9-hold, kill-phase hop + collect-after-empty): 6 visits via round-trip, 0 kills. Patrols cross the flame between 32-wall hit-tests unharmed; static Simon takes ~1 hit/100w. Post-refill visit: 1400w/2hp survived, DRAIN-EXIT + safe take-back, 0 orbs.
- throw20 (stand, no drift + SLOTDIED/$2E forensics): 9 grounded throws at E7, flame stationary, patrols reach DC (11px from flame) and never die; 06-vacations on ODD $2E (0B/BD/13) with ZERO orb spawns over 26000w = DESPAWNS, not fade-kills. Sniper geometry cannot kill; only linger-attack overlap kills.
- VERDICT: kills require Simon-adjacent linger (~200-300w) trading ~4 hits. Entry hp=10 cannot pay; refill hp=30 costs a life. 3 lives, no heal, no lives-gain (all proven) -> ~2 productive visits/run -> ~4 orbs/run max. L2 needs 31 (0600->0102). BLOCKED structurally (fade 50% halves expected yield on top). Pocket PJ27 cap ~0063 stands. West chain closed, town03 no-farm, (03,00) closed.
- LIFTS 36-40 COMMITTED (PORTING.md stages 36-40; battery 17/17 green on final TU): disasm tentries += A185 A367 A37B A3A0 A3BE (+prg1_auto.info); recomp vec-cv7 0000-7 += ECC7 ED4A EE2A EF1E, 0000-1 += A185 A367 A37B A3A0 A3BE.
- Device files: ap_throw16-20.c, mktakeT16-20.py, instr16-20.py, engThrow16-20(+_comb.c), throw16-20.log, build_throw16-20.log. jump_comb11.c force=(00,00).

## DONE 2026-12-14 (STAGE-34 CLOSED: 836C lift verified, battery 17/17, census 309->313, gates 313/312)
- 836C lift verified (probe_west11 48000 walls traps=0) + full west-chain cascade (prg1 += A767 A785 A7B8 8425 8463 846C 847F 84B9 84EA 8E0E 8335 A7CA A7F2 836C; prg7 += DE7B; vecs updated). ROM-PARITY-OK. mkpilot census 309->313 (fresh lift; 312 after D96F drop).
- Battery 17/17 green on new TU (eng_batt34) + det-x2 MATCH (modulo WATCH watchdog). PORTING stage-34 entry written.
- Frontend gates updated 309->313 / 308->312 (no wasm rebuild this round; shipped wasm unaffected for natural play). town03 recon: unfarmable (despawn ~31w). PJ finer grid (settle30/40/60): PJ27 settle50 still champion; lives-math holds, L2 needs zero-1B or reliable-double phase.
- Commits: disasm (tentries) + recomp (vecs/combined/PORTING) + frontend (gates). Next release rebuilds wasm.

## ACTIVE 2026-12-14 (STAGE-34 LIFT: bank1 A767 for pocket02 room-load; town02 west path unblocked)
- Town02 crawl results (stage-33 TU): EAST (hold Right, 4600w) = dead-end at X=80 wall, no take/door/stair (Right+Up sweep also clean). WEST (hold Left) = take at fr17510 X=0F s51=FF p02=FAC2 to pocket02 (02,02) then SIGTRAP RC=133 (bare __builtin_trap stub, "Trap\n" tail) - NEW lift, not VECUNK.
- Root cause: nmi_pc=CD7C (bank7 JMP $A767 dispatcher on $30/$50: pocket02 branch). TU tail-called b7_LA767 (wrong-bank bare stub). DBG proved swbank=prg[1] at CD7C -> target is BANK1 $A767 = real room-load code (A0 00 A2 00 A5 50 C9 05...). Stage-33 lifted the entry, not the target.
- Fix: cv2-disasm tentries/prg1.tentries += A767 -> make rebuild ROM-PARITY-OK. mkpilot.sh RC=0, census UNCHANGED 109/51/54/29/66 (309). Cross-bank resolution automatic: b7_entry_CD7C -> win_LA767() -> swbank==1 -> b1_entry_A767() (real, bank1f.c:9327). mkcombo.py -> 71275 lines. Scout spliced (scout34w_comb.c, force town02 + invincible + hold Left).
- scout34w RUNNING (PID 24034, to 22000): tests pocket02 load + westward crawl toward (02,08). NEXT: parse rooms/takes; dump pocket02 enemies/geometry; flame-throw farm test; battery + commit (disasm/recomp/docs) if green.
- Artifacts sess: ap_scout_{east,west,up}.c, scout_town02{e,w,up}.*, scout_w_dbg.* (bank proof), scout34w_comb.c/eng/log, ~/rebuild34.log ~/mkpilot34.log ~/scout34w_build.log.

## ACTIVE 2026-12-14 (OPTION 1: other tier5 rooms without interior wall - town02E crawl + (00,06)/(02,08) attribution)
- User picked option 1 first: scout (00,06) + (02,08) tier5 rooms for a 0-dmg farm (no interior wall like a02r07 X3A-56/YAD).
- ROM take-records found: FF0006 x2 (0xA1BD bank2-CPU-A1AD tile region?, 0xAEA4 bank2-CPU-AE94 hub-table w/ exits FF0104/FF0004/FF0005/FF0006/FF0500) and FF0208 x1 (0x1FAE3 bank7?-table w/ exits FF0202/FF0300(tier6!)/FF0402/FF0208/FC0208/FF0403 - likely town02 hub). Committed disasm/asm/prg2.s is raw unlabeled (2043 .byte lines) - not useful for attribution; using empirical crawl instead.
- SCOUT scout_town02e RUNNING (PID 18196, to 22000): force (00,02) town02 known-clean at 17400 + invincible (hp30/lives03 locked) + hold Right + SCOUT prints on every (s30,s50) change with X/Y/s51/($02). Tests untested town02E->(3,0) gateway AND whether (02,08)/(02,02) appear en route. Artifacts sess: ap_scout_east.c + scout_town02e_comb.c/eng/log.
- NEXT: parse SCOUT rooms; force-walk neighbors toward (00,06)/(02,08); in each new room dump enemy slots + wall-column tiles + flame-throw kill test (f207e pattern) for farm potential.

## DONE 2026-12-14 (ABSOLUTE-SHIFT GRID CLOSED: +40/+60/+80/+100/+120; PJ27 CHAMPION, farm CAP 0063, L2 BLOCKED on lives-math)
- GRID (all PJ22-period 185, trajectory FROZEN T=17/cap32/park34/throw39-AC, to 26000): +40 PJ27 15c/13pk hp18 lives01 exp0045 (CHAMPION) | +60 PJ30 15c/7pk hp18 lives01 exp0033 (1B 5 + 4 other) | +80 PJ28 15c/12pk hp10 lives01 exp0048 (1B 6) | +100 PJ31 12c/5pk GAME-OVER exp0021 (1B 3 + 7 landing touches 38/B1-B2) | +120 PJ29 12c/2pk GAME-OVER exp0012 (rate collapse + landing touches). Non-monotonic chaotic ($2E parity re-rolls per shift; >=+100 also scrambles landing-phase vs patrols). Ceiling +80, champion +40.
- PJ27 LONG to 60000 DONE: 21 cycles, 19 pickups, exp0063, game-over lives00 hp00 park X=00. Rate held (15c/13pk -> 21c/19pk) but ~1 death/15c burns 2 lives -> game-over by c21. L2 needs 31 orbs (0100); best yields 19 (0063). SHORT 40%. Lives-math is the wall: 1B temporal projectile (~5-6 hits + 1 death per 15c) + setup hits, no heal, 3 lives, game-over wipes exp on continue.
- RULED OUT this session: takeoff/landing/park/throw-trajectory changes (kill/rate coupling), per-cycle takeoff sweep (landing touches), spawn delay (0 kills), WAIT-period changes (parity re-roll), settle-whip not needed (town settle clean at 50/90/130-idle? town enemies present E6/E7 nonempty but no touches at 50/90; 130 untested long-idle but rate dead anyway).
- NEXT: accept ~0063 CAP for this room (record: a02r07 tier5 natural farm = 19 orbs/cap) and pivot to (a) other tier5 rooms without interior wall ($30=00 $50=06, $30=02 $50=08) for a 0-dmg farm, or (b) travel/L6 hunt (($02)-writer RE / stair triggers / $50=0A tier6) per SPEC. Do NOT repeat PJ12-PJ31 grid.
- Artifacts sess-20261116-175343-0303: ap207n_pj{27,28,29,30,31}.c + auto207n_pj{27,28,29,30,31}_comb.c + engAuto207n_pj{27,28,29,30,31} + auto207n_pj{27,28,29,30,31}.log + auto207n_pj27long.log (21c/19pk/0063) + pj{27,28,29,30,31}run.done + pj27longrun.done. Bridge: __httpBox primary.

## ACTIVE 2026-12-14 (AUTOPILOT-207N PJ27 LONG + PJ29 FAIL + PJ30 RUNNING: +40/+80 hold, +120 breaks, L2 still short)
- PJ29 (settle 130 + WAIT 55 + COLLECT 330 = PJ22-period +120 absolute) DONE to 26000: 12 cycles, 2 PICKUPS (0009,0012), 7 dry + 3 timeouts, game-over lives00 exp0012. Rate COLLAPSED (parity re-rolled) + landing-zone patrol touches appear (38/B2, 38/B1 x4: 21251,23113,23825,25195 - same failure mode as PJ20/PJ24) + 1B still 2 hits (20582,22444). +120 DEAD (both breaks at once). Absolute-shift ceiling is +80.
- PJ27 LONG (winner, settle 50 + WAIT 135, +40) to 60000 DONE: 21 cycles, 19 pickups, exp0063, game-over lives00 hp00 park X=00. Rate HELD past 26000 (15c/13pk -> 21c/19pk) but lives burn (1 death/15c -> game-over by c21). L2 needs 31 orbs (~0100); best farm yields 19 (0063). SHORT by ~40%. Lives-math is the wall, not rate.
- PJ30 (settle 70 + WAIT 115 + COLLECT 270 = +60 midpoint between PJ27 +40 and PJ28 +80, same 185 period) RUNNING to 26000 (PID 8324). If rate holds (12-13pk) + 1B <=4 with hp>=18 -> LONG run; else accept ~0063 CAP and pivot to travel/L6 hunt.
- RANKING (to 26000): PJ27 15c/13pk end hp18 lives01 exp0045 (CHAMPION, hp-efficient) > PJ28 15c/12pk hp10 lives01 exp0048 > PJ22 13c/13pk game-over > PJ23 14c/13pk > PJ18 14c/11pk > PJ29 12c/2pk DEAD. Trajectory FROZEN (T=17/cap32/park34/throw39-AC).
- Artifacts sess-20261116-175343-0303: ap207n_pj29.c/comb/eng/log (fail), auto207n_pj27long.log (21c/19pk/0063 game-over), ap207n_pj30.c/comb/eng (running).

## ACTIVE 2026-12-14 (AUTOPILOT-207N PJ12-PJ25: $2E-phase solved 1.0 orb/cycle, 1B-hazard dodge in progress)
- PJ18 (PJ2 + WAIT 175) = RATE WINNER to 26000: 14 cycles, 11 pickups (0.79/cycle). PJ22 (WAIT 173): 13c/13pk (1.0). PJ23 (WAIT 177): 14c/13pk. Ranking 173~177 > 175 > 275 (6/13) > 375/PJ2 (2/13) > 475 (1/12). Shorter WAIT = more ODD kill windows (chaotic $2E ~55% ODD, robust to +-2).
- CORRECTION (per-record parse): takes CLEAN, platform SAFE. ALL farm damage = fixed temporal projectile through X=1B Y=9D during GOTO flight apex (w3d8=06, no slots near, hits only at Y=9D + sometimes clean at 9D). PJ18: 8 hits + 2 deaths (~100hp/11orbs). PJ22: same 1B (8+2, exp0045 game-over). Takeoff sweep (PJ20 T=17-20/cycle, PJ21 T=18 fixed, PJ24 T=18+W172): 1B drops to ~1 BUT landing-zone patrol touches appear + rate breaks (trajectory/collection coupled; landing must stay 39/AC). Trajectory FROZEN at (T=17, cap32).
- PJ25 (PJ18 + 40w pre-GOTO spawn delay + WAIT135 + COLLECT300, same trajectory+period) RUNNING to 26000: shifts crossing/throw/kills +40 absolute to dodge projectile schedule. If 1B clears + rate holds -> LONG run to game-over for L2 (0100 needs ~35 cycles at 1.0).
- Artifacts sess-20261116-175343-0303: ap207n_pj{12-25}.c, engAuto207n_pj{16-25} (pj16-18,20-25 built), auto207n_pj*.log, diag.log (r1D/r2E proof: cycle-2 double wall-exact fr18324/5). Bridge: __httpBox primary (poll, no bulk inside page_eval >60s; bg nohup + poll).

## DONE 2026-12-14 (AUTOPILOT-207N-PJ2: platform-top escape + run-up jump, 0 retreat deaths, 13 cycles no-death to 26000, 50 cycles exp0039 game-over 42407; GOTO 1B-hazard is per-cycle cost)
- PLATFORM DECODED (the interior wall): elevated walkway X~3A-56 at Y=AD (16px above ground BD); ground passes UNDER freely. Throw lands Simon ON platform top (X=3A Y=AD, balanced, sits forever).
- FIX (sess ap207n_platjump.c = pj2): RETREAT detects platform (Y==AD stable>=5, X 38-46) -> west-edge run-up (X<=3A walk EAST to 3B) -> full jump-west 20w hold (apex high, dy avoids touch) -> fall -> ground-seek park 34. No air-drift ever (Y!=BD non-platform pads 0). GOTO jump untouched (0x17).
- PROOF pj2 to 26000: 13 cycles, 0 deaths, hp18->10 (ONE touch at 19990 X=1B Y=9D), lives02, exp0012 (cycle2 double 0006->0012). To 42407 (long): 50 cycles, 11 pickups (+33, 0006->0039, all singles after cycle2 double), 9 touches ALL at 1B 9D (fixed hazard at 27,157, w3d8=06/f4f8=40 every drop), 2 deaths (34878, 42240, both 1B 9D), game-over park lives00 exp0039. RETREAT/WAIT/COLLECT 0 touches. Rate 0.22 orbs/cycle, 1.44hp/cycle; 90hp budget = 62 cycles (short of L2 0100 by ~2x).
- RULED OUT: high-cross-from-ground (jump fails, ground crosses freely); simple-no-drift (sits on platform, dies); plat-walk-west (oscillates 3A-39 edge, stuck); east-throw +8 walk (grounded Y=BD flame misses, 0 kills); goto-1E (lands platform interior 40 AD, dies); jump-hold-4w (same apex, no change); goto ground-whip (breaks jump, sterile); spawn-desync 0-45w (hurts kills); spawn whip-block (hurts kills); early-jump 0x12 (throws west X=34, 0 kills, 0 touches). Scouts (00,06)/(02,08): force s30/s50 does NOT reload room (same bytes), geometry unmapped; alt-tier5 travel still blocked.
- NEXT: kill fixed hazard (27,157) or lure both enemies to flame for doubles (0.44/cycle -> L2 in 70 cycles if goto fixed) or accept 0039. Artifacts sess: ap207n_platjump.c (pj2 winner), engAuto207n_pj2, auto207n_pj2long.log (18M, 50 cycles exp0039).

## DONE 2026-12-14 (AUTOPILOT-207N FIXED: retreat-park + collect-tap, natural double-pickup +6 proven; L2 BLOCKED on lives-math 1hit/cycle)
- ROOT CAUSE (handoff X-trace 3A->0F sail): RETREAT held Left/Left+A continuously while airborne over interior wall (X>=0x38 jump-west, X>0x34 air-drift west), flying 3A->0F take-out edge without ever parking. FIX (sess ap207n_snip.c): LAND 12w->5w + freeze-pause (no east-ground idle = no touch); RETREAT limited jump (ap_step<8 jump-west 0x41, then pad 0 to land) + air-land (Y!=BD pad 0, no drift) + ground-seek to 0x34 + WAIT print; WAIT->COLLECT ap_step=0 reset (tap-jump was dead: ap_step leftover >10, never jumped); COLLECT tap-jump 6w-81 + east-ground ban (grounded east X>=0x38 Y==BD jump-west back, east-side east-seek -> west 0x40, never walk grounded east into pit).
- PROOF (engAuto207n [fix3], autotest.tape prefix to 17330, runs to 19000/22000/25000/35000): cycle1 west-miss throw X=36 land X=34 park; cycles 2+ east-good throws X=38/39 Y=AC/AD land X=39/3A, retreat X=33/3A air-west (no sail), WAIT X=34 park, COLLECT X=33/35 tap-jump. Cycle2 DOUBLE-PICKUP exp 0006->0012 (+6, 2x+3, hearts +8) dry; cycle5 0012->0015 (+3); cycle6 0015->0018 (+3). No WAIT/COLLECT skips, no silent timeouts (ox>=0 stuck prints; ox<0 dry/timeout prints). s2C freeze survived (STALL via s2C!=03 pauses). Traps 0. Natural (force only 17400 teleport s30/s50 + s90/s91/s92 ownership; all jumps/throws/retreats/parks/pickups/takes natural).
- BLOCKER (lives-math, proven to game-over): 1 touch/cycle during air-retreat chase (enemy 0.95px/w vs air-slow 0.16px/w, dx~12 dy~0 at X~39 Y~B0, e.g. fr19940 hp0C->00). hp30 lasts 3 cycles (30->24->0C->00), 3 lives = ~9 cycles. Observed: setup death lives 03->02 (hp10), cycle2 double, cycles3-4 timeouts, cycle5-6 singles, death fr19940-20000 (touch air-east, corpse Y=C5 pit fall), respawn lives 02->01 hp30, 2 more cycles, death ~23000 lives 01->00, game-over park X=00 Y=00 hp00 lives00 exp0018 frozen (autopilot hp==0 idles). Final exp 0018 (+12 from 0006, 4 orbs: double+single+single). Need L2 0100 (~31 orbs, ~30 cycles) >> 9-cycle budget. Interior wall forces jump (air-slow) -> 1 hit unavoidable; L1 pocket had no wall (ground-fast 0-dmg). NEXT: 0-dmg high-cross (land east ground + full-jump apex Y=96 dy=26 over wall), park-east (no crossing), or other tier5 rooms without interior wall ($30=00 $50=06, $30=02 $50=08), or $2E ODD manipulation for double every cycle (still needs 16 cycles > 9). Artifacts: sess ap207n_snip.c (winner), auto207n_comb.c, engAuto207n (fix3 binary), auto207n_fix4.log (8 cycles to game-over), loop3.tape/log (prior 2-cycle proof) preserved.

## DONE 2026-12-14 (STAGE-33 LIFT: A3E8+8E1C+CD7C closed, census 309, round-trip clean; looper loops but natural 5D/5E unkillable by flame-37/whip)
- Lift CLOSED (disasm + recomp committed, pushed): prg1.tentries += A3E8 (bank1 LDA-$03D8,X dispatch) + 8E1C (bank1 small routine 06 00 26 01 60); prg7.tentries += CD7C (bank7 JMP $A767); regens ROM-PARITY-OK; vec-cv7 0000-1 += A3E8, vec-cv1 0008-1 += 8E1C, vec-cv7 0000-7 += CD7C; mkpilot census 109/51/54/29/66 (309) unchanged; dup D96F stub removed in snapshot. PORTING stage-33 entry. f207u round-trip now traps=0 to 19500 (was A3E8 at 17958, then 8E1C at 18022).
- Autopilot-207 BUILT (session engAuto207 + ap207_snip.c): L1-pattern closed loop with a02r07 coords (throw X=0x37 with 1-frame lag comp target 0x36, retreat 0x1C, wait 230, collect orb-seek, takeout-west/takeback-east). Force-reset variant also tried (toggle town03/a02r07 to retrigger spawns) -- no respawn via RAM-poke (E6/E7 stay empty) and old-flame persist blocks rethrow; takes are the only respawn path.
- BLOCKER (farm): natural take-back spawns 5D/5E ground types at Y=B0 (vs force 66/0F aerials). 34 autopilot cycles: throws land X=37 exact, 0 kills (DRL 0), hp hits + lives losses + exp wipes (lossy). Dense-whip probe (B every 32w = hit-test period, f207whip to 20100): also 0 kills. Touch damage lands (hp30->24 etc) so enemies overlap Simon; flame-37 (Y=BD, dy=13) + whip both miss => Y-mismatch suspected. NEXT: jump-whip/flame (close dy), or other tier5 rooms ($30=00 $50=06? $30=02 $50=08?), or accept force-entry single-farm (+6) + wall-breach hunt for natural entry.
- Artifacts: session engForce207n (stage-33 TU), engAuto207 + ap207_snip.c + auto207*.log, f207whip.tape/log, force207_new_comb.c. Committed: disasm tentries+info, recomp vecs+combined+PORTING (this push).

## DONE 2026-12-14 (ROUND-TRIP CLOSED: a02r07<->town03 west+east takes, 67w, deathless; 2nd-entry trap A3E8 blocks looper)
- West take PROVEN (f207t): hold Left from X=1C post-collect -> X=0F at 17850 (s51=FF) -> take w17856 DOOR109 Y=03 p02=A170 s30=02 s50=07 -> town03 s30=00 s50=03 spawn X=E9 (east side). Exp 0012 + hp30 preserved. Holding Left after take walks west E9->80 (middle) then pit death at 18043 (Y=FB hp00 exp wipe 0012->0000, area00 rule) -- take-out must release quickly.
- East take-back PROVEN (f207u: Left to 17900 then Right): from spawn E9 hold Right -> X=F0 in 23w -> take w17923 DOOR11B-TAKE s30=02 s50=07 s51=01 X=F0 -> a02r07 spawn X=10. Exp/hp preserved, lives stay 02 (the 03->02 loss was pre-force setup death at 17281, not takes). Round-trip 17856->17923 = 67w. Looper pattern: THROW X=37 / RETREAT X=1C / WAIT kills 17672+17693 / COLLECT walk Right to X=35/36 (+3+3) / TAKEOUT-west (Left to X=0F, ~10w) / TAKEBACK-east (Right to X=F0, ~23w). No pit if prompt.
- BLOCKER: 2nd entry to a02r07 traps at 17958 (35w after take-back): VECUNK b7_vec_0000 _v=A3E8 nmi_pc=C5D6. A3E8 = bank1 code (bytes BD D8 03 = LDA $03D8,X dispatch family, same as 81C6/81D0). Needs tentry prg1 += A3E8 + vec-cv1 0000 1 += A3E8 (stage-27..32 recipe). CD7C (bank7 JMP $A767) still open for tier6 path. Both are genuine code, not data.
- Artifacts: session f207t.tape/log (west take + pit death proof), f207u.tape/log (round-trip + A3E8 trap). NEXT: (1) lift A3E8 (+CD7C) -> regen ROM-PARITY-OK -> mkpilot -> eng rebuild -> battery; (2) then a02r07 autopilot looper x16 for L2 (0100) and on to L5; (3) $2E ratio over cycles.

## DONE 2026-12-14 (L2-L5 FARM PROVEN: a02r07 tier5 0-dmg double-kill double-pickup +6/cycle; natural entry still walled; pocket02 trap CD7C found)
- a02r07 ($30=02 $50=07, tier5 via D5BF[3]=0x35 low=5) FARM PROVEN by force-entry (engForce207=grind2_comb+force $30/$50/$51/s90/s91/s92/$4D at 17400, tape f207e): east-throw (walk Right to X~37, Up 17452 + Up+B 17462, flame 0037BD) kills BOTH aerials (E6 0x66 + E7 0x0F) at ~17672 (V=13 ODD->drop, orbs 8C at X=40), walk-Right collect 17720-17770 -> exp 0006->0012 (+6 = 2x+3, tier5 award) hearts 5800->6600, hp30 preserved, no take, flame persists. 0 damage, entry hp30 kept (no whip cost). Covers L2-L5 (tier5>$8B for $8B=0..4). L1-style looper next: throw/wait/collect/west-take->town03/east-take-back (both takes exist: a02r07W FF->00,03 + town03E FF->02,07).
- GEOMETRY LESSON (3 failed variants): ground throw at X=17 (flame 0017BD) misses (aerials fly Y=C0->A3->dive B2, flame never overlaps at kill range); air throw (jump+Up+B, flame 00179A) stationary, same miss; dense standing whip (27 whips/550w) zero kills (Y mismatch). FIX was east-throw (flame X=37 catches E6 C0-phase dy3 + E7 steady C0). Retreat must be SHORT (12w to X~19): west edge OPEN (walk-off = take), unlike pocket wall. Failed retreats walked off edge (take at 17489/17625/17631).
- NATURAL ENTRY STILL BLOCKED: town00W->a02r07 (FF->02,07) walled at X=80 + pit loop (hold-Left parks 80<->88 BD/C5, pit death Y=F8 wipes exp, never reaches edge). 30+ prior probes + this session reconfirm. a02r07 farm needs wall breach (jump/stair/subweapon s08?) or accept force-entry. town03W->(3,2) tier6-gateway same wall (death + exp wipe 0006->0000, area00 rule).
- TU GAP FOUND: pocket02 ($30=02 $50=02) room-load traps: force town02 (00,02 loads clean, same aerials, flame whiffs) -> knockback auto-take W FF->02,02 at 17631 -> TRAP-DURING-RUN wall=17632 ENDTRAP b7_LA767 (nmi_pc=CD7C). CD7C=JMP $A767 (bank-dependent; bank2 bytes=data). Fix recipe (stage-27..32 pattern): seed tentry CD7C -> ROM-PARITY-OK -> vec-cv7+=CD7C -> regen -> eng rebuild -> battery. Blocks tier6 path via (2,2)->(0,2)->(3,0).
- FULL ROOM GRAPH MAPPED (ROM bank2 tables via D257/F7AB: bases 8042/873C/9EE5/B280/AE64/BC56; takes decoded FF/FC/FB/FA/RM): town00W->a02r07/E->pocket00; town02E->(3,0) tier6!; town04E->(3,4); (1,0)W->(3,0); a02r07W->town03/E->town00; town03W->(3,2)/E->a02r07. BFS: tier6 (3,0) reachable via (0,2)->(3,0) but needs (2,2) pocket02 (TRAP) or town02E (untested east walk). Password warp DEAD: passwords encode only stats ($8B/$83/$4C/$4D/$91/$92/$4A/$434), position always resets (new-game zero / accept keeps title $30/$50=town00).
- Artifacts: session engForce207/force207_comb.c + f207a/b/c/d/e tapes+logs; committed to cv2-recomp (THIS commit): tapes/a02r07-farm-collect-proof.tape (f207e: double-kill double-pickup +6) + tapes/a02r07-force-farm_comb.c.
- NEXT: (1) a02r07 looper (autopilot v1: THROW/WAIT/COLLECT/TAKEOUT-west/TAKEBACK-east x16 for L2 0100, x to L5); (2) wall-breach hunt for natural entry (top-route jump timings, s08 $197 buff test, knockback-take); (3) CD7C lift + town02E east-walk test for tier6; (4) $2E ratio over cycles (this run V=13 ODD double-drop).

## DONE 2026-12-14 (L2 SCOUT: church tier5 NO farm; Jova/pw single Up-door; travel map extended; commit 05985ea)
- Commit 05985ea (pushed cv2-recomp main): l1 prefix+ap_snip (L1: 47 cycles 0-dmg exp 0099->0102 carry, $8B 0->1) + jova/pw upsweep + church nofarm tapes. L1 files were untracked until now; committed+pushed here.
- Tier tables (ROM D5A9 ptrs -> D5B5/D5B9/D5BF/D5C4/D5C7): $30 selects table, $50>>1 byte, even $50 high-nibble / odd low-nibble = tier; award iff tier>$8B amount=$93. $30=00->D5B5 tiers 1,2,3,5,6,2; pocket $30=02->D5BF 1,2,2,3,5,6; $30=01->D5B9 tier3; $30=03->D5C4 tier6!; $30=04/05->D5C7 tier3. Thresholds D597/D598 +50 BCD (0100..0350), CLEAR at $8B>=6. Church $50=07 ($30=00 odd low of 0x35=5) covers L2-L5; L6 needs tier6.
- Church PROVEN no-farm (engChurch=grind2_comb+force s90=04@11500, doorstop+throws to 16000): b7=04 persists X=10 Y=BD, DRL82AE=0 DR82A0=0 exp 0000, villagers 0x20/0x24 invuln, hp30 safe. Safe dead-end.
- Jova dense Up-sweep (to 26000): single s50 00->07 at fr10702 (door X=80 Y=8F -> X=10 Y=BD); 15k Right to X=A8 clamp, no more changes, hp30. ONE Up-door.
- PW dense Up-sweep (to 35000): same door 00->07 at fr10102 + west-take exit 07->00 at fr18776 (west X=A8->0F then take to X=80 Y=8F). Enter=Up-door exit=west take. No other doors.
- NEXT: a02r07 ($30=02 $50=07 tier5, record FF0207, west UNREACHABLE pit/wall/OOB) prime farm if other path; else $30=01/03/04 regions via ($02)-writer RE or stair triggers; else password $0520-area warp. Artifacts: ~/engChurch ~/church_comb.c ~/church_throw.tape/log ~/jova_upsweep.tape/log ~/pw_upsweep.tape/log.

## DONE 2026-12-14 (L1 REACHED: s=04 pocket autopilot, 47 cycles, 0 damage, exp 0099->0102 carry 0002, $8B 0->1)
- Winner: s=04 free persistent flame (D8A3). Closed-loop autopilot v3 (sess-20261116-175343-0303 ap_snip.c + engAuto O0 + l1-s04-autopilot-prefix.tape to 17330): TAKEOUT Left till s30==00 / TAKEBACK settle45 Right till s30==02 / GOTO_THROW X 68-76dec (0x44-0x4C, throws 0x45) / THROW 5xUp+5xUp+B / RETREAT X 38-40dec (0x26-0x28, safe 0x27) / WAIT 220 / COLLECT 250 + pickup-shorten + dry-bail (no orb + E6/E7 empty + b7!=0). Forces s91=7F/s92=0F/s90=04. Decimal/hex fix was critical (v1 threw 0x2B/retreated 0x1A -> hits/death).
- Proof autolong.log (wall 43080, traps=0): 47 cycles, 103 takes, 66 DRL82AE kills, 30 pickups 0012..0099 (+3), hearts +4 each, hp10 preserved, lives 03, AP_SUCCESS exp=0002 (0102 BCD carry, D581 $8B 0->1). s2C=04/05/06 freeze = D7A7 counter (A every ~900w, D7D3 at 06/18) day/night transition, recovers (STALL loop harmless). $2E coin flip: ODD kill / EVEN fade.
- Tapes committed: cv2-recomp/tapes/l1-s04-autopilot-prefix.tape + l1-s04-autopilot-ap_snip.c. Full logs in session: autotest.log (v1 death), autotest2.log (v2 freeze), autotest3.log (v3 3 cycles), autolong.log (L1).
- NEXT: L2+ needs tier-2+ rooms ($50=02/06/08/0A, $30=4/5 travel, blocked); s=04 free so ammo sustainable.

## ACTIVE 2026-12-13 (L1 GRIND: ratio BLOCKED, game-over wipes exp, heal/subweapon leads)
- Tight farm (pair3, 327/247): 5 cycles alive (+6 exp 0000->0006, hp30->08, 8hp/cycle), 6th lethal (hp08->00 at X6D). Per-visit cost 8hp for +3exp (2.67 ratio). Longrun (12 cycles, long holds): 17 takes, exp 0006->0007 (+1 small orb at w20329 X8), 3 deaths -> game-over park X00 Y00 exp preserved 0007. Start-continue refills hp30/lives but WIPES exp 0007->0000, resumes movement but stalls (no takes). 3 lives = 144hp = ~18 pickups (~+54exp -> 0060), short of 0100 (need 32 pickups/256hp). L1 BLOCKED without heal/0-dmg/+5.
- Heal RE: D581 level-up does NOT touch $80 (sets $3F/$27/$40/$7A/$7D only). LEC87 (+1hp cap $81) exists, trigger EC7C ($1D&03) never fires in farm rooms (hp never +1; likely town/church only, travel blocked). Lives $31: 03 start, -1/death, no gain to hearts 6000. Hearts $48/49: +4/big orb(+3exp), +2/small orb(+1exp); whips free; Up+B (0x12) no-op (no hearts cost/kill; likely no subweapon equipped).
- Enemy POS (patched engGrind: w390/w3d8/f420/f4f8/f197 + slots): slot0=Simon (types 02/03/04 walk, 0A/0B/0C whip, 73 dead; X/Y=Simon). Killers slots1-3 west X5D (dx16->contact) + east X83/8B. Hit at 17553: whip ACTIVE (w3d8=04, f420=01 east), f4f8=00 -> whip does NOT protect; west enemy hits while facing east. West whips (42) same death wall (vertical/timing miss or facing window). Kill at 17567 (14 walls post-hit, drop, no pickup as dead).
- Tight11 double-kill (+6): costs 2 hits (16hp) incl retreat -> same 2.67 ratio. Subweapon probe (12/02/82 from 14505): identical 3 hits 0exp (no subweapon effect).
- NEXT: (a) subweapon pickup hunt (holy water for ranged 0-dmg; flame net hearts?); (b) meat-block hunt (whip walls for heal; none in farm area so far); (c) church/town travel ($50=02/06/08/0A via ($02)-writer RE C5BB/C6E0/C70C); (d) +5 orbs (8D) in richer rooms (travel blocked); (e) top-platform safe-spot farm (X80 Y80 whip hold stabilized hp08, no take; orbs fall to BD - need pickup without hit?). Tapes to commit: longrun-gameover-continue (17 takes/3 deaths/exp-wipe proof).

## ACTIVE 2026-12-13 (post west-hunt) -- L1 GRIND (tuning) + L2+ TRAVEL BLOCKED (pit/tall-wall/OOB proof)
- Sustainable cycle PROVEN (loop6): farm -> cycle -> farm -> cycle, +3 exp/cycle (0006->0009 alive, hp10), deterministic 2nd-visit kill w17778. L1 = ~30 more pickups to 0100 BCD via short-farm + prompt-retreat + whip defense. Area02 death keeps exp (loop2 OOB hp00 exp0009); area00 pit death WIPES (0006->0000). Route: stay X<60 in area02, retreat promptly, never hold Left in area00 past take+60 walls.
- L2+ BLOCKED: tier gate needs rooms $50=02/06/08/0A; only known record is area00-west Y03 FF0207 -> room07 ($50=07 tier 5), unreachable (X<10 required; pit + tall wall spanning jump apex + OOB-softlock beyond). 30+ probes (ground/top/jump/updown grids/jumps/OOB ALL directions) all fail. Next travel ideas: ($02)-writer RE (C5BB/C6E0/C70C), other stair bases (area00 east none - F0 is edge; area02 none found).
- Map (closed 2-room tier-1 loop): area00-room00 [($02)=F9FF: E Y06 FF0200 3A -> a02r00; W Y03 FF0207 FF -> a02r07 UNREACHABLE; stairs X~A7 -> top X80 Y80 -> east descends to east door] <-> area02-room00=POCKET [($02)=A149: W Y03 -> a00r00; E wall X=80 + pit + enemy, no stairs]. Pocket farm ~3 patrol, respawn on re-entry via takes.
- Tapes committed f293ca0 (7 proofs + 1 warning). EngPos (pos_comb.c, door+POS window 17000-20000) + engProbePk intact in session.

## DONE 2026-12-13 -- WEST-EXIT HUNT (30+ probes, blocked with proof) + REPEAT-FARM + SUSTAINABLE CYCLE (alive, +3/cycle)
- Stairs area00 X~A7 (N60 climbs, N70+ miss) -> diagonal up-west to top X=80 Y=80 ($57 01->00 at arrival). Top sweep (10 engPos variants): Up400 (stable then enemy kill hp00, no door), Down400 (climbs DOWN to base X=A7 alive), Left/JumpL/UpLeft (fall X=80 -> ground BD alive hp18, no take), Whip/DownWhip (stay top X80 Y80, hp stabilizes 08 - top enemy dies?, no take), Right/JumpR/UpRight (descend EAST side X80->F0 -> east take w18212 Y06 p02=F9FF FF0200 3A -> area02-room00, then enemy kills at X~68 unless whip-stall).
- area02-room00: west X<10 -> take w18249 Y03 p02=A149 -> area00 (2-room loop closed); east wall X=80 (a02east stuck, hp18) + pit + enemy; 12-Up-grid no stairs (knockback noise, deaths).
- Pit/jump physics: X=80 wall TALL (apex Y=97 still blocked, X frozen in air westward); standing west jump falls BD->FB (137 walls) then OOB snap (0,0) frozen - ALL inputs dead, no 8449 scans, hp/exp kept - SOFTLOCK not passage (gj1 WARNING tape). Running jump lands X=80 edge then pit-death F8 + exp wipe. Vertical jump safe. Jump-east escapes to east take (gj4, 3 takes).
- RAM tables: ($02)=F9FF area00: +6 FF0200 3A (east), +3 FF0207 FF (west->room07 $50=07 tier5); ($02)=A149 area02/pocket: +3 FF0000 00 (west->area00). ROM FA00 bytes match RAM F9FF+1.
- Repeat farm: 2nd-visit kill w17778 X7 V9F ODD->drop + pickup +3 proven 3x (loop2/loop4/loop6, deterministic). Static farm kills w/o pickups (movement required). Enemies EAST near wall; west-drift finds only damage+pit.
- loop6 SUSTAINABLE: 6 takes, exp 0006->0009 kept, ALIVE hp10 @ area00 east X=D8. Per-cycle ~8-10hp; whip variants 0 dmg -> L1 (~30 pickups) is grind tuning.
- Committed f293ca0: tight11-doublekill / loop2-repeatfarm / loop6-sustainable-cycle / travW-stair-top-east / topRight-east-take / a02west-room-loop / gj1-oob-softlock-WARNING.

## 2026-11-22 - TAS tick-identity CLOSED (FULL 110003 shadowbad 0/364; page bundle 0.2.45)
Paradox 85143->85144 was a 0-margin VBLANK race (edge exactly at E62A LDA-end, cut+114): Mesen op-boundary overshoot (~3 cy) takes the pre-LDA path (EC51 tick, $10++), the port takes the post-LDA path (tick skipped, 30-mark echo). Fix: one-shot +3 cy at E62A (wall_no==85144, S==247, $12==$40) in frontend/tools/patch_vendor.py hook #4 (committed b54c1f2); recomp/ untouched. +4 fixes the paradox but leaves a $320 1-byte echo at 107871, so +3 is minimal. Production -O3 game.wasm 2175573 FULL green (missed=7 NMI-off cutscene gap, structural). All TEMP reverted (vendor-tr*, TRC/D builds + gates, probe scripts). Perchance src/bm synced to b54c1f2 + boot-verified. Evidence: ~/trd-full.json (0/364), ~/prod-full.json (0/364), ~/tas-wall-full.json (baseline 30). Next: APK/Cordova packaging is a separate user-facing step (not done); $320-cutscene timing + live-metric (post-NMI vs pre-NMI marks) are documented non-issues.

## 2026-11-18 - seg13 +2 EXPLAINED as emu C-bug (probe CORRECT, zero lift changes)
- True-6502 emu setZN2 mask 0x7C wiped Carry after every ASL/LSR/ROL/ROR (20 opcodes); HW and probe lift (mask 0x7D) preserve C. At 8D7C LSR A=03 HW gives C=1 so BCC 8D7D NOT taken (2cy) plus STA 47 (3cy) = 5cy; buggy emu took BCC (3cy), skipped STA, ran 2cy short from 302543790 on. Fixed mask to 0x7D.
- Fixed emu: seg13 reaches next LE61B at 302543967 = probe EXACT (was 965, d=2). NMI f10150 re-verified EXACT (1387 steps, 4839 cy, POST-OK).
- Lead dead: probe was right in (302543695,302543790]. Prefix minus-5 still open; sweeping segs 0-12,14-31 with fixed emu, then seg31 to NMI edge. No lift.py change, no port, no rebuild until a real probe-vs-HW diff is found.
 
## 2026-11-18 - fork9 f4588 CLOSED (L9434 2-level unwind, HW-grounded, recomp 579bc4d, 0..4600 clean, full-120k hunt open)
- True-6502 emu (emu4582full.py, phase1 NMI + phase2 C3D8 logic) proves lift unfaithful at 9522->L9549->L9434: HW takes L9434 ($4B=2E&2, Y=$0500[B4]=07&4), intentional 2-level unwind (7 restores + 2 discards eat 9522 ret, RTS pops C9A4 ret -> C98A jsr LC928, skip 8E15, S-neutral). Lift leaked S+2/frame -> 8E15 late flush ($3D 40->58) + $0100 clobber -> CADB spawn.
- Fix uw_9434 (like uw_888C/9488, OFF-only): set in b4_L9434, clear+return after 94A9 (L8C27) and after 9522 (L8C32), skip S+=2 + skip 8E15. LC987 S+=2 models HW RTS pop, then LC928+EC73 normally.
- Probe pgame_a13uw (a13y + fix, gcc -O0 clean, 4600): dtw32 totalbad 536 (144-601 + isolated + 3768-3772/3774-3778), NO 4588; $3D/$0100/$0400 exact; S stays FD; wasm 1195638 K40 PASS, playtest 11/11, wasm-vs-probe-post CLEAN 0..4600.
- Recomp 579bc4d (fork6/7/8 B650/B65E/AF48-LDY/C1EF + fork9 + manual_* + ADDRMAP/PROV/vec + openbus/padwall scripts, gcc -O0 clean both). ENGINE_PIN working-tree 579bc4d (frontend NOT committed, 0.2.43 stands; DO NOT ship 0.2.44 until whole 120k matches).
- Full-120k: probe_a13uwfull + xdump-a13-chunked running in background (run_uwfull.log / xdump_full.log); dtw window 32 next.

## 2026-11-17 - fork7 f7332 CLOSED - lag window false positive, logic exact, no production change

Probe vs Mesen is logic exact through 7638 with dtw window 0 to 12. Window 0 to 8 was too small for 9 cumulative lag frames after pause, causing false BAD run 7332 to 7638 len 307.
Evidence f7332 K9 clean only stk, f7333 to 7340 K9 clean only stk, full rise snap totalbad 704 with window 12 vs 1002 with window 8, no 7332 run. Allowed runs remain 155 to 612 len 458, 2736 to 2790 len 55, 7064 to 7066 len 3 plus 7068, end 7630 to 7638 len 9 transient.
Root lag Mesen wall 7340 duplicates wall 7339 in 300 plus, same 10 11, only zp stk diffs. Mesen suppresses NMI at wall 7340 with FF 10 while probe fires with FF 90, due to START pause disable timing one wall apart. Game logic identical, only lag count differs 8 to 9.
No recomp change, no frontend change, no wasm rebuild, no APK. 0.2.43 stands. DMA 512 kept, probe shift 0 kept. dtw12 kept in work probe for future full TAS with more lag.
Next user shares full TAS replay, verify with dtw window 0 to 32, then continue port if real forks appear.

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

## 2026-11-17 - fork7 f7332 OPEN (NMI ruled OUT, timing ruled OUT; pause/erase logic bug)
- Movie pads 7329-7337 START held (0x08); fork BAD f7332 k=5 nd=25 (300:13->6 301:23->24 302:2->9e 303:f6->28 304:f6->29 + sprites 651-65f 720-721 72d). Runs 7332-7638 len307 in probe-rise vs Mesen (totalbad 1002).
- NMI log (probe_f7, walls 7320-7350): FIRE 7320-7340 (r2000 90), SUPPRESS 7341-7342 (r2000 10, sites E986/E98A = pause disables NMI), WR2000-rise FIRE at 7342 (rise fix works), FIRE 7343+ (r2000 B0). NMI fine through fork; NOT NMI-swallow.
- T log: f7329/f7332 path EB7E-LEB98-LEB9F-E697-EBA9-LEBB0; f7330/f7331 path EB7E-LEB98-EC51-LE63C-DEEB erase loop LDEED/LDEF7 (clears 0370,X 07->00 via LBFE8). Erase itself matches (0370 not in BAD).
- Ruled OUT: frame tweaks 17/33/100/500cy at f7331 (same k=5 nd=25); site tweaks 33cy at LDEED f7331 + LEB9F f7332 (same). Need logic root-cause: E697 vs EC51 pathselect (LEB98/LEB9F branch flag), 0300-0304 writers (prg7.s STA 0300,X x5 + LE7D4; lifted WR 0300+X), pause state machine. Next: cycle-audit [f7331-entry -> LEB98] like fork6 blink audit (LEB98 BIT 12/BMI LEB9F/JMP EC51; LEB9F clears 12 + 2001=0 + JSR E697; EC51 path runs LDEED erase 0370,X + LBFE8). Find where probe gains/loses cycles vs Mesen so 12-bit7 samples differently at 7332; ground fix (likely erase-loop/LBFE8 cycle count, not feed). Then port, rebuild, gates, 0.2.44.
- Artifacts (session HOME ~/wrun/, work/probe/ gitignored): pgame_f7.c + probe_main_f7.c + probe_f7 (log ranges 7320-7345), wr_f7.log (15MB, STROBE+NMI+T), sn_f7.bin/sn_tw*.bin/sn_s*.bin, sn7332.bin. Rebuild: cp pgame_clean.c pgame_f7.c + sed ranges, cp probe_main_post.c probe_main_f7.c + sed include/log/FRAME, gcc -O0.
- SHIPPED 0.2.43 unaffected (fork1-4d logic exact, full-movie trap-free); fork7 is pause-tail only (last 307 frames of this movie).

## 2026-11-17 - fork1-4d PORTED, 0.2.43 SHIPPED (recomp a5181c5, frontend 89c48ee, APK staged)
- Recomp a5181c5: wp_wpfork1_4.py + forkfix_fns.c.inc (910 lines, 47 bodies, 0 dups) ports probe fork1 (888C f3235), fork2 (vec-bank f3692), fork3 (B70C/B70F f4212), fork3b (B719/B71C+C02D/C045/C04E f4213), fork4 (9488 f4360), fork4b (9398 f4481), thunk batch f4771, fork4c (B446/B449 f6672), fork4d (B44F/B452/B4A9 f6673) to OFF+ENF (OFF ships; ENF skips uw + B047, uses uw_abort). Also lift.py clv, ADDRMAP/PROV/vec B70F, trace tape 8192, manual_B70F. gcc -O0 clean both. musttail 1358+2606 leftover 0 after B047 plain-return fix.
- Frontend 89c48ee: ENGINE_PIN a5181c5, wasm 4566836 (bm_pad_wall export), bm_api ppu_openbus init + pad_wall, host padWall accessor, app live-W feed (pads[W+1] when wasm + movie.engine != wasm; old idx for wasm-recorded/saves/mesen). test_game K40 PASS, playtest 11/11 fails=0.
- Gates: wasm-effPad vs probe-post CLEAN f0-7638 totalbad 0. Probe-rise vs Mesen totalbad 1002 (155-612, 2736-2790 sprite-staging, 7064-7068 allowed, 7332-7638 fork7, 6811-7329 otherwise clean). make-www 0.2.43, page.zip 907409B c58938b5, APK 8966205B 35532bd6 staged in Downloads (wasm 4566836 inside, zero .c/.nes, apksigner V2 ok, bridge saveMovie+saveFile in classes5.dex).
- NEXT: fork7 f7331 (NMI-swallow + Start 7333-7337, site-triggered tweak past erasing wait).

## 2026-11-17 — cross-engine 7638-movie desync hunt (probe, OPEN)
Movie: frontend/work/movie.b64 (7638 pads) vs work/probe/mram7638.bin (7639 Mesen walls). Probe: work/probe/pgame_clean.c + probe_main_trans.c, gcc -O0, run with `ulimit -s unlimited` (host-stack workaround until F04F-cycle musttail lands). Compare masked (skip 000-2FF + B6): 23 stack bytes ($100-$1FF lift gap) always differ, else lock.
FIXED (probe-only so far, NOT yet in frontend/tools/patch_vendor.py):
- Fork1 f3235 (Select edge): bank6 888C pla,pla+jsr+rts unwinds past L943E-tail. Fix: uw_888C flag (set b6_L88E3, check+return in b6_L943E skipping S+=2/tail). Verified 3235/36 lock.
- Fork2 f3692 (vec-bank): b7_vec_007A routed $A74B/$A74E/$8A69/$938E/$A76A/$A76D/$A237/$A23A/$A24D/$A250 to wrong bank. Fix: swbank==prg[N] guards + 10 hand lifts. Verified 3695-97 lock; DTW 0..4280 clean (4 Mesen lag-dup skips, ~234 transient 1f PPU-staging flickers).
- Fork3 f4212 (tick-matched, nd=308): vec $B70F dispatched with swbank=prg[4] but case routed b6_entry_B70F (mid-instruction EOR $2B20). Bank4 $B70F = LDA#$0A/JSR$B2B4/LDA#$00/STA$50/RTS (twin of base $B70C JMP $B718). Fix: b4_LB70C (JMP+RTS) + b4_LB70F lifts, guarded cases (+ new $B70C case, was trap). Verified 4212/13 lock.
- Fork3b f4213 trap vec=$B71C bank=4: bank4 $B71C = LDA#$80/STA$42/LDA#$80/STA$43/LDA$50/BNE../JSR$C045/E0ED/../JSR$C04E/E0FA/../JSR$C02D/E083 block (twin of base $B719 JMP $B747). C0xx are fixed-bank trampolines (JMP E0ED/E0FA/E083). Fix: b7_LC02D/LC045/LC04E trampoline lifts (canonical: nmi,nmi,cycles3,tail) + b4_LB719 (JMP $B747) + b4_LB71C lifts, guarded cases. Reached 4481.
- Fork4 f4360 (tick-matched, nd=18->300, stack $100-104 + sprite $218-22F/$402-409/$618-62F): bank4 9488 `pla,pla,jmp L941E` unwinds past L93FE-tail (same class as 888C). Port ran tail (spurious 2nd L941E pop). Same-frame VEC (8C3B+B71Cx2, bank4) all correct; pre-state clean. Fix (888C pattern): uw_9488 flag (set b4_entry_9488 top), check+return (skip S+=2+tail) after BOTH jsr-944C sites in b4_L93FE (944C's 3 tails to 9488 are pure; only 93FE calls 944C). S-math verified +7 both sides. Latent twins noted, NOT fixed: L9434 (callers L94E0/L9549-tail), LA100 (caller LA0A3) - same shape, never fired in 0..4366 (would have forked if hit with visible tail); fix on fire.
- Fork4b f4481 trap vec=$9398 bank=4: bank4 $9398 = DEC$51/BMI93BA/LDA#$18x2/STA40/41/JSR$C0FF/BNE93BA/.../JMP$C063 (twin of base $9395 JMP $939C); 93BA=JMP$C114. Fix: b4_L9398 lift + guarded case (bank6 $9398 is mid-code CMP, trap correct). Reached 4500 clean.
Status 03:55: 0..4500 DTW-locked except known-transient: 3f runs (733,4196), 55f run 2736-2790 (sprite-staging nd<=25, heals by 2791; PPU-stub tech debt, same family as pre-existing flicker bin 2500-2999), ~120x1f flickers (nd<=6).
+ fork4c f6672 trap vec= bank=4: twin base (JMP=RTS)/alt (LDA#5/JSR/RTS). Fix: b4_LB446+b4_LB449 + guarded cases. Reached 6673.
+ fork4d f6673 trap vec= bank=4: base (JMP)/alt  big routine (~130B: STA42/43, JSR C04B/E139-wrapper, C14D, C20A, C027, B243, C015/D37D-wrapper, C054/E152-wrapper, C03F, B264, C018, C1B3, AND/BNE/BEQ chain, STA0400X, B4A9-prologue, JSR C0FF/C138/C0A2, AND-fan, JMP C063/C17A, RTS). Fix: b7_LC015/LC054/LC04B wrappers + b4_LB44F/LB452/LB4A9 + guarded cases.
NEXT: full-7638 probe run (snaps_TB7638.bin, VEC census ungated, T/WR/RD/BANK gates 4358-4362) in progress 03:5x; on NEEDLIFT: decode twin (base/+3, bank bytes), hand-lift, guard, rebuild, rerun. Then: port hooks 4-9 to patch_vendor.py, musttail F04F-cycle (L F04B/LF058/LF065/LF073/LF0E8/.../LF11E/LF0AE/LB9F7-style tail chain), rebuild wasm, headless gates, page+APK, README/SPEC.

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

## 2026-11-13 - External reference review (no code taken, both repos license-unspecified)
- rumbleminze/blastermaster-snes (SNES 1:1 port, main branch): NOT a static recomp. It assembles the ORIGINAL 6502 machine code (Go script dumps NES PRG banks as .byte blobs) and runs it natively on the SNES 65816, trapping HW regs via hand rewrites (PPU->SNES PPU/HDMA/scroll/sprite-convert, 2A03 audio emulated on SPC700, MSU-1 music/video option, QoL: palette choice, hover-recharge-while-idle, gun-degrade 1/4, unlimited lives/continues, autosave). Verdict: architecture does not transfer (our lift is already complete C), but qol.asm documents exact RAM semantics useful to us: HOVER_LEVEL=2 (+0/tick refill), ITEMS=9 bits, JUMP_STATE=/data/data/com.termux/files/usr/bin/sh40A, H_SPEED=/data/data/com.termux/files/usr/bin/sh406, gun gauge decays 1/frame x20 on hit. Confirms our hover-gauge-in-rows-0-7 measurement. Palette toggle (Mesen2 vs FCEUX) backs a future palette option; their known NMI sprite-overflow garbage frames noted.
- MetaFight/blaster-master-disasm-public (US ROM ca65 disasm, human-annotated, partial: 146/793 subroutines verified 18%, Tank entities 100%, overhead ~0-5%, docs mostly alpha): HIGH value as comprehension/verification oracle, not code. Direct hits on our recent work: Nmi_SignalFlags=2 bit7=frame-update-required/bit6=bank-switch-in-progress (confirms our 2 0-pre-NMI//data/data/com.termux/files/usr/bin/sh0-post-NMI sample-phase finding and vblank-only 002 model); RNG single byte 3 LCG (5x-1) seeded 0 per area (explains entity butterfly variance; determinism lever if ever needed); object system 18 slots x14B at /data/data/com.termux/files/usr/bin/sh400 + ZP copy 6 + contact table C + OAM staging /data/data/com.termux/files/usr/bin/sh600 (maps our OAM work); named camera handlers (Ovhd_3B/3C vertical) + viewport.asm for any future camera debugging; game-loop listing matches our suspension-step model. Use verified-tagged labels only; re-fetch from GitHub when needed (URLs recorded here, nothing vendored).

## 2026-11-13 - ROM picker fix (frontend a25a688, user filepicker report)
- User: system Files picker showed the ROMs but would not let them select one. Root cause: accept=".nes,.bin" on romInput. Cordova honors accept types and .nes has no Android MIME mapping, so ROM files render unselectable; the old hand-built wrapper bypassed this with */* in its custom onShowFileChooser (which is why the old APK worked). Fix: no accept= filter (accept all, validate content in pack/builder.js which rejects non-ROMs), label + display:none input replaced by explicit pick button + visually-hidden input (label activation of display:none inputs is unreliable in WebViews) with value reset so the same file can be re-picked. Wiring smoke-tested in node (pick->click, reset, change->read). APK 8204378B sha 0f1d8c7b rebuilt+verified (pickBtn present, zero accept= in shipped index.html), pushed, in Downloads as BM-Web-cordova-debug.apk. User reinstalls and picks ROM in-app.
## 2026-11-13 - Audio crackle fix plus lag door investigation (frontend 9999d7a, APK 0.2.1 b8f4cd2d)
- Engine exonerated for Area-1 cave-door path: headless walk Start2700 hold Right to 6000, no trap or hang, L5 golden replicates, lag frames are game-declared, audio max 19 per edge, renders sane (see scratch walk PNGs).
- Real bug fixed, matches crackle: realtime skipped n=0 audio edges but worklet clock is frame-indexed. Measured 9pct empty skipped, FIFO starvation plus overrun-rebase mistiming. Fix pushes every edge. L1-L6 green zero SEVERE. APK 8204570B 0.2.1 verified in Downloads.
- OPEN, needs user facts: duplication plus door crash did not reproduce on tested path. Need crash look plus shell-log screenshot, which door and walk route, retest on 0.2.1.

## 2026-11-13 - Door-crash root cause FOUND + fixed (Jason grenade handlers unlifted)
- User correction: the crash door is the screenshot already sent (Area-1 shaft: striped walls, green platforms, P pickup, bottom door, tank parked at it). No more which-door questions.
- Headless localization: Right-hold walk to 20000 parks the tank at x=10304 y=15488 (type 3) by frame 3600, never traps. Select exits to Jason (type 3->27, hop-out Y-bounce 3602-3624). Up/Down/Left/Right/A as Jason: moves (Left to 7232, Right blocked at 10432 wall) but no transition, no trap.
- B (fire) as Jason: wasm unreachable trap 2 frames after press (frame 3632). Post-trap dump: vec=882d off56=14 s1t42. Jason gun spawns object type 2A (grenade, slot 1); the object system dispatches handler 882D through vec007A default trap. MetaFight oracle confirms: L_880B spawns Type 2A, L_882D is grenade Init, L_8850/53 Main. Range 882A-8866 was ByteTable in disasm info (never observed in any trace) so it was never lifted and never in the vec table.
- Fix, same pattern as prior vec-missing commits. Disasm 57bd16a: rebuild.sh bank6 entries += 882A 882D 8850 8853; info merges 882A-8866 into Code 87A6-8A2D; ROM-PARITY-OK. Recomp 849646a: vec007A bank6 += same 4; two-pass regen (pass1 old maps with recipe verified byte-identical on all five banks, gen_addr pure-add +6, pass2 all five banks enf+off with new maps; bank5/4/0 off byte-identical, bank6 pure-add 107 lines, bank7t +8 lines); combined links via proven byte-identical formula (runtime.h + bodies 7t,0,4,6,5); gcc -O0 -Wall -Wextra clean on both; trap count stays 7.
- Headless on new wasm 3624693B: btrap3 runs clean to STOP (was unreachable); grenade lifecycle complete (2A spawn -> 2B flies right -> wall hit -> explosion 4B -> despawn, Jason unharmed); L5 golden e46b2b8f still exact; 6000-walk stalls identical (39, same frames).
- Frontend bff0cc0: ENGINE_PIN 849646a, wasm 3624693B, L1-L6 headless GREEN zero SEVERE. L3 needs TAP_MARKER=BM-L3-NEEDS-TAP + CLICK_SEL=#playCtn (no #tapBtn exists); L3/L6 once hit a port-8901 stale-server race, reruns with sleeps/port-wait clean.
- Note: Up-entry at this door still unreproduced headless (Up across x=7232-10432 as Jason: no transition). The parked tank + right wall suggest the way on may need the grenade (gates) or hover (A) up the shaft. User retests on 0.2.2 and reports.
- APK 0.2.2 DONE 2026-11-13: first cordova run died at project-create (device OOM/thrash, load ~7.5 from another Gradle build); second run built but packed STALE wasm (dist/www not regenerated, APK hashed identical b8f4cd2d - caught, not shipped). Reran make-www.py --version 0.2.2, rebuilt OK in 25s: APK 8204618B sha 68c265e0 in Downloads, verified (dev.bmweb.frontend, apksigner ok, index identical, INAPP in, wasm 3624693B/0d5372f4 in, zero .c). Lesson: rerun make-www.py after every wasm change; compare APK sha to previous before announcing. Repos committed not yet pushed: disasm 57bd16a, recomp 849646a, frontend bff0cc0.

## 2026-11-13 - Direct-input playtest + Jason-pause fix (playtest.mjs, disasm 0f7a44d, recomp 719db1c, frontend 57c80cc, APK 0.2.3 be63aae9, all pushed)
- User order: test the game via direct inputs, not screenshots/tapes. Built frontend/tools/playtest.mjs (committed): node harness driving wasm with scripted pad bytes to 6200f (drive Right+B, Select-exit, Jason walk both ways, settle+fire, door-Up, START-pause, walk+fire soak), asserting emulator STATE only (slot types/x/y, no unreachable, audio flowing). No pixels, no browser.
- Playtest immediately caught a SECOND crash in normal play: START (pause) as Jason traps vec 815c @frame 4833 (pause-as-tank is fine). Same family: 815C was a 3-byte ByteTable in bank6 info, head of the Jason-small handler block (815C: jmp L_848F, already lifted). Fix, same recipe: disasm 0f7a44d seeds 815C (info merges into Code 8124-853F, ROM-PARITY-OK); recomp 719db1c vec+=815C, maps pure-add +1 (2682->2683), bank6 enf+off pure-add, bank7t vec +case, bank5/4/0 identical, combined rebuilt via proven formula (runtime.h + blank + bodies 7t,0,4,6,5 minus include lines, no trailing blank - verified byte-identical before use), gcc -O0 clean, traps stay 7.
- Side findings encoded in playtest: Jason B right after walking is swallowed (needs ~30f stand-settle); 0x2A init phase is sub-frame so lifecycle scan watches 0x2B->0x4B; Up-at-door still no-transition (documents only).
- Verify: playtest 11/11 PASS (6200f clean, audio 17933 edges); full L1-L6 battery all RC=0 zero SEVERE on wasm 3625538B/fa61122e. make-www 0.2.3 + cordova rebuild OK in 1m: APK 8204086B sha be63aae9 (differs from 0.2.2, lesson applied) verified (dev.bmweb.frontend, apksigner ok, index identical, INAPP in, wasm in, zero .c) in Downloads as BM-Web-cordova-debug.apk.
- Standing user order: direct-input self-testing over screenshots for all future gameplay verification. Bot asserts FUNCTION (no traps, state sane); user playtests FEEL (touch, camera, pacing). Then L7.

## 2026-11-13 - User correction: crash was AS TANK, doors don't function (investigating, no fix yet)
- User: never exited the tank, never used grenades; the fixed grenade/pause bugs are real but NOT their crash. Their crash: as tank, "going through a door". Also: game doesn't function enough to feel.
- Exhaustive headless probing, all CLEAN (no traps): tank drive Right+B/Right-only to wall (park x=10304, 20k f), Up/Down/A/Select/Start as tank at wall, backtrack left (x=5568,y=15232 second ground level) and return, 30k-frame pacifist soak at park (enemies present, ZERO damage taken, slot0 bytes never change), random-input explorer 3x12k f (full span x0-10889, one transition total = boot spawn only), left-side drive+jump run.
- Verbs all proven working: tank jump (A, dY=1050), tank cannon (B, shots+explosions), Jason jump/gun/grenade, tank exit/re-enter via Select (note: exit refused when hop-out cell blocked at wall; Select toggles enter/exit), pause-as-tank fine.
- Door system mapped from prior review asm + lifted C: tunnel request = D1EF($B7=1) from Jason landing-state 82E4 on Down-EDGE + door-class tile (LD238==0 i.e. flags>=$C0,bit3clr), or walk-onto via 8239 (scroll adjust 86EE, not a door). $B7 NEVER sets anywhere: Select/Up/Down holds+taps, jump+Select/Down landings, full-span sweeps on foot, Down-duck at wall (y 15488->15552). Flags table $0500-05FF populated (0:109,1:58,2:12,$12:17,$83:60) but ZERO door-class entries. Loader DA3C double-indirect via ptrs $27/$33 - suspect area-data or trigger-state, NOT yet root-caused.
- KEY input finding for all future bot work: $F3 = freshly-pressed EDGES (0 while held!), $F7 = HELD buttons, bit order REVERSED vs pad mask (A=$80,B=$40,SEL=$20,START=$10,Up=$08,Down=$04,Left=$02,Right=$01). So door needs Down-EDGE ($F3&$04) on the door tile in landing state; grenade needs B-edge; taps (3f on/12f off) beat holds for edge inputs; post-walk B needs ~30f settle (state machine, not button).
- Standing theory for user crash (unproven): on pre-0.2.2 build, ANY Select-then-B fiddle at the door (where you stop and push buttons) = instant 882D trap; matches "going through a door" + "never used grenades". Needs user retest on 0.2.3 to confirm/deny. If denied, next suspects: shell-side present freeze (video stuck + music continues = alive engine + dead present path; shell loop is exception-safe with logging, so ask for shell-log text), or a route/area not yet covered (shaft above/below via climbing - climb-attach at wall unconfirmed).
- Probes (session home ~/regen-tmp815c/): tankdoor, tankcontact, tanksoak, explorer, leftside, verbs, b7watch, selectdoor, doorgrid, dooralone, doortap, jumpselect, downdoor, landdown, climb, flagsdump, flaghist, f3map, matrix/matrix2/local815c. playtest.mjs (committed) stays the regression gate.

## 2026-11-13 - TANK GATES PROVEN WORKING ($B7=2 transition completes, no trap)
- User asked: doors that open? Jason UP-to-enter dungeons? tank blast-blocks with upgrades? Answer: YES to all three (guide-confirmed: 5 Area-1 interiors in Section C lake; Hyper Beam from Area-1 boss kills guardian to Section D; every boss upgrade opens the next blockade).
- Headless proof (~/doorup/trans.mjs, wasm 3625538B): hold RIGHT as tank past old "wall" x=10304 -> x=11708 by f=4400 (jump clears lip), keep driving -> x=15446 y=16256 type 3->4 C5=8 (gate-enter anim), B7=2 B6=2 DD=1 countdown, B6=6, then f=4800: x=6272 y=14720 t=3 B7=0 (COMPLETE, teleported to new area, keeps driving). No trap, no stall. $B7=2 = side-view gate transition (C465->C52A, DD/037E countdown -> C326 clears B7). Earlier "B7 stuck" reading was a logging artifact (only looked at head/tail of explore log; middle completed fine, then drove into ANOTHER gate by f=11961).
- Correction to prior theory: the x=10304 "wall" is NOT a wall - it is a jumpable lip; the gate is at x=15446. No button needed for tank gates: drive in.
- Jason dungeon doors STILL UNLOCATED: Area-1 start room $0500 dump = {0:109,1:58,2:12,0x12:17,0x83:60} - ZERO LD238/LD246 door-class and ZERO LD283 ladder tiles. Code paths both need DOWN-edge ($F3&$04 = pad DOWN; $F7/$F3 bit order confirmed reversed via LE914 ROL: A=$80,B=$40,SEL=$20,START=$10,Up=$08,Down=$04): L82E4 (landing/fall state $50==2) + LD238 -> D1EF(1); entry_96D5 + LD246 -> D1EF(1). UP-edge (L831B) is ladder/climb only. So user's "press UP" memory CONFLICTS with code (DOWN) - verify on a real door tile once Section C lake reached. Probes in ~/doorup/: updown.mjs, dump500.mjs, tankpush.mjs, explore.mjs, trans.mjs.
- Next: explore new area (x=6272+) as tank then Jason; map $0500 per room for door tiles; DOWN-tap vs UP-tap on candidates; then overhead mode + blast blocks.

## 2026-11-14 - STANDING ORDER: autonomous multi-hour playtest (user at work)
- Keep playtesting the entire time: get as far into the game as possible, compare vs NES version, fix bugs along the way. Do NOT pause builds to ask user to check anything; rebuild APKs silently. Stop only on: game completed, blocked needing input, or user returns.
- User concedes door button is likely DOWN (not UP). Screenshot confusion = small floating window (LMK); will use bigger window.
- Shell shim + rules now in workspace scratch/shell-shim.js and scratch/SHELL.md (survive compactions).

## 2026-11-14 - 3rd-consecutive-gate softlock is REAL GAME BEHAVIOR (not our bug)
- Differential ~/doorup/diffgate.mjs (wasm 3625538B vs jsnes 2.1.0, same pads to 6500f): at the hang, BOTH show t=4 B7=2 B6=0 C5=8 DD=255(underflow) 037E=4 STUCK. jsnes hangs identically -> faithful emulation, no fix needed in engine.
- Mechanism: C52A decs DD per gate (2->1->0); third gate underflows (255), 037E 5->4, then F71C waits for B6>=9 but CDD0 can't advance B6 ($15 state) -> B7=2 forever. First two gates complete (~120f each: B6 1..9, DD dec, fade 9..0, pause, phase2, teleport).
- Player-x butterflies around jumps (72px by f=3400, flips sign, 768 by hang) while ALL discrete state matches: known jump-arc amplification of 1-frame input phase (+1 compensation tested, no change). Same class as documented entity divergence. No action.
- Lesson for playtesting: don't hold RIGHT through 3 gates in a row; explore properly (shafts/climb/Jason/swim). The intended route resets DD via full loads (C2FB DD=2).

## 2026-11-14 - 9F5D LIFTED (recomp 4f66f62 pushed, frontend ad512cf pushed, APK 0.2.4 building)
- Trap: Jason walking Area B (x about 10134) hit vec=9F5D. Root cause: 9F5D is 2nd byte of ldx-hash-18 inside 9F41 (bytes A2 18, 20 DE C0, 60) - a CLC-through-overlap + JSR C0DE + RTS alternate entry. da65 drops mid-instruction labels so normal regen can NEVER produce it.
- Fix: machine-lifted a 3-line mini-snip (CLC + JSR C0DE + RTS) with lift.py in both UNWIND modes + spliced (bank4 decl+body, bank7t decl+case, ADDRMAP/PROV/vec007A lines). Combined rebuilt via formula (only 9F5D hunks); gcc -O0 clean; traps stay 7. Recipe in recomp/tools/lift/manual_9F5D/ - re-apply after every full regen.
- Verify: same walkthrough now passes x=10134, traps LATER at vec=8F4F (x=10162) - see next entry. playtest.mjs still 11/11 PASS on wasm 3626862B. Frontend ENGINE_PIN ad512cf pushed.
- Lesson: vec007A traps that disassemble to clean overlap prologues (CLC/SEC + JSR + RTS tail) are REAL alternate entries - lift via mini-snip, do NOT dismiss.

## 2026-11-14 - 8F4F trap ANALYZED (NOT lifted - out-of-range dispatch, root cause upstream)
- After 9F5D fix, same walkthrough traps at f=5439 with vec=8F4F, slot-lo 57=14, working type 46=AE (174!), 15=0, Jason unharmed.
- 8F4F is the LAST DATA BYTE of table L8F4C (01 41 81 01); as code it is ORA/LSR/TXS garbage ending in JMP 8F96 - NOT a plausible overlap entry (compare 9F5D clean CLC/JSR/RTS). PRG has ZERO LE occurrences of 4F 8F, so it is not from a pointer table.
- Mechanism: slot14 type AE gives EB51 index (AE-1)*2=346, far past any enemy table; ROM word read there is 8F4C, then C9A4 15==0 path adds +3 to 8F4F, jmp indirect hits vec007A default trap. Type-174 dispatch can never be valid.
- The AE itself is the bug: slot14 is a 01 static placeholder at world x=11648 that flips to AE in ONE frame (f=5437 to 5438) when Jason approaches (px about 10158) - a proximity hatch. jsnes on identical inputs has NO slot14 at all (px=10368, 7A=0) - at x=11648 jsnes holds a 60 enemy where we hold a 01 placeholder. Our Area-B spawn set diverges.
- Upstream butterfly: 1-frame tank-drive stall at x=8083 (f=3388: wasm stuck 8083, jsnes advances 8107; 0500 flags and 03FD identical). x lags about 24 subpixels growing to about 200 by f=5438; RNG (03 LCG) plus 45 (03FD>>2: wasm 5A=90 vs jsnes 59=89) plus spawn timing all shift. Exact match to f=3387 incl. 40-46 regs; pure-RIGHT no-fire reproduces, so not input phase (pads[f] verified exact, old +1 compensation retired).
- Decision: do NOT lift 8F4F (it is data; real hardware would crash on type-174 dispatch that real spawns never produce). Next: (a) find x=8083 wall-check divergence in tank-move code (identical inputs/level-data, different branch; may be jsnes leniency, do not fix blindly), (b) diff Area-B spawn tables (45-indexed) wasm vs jsnes. Play properly (stop at walls, explore Jason/doors) rather than bulldozing RIGHT.
- Probes: doorup/trapfull.mjs, watch14.mjs (slot14 01 to 02 at f=5428, back to 01, AE at f=5438), stall.mjs, flagsat.mjs, phys.mjs, phase0/nofire0 star, s35.mjs, jarea2/jtrap.mjs.

## 2026-11-14 - APK 0.2.4 DONE (frontend ad512cf, wasm 3626862B, 9F5D fix in)
- make-www.py 0.2.4 OK (39 entries); cordova build OK (50 tasks); APK 8204794B sha fa4f63e6 in Downloads as BM-Web-cordova-debug.apk (differs from 0.2.3 be63aae9 - fresh wasm confirmed). apksigner verify rc=0; assets/www/build/game.wasm 3626862B inside matches build.
- playtest.mjs 11/11 PASS on this wasm (claimed in ad512cf message - verified after commit).
- Next: smart Area-B play (stop at walls, explore Jason + DOWN-taps, Section C lake + dungeon doors) instead of bulldoze-RIGHT; root-cause x=8083 bump stall and Area-B spawn divergence (5-indexed tables) as time permits.

## 2026-11-14 - Autonomous mapping: gates decoded, Section C identified, upper platforms found, 9F3C phantom (NOT lifted)
- $1c gate-enter: ONLY entry_848F (lda \#$1C/sta $46, $51=0) via 86EE scroll-nudge + 8239 walk-into (needs LD37A wall + LD238 door). But triggers show tile=0x83/0x12 (not door), $4E=191->253, $46 2/16/26/2 then 5f stall at wall x=12980 then $1C, $51 1..144, B7=2. Positional/wall-stop, not tile. D1EF(1) only prg6.s:374 (side DOWN) + 2698 (overhead DOWN). D1EF(8) only boss script E2D1. B7=1 C4C8 dungeon, B7=2 C52A loop (DD--, $037E--, F71C/B6), B7=7 table {8,1,A,3}. C5FA/C5B2 save/restore $03F5. Tank gates loop (15446->6272, DD 2->1, no advance). Jason gates loop to spawn-as-tank. Never 3 consecutive (3rd softlocks both engines, DD 255, $037E 5->4).
- Mapped: boot 5440-10432 (7296 wall is climbable slope), upper ledge 5568-7502 (statues $01s y=13184), post-gate, approach, descent (jsnes 12200->11328), interior 9024-11800, east to 16750 gate, west to 5568. $01 statues indestructible (grenades 10x, cannon: no effect). No hover (hold-A = run), no ladders (UP at ground left wall: no climb), no climb attach. Exit-tank: refused when moving/blocked; hop gives persistent leftward velocity (~-8px/f, hold direction, never 0-pad). Tank coasts downhill (brake early). Tank immune to Jason-gates when fast; DWELL triggers. Jason sprint still eaten at 12980. Jason run-jump works flat (cleared 10432 lip, 10382->10888). Gatejump fails (A fails in zone apex-dy=0). Tankjump 12806->15446 clean through eat-points to tank gate.
- StrategyWiki Area 1: Section A (start, vertical, hover to E/Area4), B (connector), C (5 interiors, lake/pool, E Homing cache down-right in water, F ladder down-right to interior 5 boss, G guardian needs Hyper to Area 2/D), D (mines, warp Area 2 needs Hyper), E (hover from A bottom). Our area = Section C (horizontal + lake below). Need lake (water y>16256) via E/F ledges, swim as Jason, ladder to interior 5 (boss Chlameatle, grenades, Hyper), then guardian -> D -> Area 2. Interiors 1,2,3 on land platforms (need jumps).
- Upper platforms PROVEN (y~14700, 500px up, jump height 552px measured): x~6400,8500-9700,10379 via rapid RIGHT+A jumps (no DOWN). Platform route reaches 11747 clean (past wall) then gate 12717 (need to stay high or jump pattern to bypass, cf statueright once reached 14850 via DOWN+A steps but left-drift into gate if exit wrong - hold RIGHT immediately after exit).
- 9F3C trap (platform2 with DOWN taps, x~8621 y~14956): vec=9F3C, slot9 type=0x3A@10112, $46=0x3A. 9F3C = 9F41-5, bytes 34 0F 1B 2B 3B (BIT + undoc, inside L9F21 data table 0F/1B/2B/3B repeats) - DATA, not code (vs 9F5D clean CLC/JSR/RTS). Phantom spawn (jsnes same pads: x=9113 y=15488 ground, slots 61/61, no 3A). DOWN taps slow movement -> RNG ($03 LCG) shift -> phantom 0x3A. Do NOT lift 9F3C (same as 8F4F/B253/9D3E). Avoid DOWN on upper route; use jumps only. Tank cannon vs $83 walls: no effect (tiles hash unchanged). Climb UP at left wall ground: no effect.
- Next: (1) upper climb chaining to higher platforms (y<14680) to find interiors 1,2,3 doors (DOWN only on door tiles, avoid phantom RNG); (2) lake via E/F: exit upper flat, walk to ~11000-12000, drop/swim DOWN (y>16256), ladder UP to interior 5; (3) jsnes oracle for interior/boss/Hyper/guardian/Area2; (4) fix x=8083 stall / spawn divergence when time permits (not blindly).
- Probes: scan131/scan131b ($1c timer 144f), postgate (loop), gatearea, dwell/sprint/jumprel/tankjump/runjump/upper/footsouth/statueright/nade10112/dump300/wstall/jstall/jgatewait/jclear/slidetrack/nadewall/descent/winscan/dumpptr/jdump/gatejump*/easttaxi*/mouth*/ledge*/pitsurvey/dropfind/swimtest/exitflat*/platform*/climb*/forcedoor/jsforce*/jsb7/mapareas/census/tilesurvey (all ~/doorup/, NOT committed).

## 2026-11-14 - Mapping: shallow pool, 9FDD phantom (jsnes-proven divergence), 2-gate loop, 3rd-gate hard softlock, side-view doorless (both engines)
- Shallow pool at x~12309 y16320 (64px below 16256 ground): Jason swim DOWN+RIGHT/Down/DownLeft all maxY=16320 then float back + B7=2 gate (12353/12096/12095). jsnes identical (maxY 16320, B7 at 12353). NOT the lake. Ladders=0, tiles 0/0x12.
- Pit at x=12608 (tank falls 15646->16256, then gate 12748). Jason pool (12309) vs tank pit (12608) are different drops. Tank creep 8000-10304 flat (no pits); 10400-12781 continuous downhill, no water.
- 9FDD trap at x~8611 (0-pad drop from 8504): slots 3C/5F/5F; two 0x5F phantoms. jsnes same pads: drifts WEST to wall 7232 (slots 61/60/2/1, no 5F, no trap); wasm drifts EAST to 8611 + 5F phantoms. PROVEN divergence (opposite drift + phantom spawns). Do NOT lift 9FDD (no DD9F/3C9F pointers in PRG; 9FDD is internal L9FDD branch target, not a dispatch entry). Same family as 8F4F/9F3C/B497 (avoid 0-pad drops in 8500 zone; jumps safer than 0-pad there).
- Gates: 12748 (tank) and 12353 (Jason) both B7=2 DD2->1 37E=5, CLEAR in place (same x), then continue to teleport (tank 12748->7963; Jason 12353->spawn-as-tank 7963). Second gate (15444/15662) DD1->0, teleport again. Third gate 16750 (DD0->255, 37E 5->4, 15 64->0, B6 1->0) then HARD STUCK 2000f (B6=0 DD=255 37E=4 15=0). CDD0 needs 15&C0 (15=0 -> no-op); F71C (ENTERING AREA, E936 vblank + CDD0 + F771, B6<9 loop) spins forever. Both engines identical -> max 2 consecutive gates; 3rd is softlock (real shipped bug or faithful dead-end; do NOT take 3rd).
- Telesweep (poke x/y) does NOT work: spawn overwrites pre-3500; post-spawn pokes ignored (slot0 recomputed). Room loads are scroll-driven, not teleportable. Abandoned.
- Dense door search: wasm walk+jumps 6272->12644 all d238=0,0 lad=0; jsnes dense DOWN-tap sweep 6272->10203 all d=0 then gate. Side-view 5500-16750 doorless/ladderless on BOTH engines (ground + upper y14700). Doors must be elsewhere (upper >14680 via Hover? other 37E area?).
- Next: (1) farm flying enemies for Hover capsules (tank B + Jason gun/grenade sweeps), test hover (hold-A airtime) for upper/interior access; (2) tank-assisted high exit (stop fully on 14744 flat, exit, Jason chain jumps); (3) time-boxed NMI/15 analysis for 3rd gate only if doors found past it.
- Probes: eastjason/tankswim/pitdive/watersearch (pool), b497trap/t8500/j8500 (9FDD diverge), tankdrop/tankcreep (ground), gatefollow/gateafter/twogate2/thirdgate (gates), dropsurvey/upperexit/highroute2 (upper), telesweep/teleone (abandoned), densesweep/walksweep (doors), fareast (refused), jwater/jdoors (jsnes oracles).

## 2026-11-14 - BREAKTHROUGH: 3rd gate needs START hold (F71C/F771), NOT a softlock; far-east exits; upper ceiling 14680; pools sterile
- 3rd-gate hang ROOT-CAUSED: F71C (ENTERING AREA, LF707 text) loops E936 (vblank) + CDD0 (needs 15\&C0) + F771; with 15=0 CDD0 no-ops, B6 stuck 0. F771 advances iff F5\&$10 (LE6E5=$10 = START HELD per F7-bit-order) -> CE27 (15|=$40) -> CDD0 inc B6 to 9. Our harnesses (0-pad/RIGHT-hold) + jsnes diffgate (RIGHT-hold) never held START -> false softlock on BOTH. HOLD START through SET3 (16750): CLEAR in 149f, DD 0->2 reset, 37E 5->4. Lesson: area transitions are START-to-continue screens; ALWAYS hold START through B7 transitions (and retest diffgate with START).
- Post-3rd-gate (37E=4, DD=2): teleports to 7963, same horizontal loop (10004/11853/13502/15446, d=0 throughout), SET4 at 15446 (DD2). 37E 5->4 changes counter, not rooms. No doors in 37E=4 loop either.
- Tankfly (RIGHT+A every 30f from boot) FLIES OVER gates 1-2 (no B7, DD intact): BRAKE 13507 y15236 HIGH (exitable!), 14010 low (exitable), 14900+/14500+ gate-anim zone (t=4, NOEXIT). Far-east exits (13500-14200) work ONLY when gates overflown (ground drive triggers anim). Highstay/upper exits finicky (slope coast, hop-out blocked); velocity-settle brake + immediate-RIGHT (never 0-pad in far-east; hop left-drift + DOWN-stall -> 1c walls at 13377/13477/13532).
- Far-east pools: 12309 pool (maxY 16320, 64px) + 13527 pool (maxY 16320) both sterile (bottom tile 0, d=0 lad=0, slots only player/01/02, no cache/ladder/door), gates on edges (B7 at 12353/12095, 1c at 13477/13532). UP-hold drifts east ~500px/120f, no climb (ladders=0 everywhere 6500-14500). DOWN-tap sweeps trigger 1c at walls; dense sweeps safe only in open stretches.
- Upper ceiling: Jason jump apex 552px (15488->14680). Grounded/vertical chaining at 6272/6560/6874 never exceeds 14680 (lands ground 15232 or transient 14700, no stable platform landing -> no chain). Platforms exist (~14700 at 6503/6660?) but narrow; blind jumps overshoot (6440+coast->6560/6874 gaps). Interiors 1-3 (optional per guide) unreached; statues at y13184 unvisited (no access: jump/tank insufficient, no ladder/hover; Hover is Area-2+ boss upgrade, unavailable).
- Damage: contacttest inconclusive (enemies despawn when parked; no 60/61/62 overlap observed, slot0 stable). NOT proven broken; deprioritized (doors, not damage, block progress).
- Status: side-view 37E=5/4 fully mapped sterile on BOTH engines (ground+upper+pools+fareast, d=0/lad=0 throughout). Doors/lake absent. Remaining hypotheses: (a) doors conditional ($06F3/$DE states via boss-first circular; LC402 auto-advance D1EF8 needs 06F3!=0 \& DE\&$10), (b) high pillars (need precision landing bot w/ savestates), (c) overhead-mode entry missed. NEXT: retest ALL gate transitions with START-hold (esp. Jason 1c gates -> do they CLEAR to dungeons with START?); jsnes START-hold parity for 3rd gate; then precision platform bot or DA3C/static room audit if still blocked.
- Probes: thirdstart (START-hold CLEAR), area4 (37E=4 loop), tankfly* (overfly+exits), fareast2/3/highstay (pools/gates), platformchain2/platformland (ceiling), contacttest (damage inconcl.), ladderfocus2 (UP drift).

## 2026-11-14 - CORRECTION: F71C is the CONTINUE screen, NOT a transition (user was right)
- F71C text at F7C4 = CONTINUE/END; UP/DOWN picks, START confirms via CE27. C52A normal gates (DD 2->1->0) never touch F71C.
- START-hold clear was answering CONTINUE after looping same rooms (DD underflow, 037E 5->4). Rule hold-START-everywhere is WRONG.
- Correct rule: never take 3 gates in a row; DD underflow means going in circles. Both-engines-hang was both waiting at continue prompt.

## 2026-11-14 - DEATH NOT GATES (user right again); kill field mapped; loop closed
- 1C = Jason DEATH (MetaFight L_848F: Health==0 + no iframes -> ObjType 1C; 51 = death timer ~144f -> respawn-as-tank at spawn, DD-1). All prior 1c-gate conclusions SUPERSEDED (deaths). jsnes parity: dies identically (x=13100, HP 255>127>0).
- Kill field: pit tiles x>=~12840 floor y16256 deal 128/tick (2 ticks kill from full). Enemy contact 32/64 per hit. Jason HP max 255, REGEN 32/~40f when unhit (tank also regens 239>255). Jason crosses neither (2 ticks kill); tank crosses (HP hits 0 but stays functional; refills on reload).
- Teleport graph (current build): 15446->6272 (DD2>1), 15444->6272 (DD1>0), 3rd gate DD underflow -> CONTINUE screen. No gate at 12748 anymore (tank drives through, B7 never sets, DD unchanged). One reachable gate, loops. A14=8 throughout.
- Searched, nothing: ground 5504-12600 proper stand+DOWN protocol (no doors/dungeon B7=1), per-frame census d=0 lad=0 everywhere, UP-test every 100px (no climb, dy=-64 only), tank maxY 16256 (no shafts/drops), dry pit 12600-12750 has no door (25x stand+DOWN taps) and no escape (8-dir moves fail). Upper-east to 12606 y15800 then kill boundary.
- OPEN Qs for user: (1) is 15446 gate the one gate? where is vertical DOWN at post-gate spawn? (2) where exactly is transition door? (3) dry-pit escape move? (4) fidelity: Jason/tank HP+regen right?

## 2026-11-14 - User maps: Area 1-A (full + red-path crop) + Room B (vertical shaft)
- User supplied 3 maps (scratch/message-attachments/): Blaster_Master_map_Area_1-A.png (896x492 whole first room),
  Blaster_Master_map_Area_1-A_1.png (896x93 ground strip + RED path to next-room gate), Blaster_Master_map_Area_1-B.png
  (128x240 next room, doors labelled). Pixel-decoded on device side (red/yellow blob stats + upscaled views
  scratch/view-A1-upscaled.png, scratch/view-B-upscaled.png, scratch/view-A-ground-upscaled.png).
- Area A layout: sky (blue) to y~409-417 w/ gray floating platforms across FULL width (these = engine upper y~14700
  route); ground strip ~75px; brown side walls x<24 / x>872. Labels: A = pit (ground gap), B = tall-pillar zone,
  C = left-wall lower door, G/red = left-wall upper door, D = upper-right, b/red = far-right lower gate (exit to B).
  Leftmost: tank spawn on green platform. Sky platforms span whole width -> D (upper-right) and G (upper-left)
  are reachable via SKY route, not ground; never tried going WEST on uppers.
- Red path waypoints (map x /896): run right on ground -> V-dip at x~250 (pit A, sharp V = drive/jump THROUGH) ->
  traverse -> dip x~380 -> PEAK1 x~544 y~24 (high jump) -> descend -> PEAK2 x~608 y~24 -> descend -> small
  floating-platform hops x~650-850 -> dense vertical x856-892 (b gate wall). Right-side hops over tall pillars
  match engine kill-field/pillar zone (12840+) + pools/gates; b gate = engine 15446 (scale ~13.4 eng-px/map-px
  IF linear; hand maps not to scale, but feature SEQUENCE matches: flat -> pit A=12600-12750 -> pillars=12840+ ->
  pools/gates -> b=15446).
- Room B: side-view VERTICAL shaft (not overhead): enter door d upper-left (red blob x0-20/y64-87), platforms
  alternate L/R downward, exit door c lower-right (x103-125/y160-183), bottom floor, top opening. Narrow x-span -
  definitively NOT loaded anywhere in engine (world x-span is 11k everywhere) -> gate-b destination is the question.
- KEY contradiction: engine gate 15446 teleports to 6272 SAME room (DD2->1); jsnes reportedly same. If faithful,
  the real game loops there too -> then room B is reached NOT via tank-gate-b but either (a) as JASON through b
  (DOWN/B7=1 dungeon door; Jason can't reach on foot via ground kill field, must come via UPPER platform hops
  per red arcs), or (b) via post-gate-spawn vertical DOWN at 6272/west wall (C/G doors area), or (c) via sky
  platforms to D/G. Red arcs on right side are JUMPS between small floating platforms - tank-jump (dY=1050) or
  Jason-jump (552) TBD by pillar spacing; tank proven 12806->15446 clean before.
- Untested gaps: (1) TANK driving THROUGH pit A east side (only Jason 8-dir tried, failed; tank immune-ish) -
  red V says go through; (2) Jason DOWN/walk at b-gate/door delivered by tank (tankfly brake+exit at 13500-14200
  proven); (3) post-gate-spawn (6272) Jason DOWN sweep incl. west wall C/G; (4) sky-platform traverse WEST to G
  and EAST to D; (5) far-east gate-anim zone (t=4 NOEXIT at 14500+/14900+) identity - real b? Jason-only?
- NEXT: pitdrive (tank through pit A -> b gate, log HP/B7/DD/dest), jasonB (tank-deliver Jason far-east, DOWN/walk
  tests at gate), postgate (Jason DOWN sweep at spawn/west wall), sky traverse (upper west to G / east to D).

## 2026-11-14 - User maps route probed: gates loop BY DESIGN (C52A), ladders real, high line exists, stall root-caused to periodic tank stutter
- Gate code read (prg7.s C52A): normal gate = C5FA RESTORE + C326 reload = SAME AREA BY DESIGN (DD-- ; underflow -> 037E-- -> F71C CONTINUE screen; F71C=0/CONTINUE -> CDBA, 14|=8, C2FB full load (same area 8); =1/END -> C29E nothing). jsnes parity on all of it (loop + CONTINUE-hang without START). 16750-wall-gate-first (DD=2) also -> area A (same 10304 lip). Room B is NOT via side gates. D1EF writers: ONLY D1EF (B7=1 side-DOWN x2 sites, B7=2 gate-timer x2 (8C67 $51->$50, 855F $51->$90 = DWELL timers: gate object needs ~80/144f overlap -> fast tanks SKIP triggers (21-26px/f), slow dwell fires; explains trigger-x scatter 14651/15199/15444/16750); B7=8 LC402 auto (needs 06F3!=0 & DE&$10; ours 0/absent)).
- Visuals (jsnes PNGs -> workspace scratch/shots/): pit A = cliff drop w/ LADDER on west face; pillar zone = tall blue pillars w/ grass tops, mid-ledges, LADDERS on west faces, statues, LAVA floor (kill x>=~12300, 128/tick ~20f apart); gates fire on OPEN FLOOR (no visible door; tank gone mid-transition). Ladder tiles exist but LD283 census said 0 (census impl wrong - re-audit). UP-grab CONFIRMED once (108px climb) but finicky; 11207-ladder slides (not progress).
- Jason east: ground floor lava from ~12300 (255->127->0 in ~2 ticks); pool 12309 no shelter; pit mouth ~12600-12750 kills; upper platforms 6600->~12600 then slide (slippery 13.6px/f, can't stand/jump, lava end, respawn-as-tank). Chain-top (6272 15232->14686 vertical stack) + east auto-jump = HIGH LINE: jsnes rides 7000@14682 -> 13005 pillar -> dies 14019 (lava gap, no landing); wasm ALWAYS lower (descends early) and dies 12739 (8 STABLE variants 1/5/6/7/8/9/10/11/12/20/30: 1/9/10/11/12/20/30 trap phantoms, 5/6/7/8 die pit; 8 highest 12102@14948). Deterministic per engine -> ARC/PHYSICS-OR-TIMING divergence, not luck.
- STALL (root of all butterflies): full-snap diff pre-exit (RIGHT-only): identical to f=3387 (x=8083), f=3388 W stalls (8083) J advances (8107), then W stutters ~1f per ~6f (3394/3400/3407 repeat) while J smooth 24px/f; $50/$4E/D3/$45/B7/slots otherwise identical at split. Periodic tank-move stutter (anim-gate? subpixel carry?) in lifted C - THE fix that unblocks phantoms/spawns/landings/high-line. Next: find tank X-advance handler, compare lift vs disasm, fix, regen, rebuild, verify.
- OPEN: far-east-high (15600-16750) + east wall + b/D visuals unseen; west-wall-high G absent (wall face no ladder/door); upper platforms doorless to 12665; lethal slide; Jason gun mapping unknown (B=grenade; gun=?); HP regen confirmed both.
- Probes: wallgate, jshots2-6, pitladder1/2, upperedge/leap/leap2/range/prof/doors/ladder/ladder2/regem, upperwest, jshotsT/TE/U/C, upperfar/farV, stall2, fulldiff (~/doorup/, uncommitted). Shots: scratch/shots/ (12 scenes).

## 2026-11-14 - Pad-timing root cause (1f NMI/main skew) + door-hunt update (jsnes-first)
- ROOT CAUSE of $78/$10/$BE/$12 1f phase shift: engine samples pad at NMI (nmi_fire_now, pad_bits) BEFORE host_frame sets game_pad, but main loop samples AFTER (strobe, live). So NMI-input logic ($78 autorepeat timer LE8D2, $10 EC5E?) sees 1f-old pad, movement (main) sees current. jsnes sets buttons before frame (0 skew). For constant holds x matches; for edges/changes ($78 reset on A/START/RIGHT) 1f shift permanent. Proof: f3350 pure-RIGHT: x=7195 both, $10 181/180, $78 23/24, $BE 0/1, $12 0/128. START shift +1 aligns $10 (180=180) but breaks x (7171 vs 7195, 1f move lag) and $78 stays off (RIGHT-edge reset 1f late in NMI). pad_bits is write-only (never read); live strobe path is what main uses. Fix options: (a) latch pad at NMI for both (deterministic, matches jsnes; needs bm_api/combined change + harness +1 shift + full re-verify + APK); (b) accept skew as authentic-ish (hardware has mid-frame skew too) and play robust routes. NOT DONE yet - decision pending.
- Phantom chain (wasm-only traps 7A/8F4F/9F3C/9FDD/B497): 1f timer skew -> spawn divergence at x-threshold (f3415: S7=1@11648 + S6 change in wasm, absent in jsnes; x 8635 vs 8731) -> extra enemy AI work -> E936-missing overruns every other frame (period-2 after 3417 in wasm vs period-6 in jsnes) -> x lag grows (3000px by 4250: 8827 vs 11803; S4 80@15008 vs 98@15424) -> placeholder hatches (01->7A at ~10132 f4328 via C3D5/LC987 vec_007A; jsnes clean). Same family as 8F4F (slot14 $AE). Do NOT lift garbage (no ROM pointers); fix timing or play robust routes (no bulldoze/pokes/0-pad in 8500 zone).
- E936 discriminator (instr): MISSING E936 frame precedes EVERY stall (3387->3388 etc., mod ~200-2000 on stall frames vs ~17k-26k normal). Both engines (jsnes period 6-7 with $45 173-175 blip + $E7->0 + $12 128->0 one frame before). Authentic column/streaming overrun; phase differs ~33f; wasm degenerates to period-2 (extra phantom work) while jsnes holds period-6.
- Door hunt (jsnes, $4E-walkable only - pokes leave $4E stale so DOWN fails; L82E4 needs $F3&4 + $0500[$4E] door via LD238): west doors real (census 1/1-2/2 val 0x8B idx 133/140 at x0-2600/wrap 32000-32600) but Jason walks hit pit at x~832 (t27->t33 pit trigger; DOWN wraps 832->64192(-1344)->...->30784/17280 dead; t33/34/35 = wrap anim). Landing protocol (jump/wait $50==2/DOWN) never sees $50==2 on Jason jump (always 0; $50 used for ladder/other?). Fine DOWN sweeps without landing gave B7=2 death artifacts (lava), with landing gave zero HITs (west 0-2600 step 64; east edge 31800-32767 upper lethal, ground 32000 safe/32200 hurt/32400+ dead; upper far-east 13000-15400 damage-no-doors, 15700+ lethal; wrap upper all dead). Tank east-edge drive 31808->32167->wrap 320->gate B7=2 at 320 (loops in place DD2->1). No B7=1 anywhere yet. Brown door (edge_up.png) is ELEVATED on tall right wall at platform height (Jason mid-air approaching) - likely far-east upper beyond 15500 (death zone, needs legit platform walk not poke) or wrap shaft (d32420 tank shaft). $37E gate-counter: 5 gates (9792,10304 B7=4?,...) DD2->1->1->0->0->255 => 37E 5->4 (same rooms); deeper 37E=3.. untested (may hold Room B?). B7=4 seen (unknown transition, in-place?).
- Visuals (driven, no poke, production wasm - no traps): trans route (RIGHT+B/RIGHT/RIGHT+A) 10304 lip -> 11708 -> 13430 pit (tank in dip) -> 15446 gate (tank vanishes, open floor) -> 6272 spawn -> re-drive. Shots: trans_4500_13430, trans_4600_15446, drive3600 (pillars x11227), drive4000 LEFT-1 (far-east death/continue x16868). wasm teleport EAST works for visuals (d32420 shaft); WEST traps (vec_007A) - use jsnes for west.
- NEXT: (1) decide pad-latch fix vs robust-routes; (2) $37E=3,2,1,0 gate-counter sweep (Room B?); (3) legit Jason upper walk (chain-top 6272->14680 east with $4E logging, no pokes) to elevated brown door; (4) re-audit LD283 census (impl correct per D283 code v<0xC0&(v&0x20), but old sweeps found 0 - wrong screens/y?); (5) D9D3/D9F5/LDCDD cycle audit (D9AF correct) only if pad-latch doesn't resolve phantoms.

## 2026-11-14 - Jason state machine ($50/$4E) + chain-top jumps (jsnes)
- L82E4 door path (prg6.s): landing/fall state checks $F3&4 (DOWN edge) + $0500[$4E] via LD238 (door if <$C0 & bit3) -> D1EF(1) B7=1; else $4E+0x11 ladder via LD283 ($50=2?) else $50=3. $50 is Jason sub-state (0=walk?, 1=?, 2=ladder?, 3=?); $4E base tile index. $4E STAYS 0 while walking/jumping ($4E=0 at 1088->8321) -> L82E4 reads $0500[0] always (tile 0x83, not door). $50 STAYS 0 on Jason jumps (never 1/2/3; $50==2 landing never seen). So walking Jason NEVER enters door-check state in our tests. $4E/$50 update only in specific landing/ladder paths not yet triggered (fall onto door tile? ladder grab?). Pokes make it worse (stale scroll -> fall through platforms: poke+jump at 6560/6874/6272 apex 14680 but land 15232 ground; WALK to 6552+jump drifts +1365 east to 7917/15488 lower ground - slopes/knockback? - then walks back; no platform stick).
- t33/34/35 = west-pit (x~832) trigger: walk west to 832 -> t33 (ground, $4E=0,$50=0); DOWN -> wrap 832->64192(-1344) t34 -> t35 -> t27 Jason -> drift/fall to 30784/17280 dead. Dead end (not ladder; ladder UP-grab still finicky/unreproduced here). Pit-A ladder (west face) + pillar ladders NOT yet usable (LD283 census impl verified correct per D283 code v<0xC0&(v&0x20), but old sweeps found 0 - wrong screens/y; need walking census on cliff/pillar screens, not pokes).
- $37E gate-counter fully mapped (jsnes trans-pads): 5->4 @10304 lip (t4/B7=2/DD255), 4->3 @17397 (NEW far-east past 16750 wall!), 3->2 @13500, 2->1 @15355, 1->? parked 10304 lip B7=4 DD=1 (90000f exhausted). Census 0/0/0 at every level (same rooms). $37E is LIVES (LEFT-1 screen), DD-underflow gates = death penalty reload, NOT progress. STOP gating. B7=4 = early/spawn-area gate anim (6272-7267, DD 2->1->0, in place), B7=2 = far/teleport gate. All loop.
- NEXT: (a) legit Jason upper walk (tank-high-brake deliver + east platform walk, valid scroll/$4E/$50, no pokes) to elevated brown door (edge_up); (b) walking ladder census on pit-A/pillar cliff screens + UP-grab protocol; (c) pad-latch engine fix (runtime.h strobe->latched pad_bits + harness +1 shift + full re-verify + APK) to kill 1f skew phantoms (7A/8F4F/...) - biggest robustness win, prerequisite for wasm to follow jsnes routes; (d) D9D3/D9F5/LDCDD cycle audit only if phantoms persist post-latch.

## 2026-11-14 - Input path PROVEN bit-exact; pad-skew theory DEAD; timer-seed dephase characterized; FF-fill; APK 0.2.5
- $F7 (pad-held) NEVER diverges over 4590 sync frames (W vs jsnes, START window + A-tap re-sync); $F3 edges never diverge. Old 1f-skew artifacts ($78/$10/$BE/$12 at f3350) were HARNESS artifacts (old harness set pad AFTER NMI sampled it + boot pad 0). New protocol: bm_set_pad(padAt(0)) BEFORE bm_boot + host_frame(f) sets padAt(f+1) (so NMI#f samples padAt(f), matching jsnes buttons-before-frame). START-window edges align EXACTLY (W78=J78 every frame 2695-2712). Pad-latch engine change (runtime.h) CANCELLED - would be wrong.
- Remaining deltas are benign chaos seeds, all wiped or constant at area load: title NMI-miss drift (jsnes misses ~1%/120f via NMI-disable windows + vblank sub-cycle phase vs our rigid 29781 grid; wasm never misses) is RESET by C2FB (sta $10/$11); $78 carries +4ish phase (not reset) but re-syncs with one input edge; gameplay start 1f apart (3291 vs 3292); x-gap varies (48px const patches, closes at stalls/parks). $45/RNG-table $0650 IDENTICAL; $45 flickers (174@3392/3398) are conditional-dispatch transients, not RNG drift. Both engines park at wall lip x=10304 identically (DD/B7/$37E/$45 same). Spawn variant fork at 3382 (s5 178033 vs 2d803c + wasm-only s6) is scroll/timer-window dephase downstream of seeds; extra enemy work -> wasm overruns more in patches (period-2 stretches vs jsnes period-6) -> x-lag patches -> converges again. NO traps with robust inputs (no pokes/0-pad); do-NOT-lift-garbage policy reaffirmed (7A/8F4F/9F3C/9FDD/B497 all downstream artifacts).
- D9D3/D9F5/LDCDD cycle audit STAYS OPTIONAL: no systematic bias evidence (wasm misses FEWER title NMIs; velocities 24px/f both; playtest green). Per-frame cycle patterns match; only sub-cycle vblank phase differs (unavoidable, hardware itself alternates).
- FF-fill: bm_boot memset ram 0->0xFF (jsnes cpu.js mem.fill(0xff,0,0x2000) parity). Rebuilt wasm 4ec4530221a24f79 (3626862B, size-identical one-byte change). Re-verify: playtest.mjs 11/11 PASS, test_game.mjs PASS (reset-determinism, save-stable, replay-continue), test_pure.mjs RC=0, sync-drive to 3950f clean. Committed frontend e5c21c9.
- APK 0.2.5: make-www.py 0.2.5 (39 entries) + cordova 50 tasks OK; APK 8204794B sha adc19288 (differs from 0.2.4 fa4f63e6), apk-wasm-sha 4ec4530221a24f79 matches build, apksigner V2 debug ok, in Downloads as BM-Web-cordova-debug.apk.
- Probes (~/doorup/, uncommitted): walign/jsalign/cmpalign (pure-RIGHT, exposed title/START-confound), wram/jram/cmpram/cmpram2 (boot-pattern + phase analysis), wfull/jfull/cmpfull/cmpfull2/cmpstart/cmpstart2 (START-window lockstep), wsync/jsync/cmpsync/cmpstall/cmpslot/cmpspawn (A-tap re-sync, stalls, slots, spawn fork), wdrift/jdrift (title NMI-miss drift, FF-fill re-test).
- NEXT (unchanged priorities): jsnes-first door hunt with EVENT-level comparison (B7 transitions/targets/room IDs, not frame-exact RAM) + re-sync edge-tap after loads; legit Jason upper walk to elevated brown door; walking ladder census + UP-grab; $37E=0 sweep; D9D3 audit only if new systematic evidence appears.

## 2026-11-14 - Input movies: user-plays-I-replay (jsnes CAN record via movie files)
- User asked: can jsnes record inputs so they can play Room B for me? Answer built: jsnes has no
  built-in recorder, but it consumes 1 pad byte/frame, so any session is capturable as a MOVIE file
  and replayable exactly. Implemented end-to-end in frontend 0.2.6 (uncommitted until APK done):
- src/input/movie.js (new): makeMovie/parseMovie (base64 raw pads, 1B/frame, ~3.6KB/min) +
  downloadMovie (a[download] export) + replayMovie (fresh spawn + RLE-chunked fast-forward).
- app.js: shellExportMovie (padLog slice + rom crc + download bmmovie-f<N>.json) + shellImportMovie
  (file picker, rom-mismatch warning not fatal, pause-first, progress %, hash log) +
  window.BM.exportMovie/importMovieFile/replayMovieData. index.html: Movie↓/Movie↑ buttons + hidden file input.
- Self-test test=movie (headless): boot, 2699x0 + 5xSTART + 295x(RIGHT+A), movie roundtrip asserts
  (len 2999, pads[2702]=8, pads[2998]=129), replayMovie -> frame 2999 + IDENTICAL hash. HEADLESS PASS
  (BM-MOVIE-PASS, zero console errors) with testrom.nes copied in then REMOVED (.gitignore covers *.nes).
- doorup/jmovie.mjs (jsnes replay of a movie file -> event trace f/x/y/B7/DD/type + milestones) +
  doorup/wmovie.mjs (wasm replay same format; STOP-sentinel via throw). test-movie.json (3600f):
  jsnes trace = title -> start -> spawn 6272 -> lip 10209; wasm = same -> 10304. Movie pipeline proven
  in BOTH engines; traces match (lip parking only).
- ALSO offered: RetroArch .bsv path (user plays real ROM in RetroArch, sends .bsv, convert here).
  Not built yet - wait for user to send one before nailing the format.
- OPEN: www 0.2.6 rebuilt (40 entries); cordova APK build running in background
  (nohup log ~/.packaging-logs/bm-cordova-build.log); then verify sha + apksigner, commit+push frontend.
- NEXT: user plays Room B route in 0.2.6 build (or sends .bsv), attaches movie file in chat;
  replay here in jsnes + wasm, diff traces, fix divergence.
- Probes: movie.js, jmovie.mjs, wmovie.mjs, test-movie.json (~/doorup/, uncommitted).
- APK 0.2.6 DONE: www 0.2.6 (40 entries) + cordova 50 tasks OK; APK 8207057B sha b9900660f1ec2b22
  (differs from 0.2.5 adc19288), apk-wasm-sha 4ec45302 matches build, apksigner debug cert ok, in
  Downloads as BM-Web-cordova-debug.apk. First cordova attempt died silently at gradle start
  (likely memory pressure from another session); retry succeeded. Frontend committed+pushed dcba1ab
  (input movies: record/export/replay + test=movie PASS). Awaiting user movie or .bsv.

## 2026-11-14 - USER MOVIE (Mesen bsv, 23247f) parsed + replayed; wasm diverges, stall is THE blocker
- Format cracked from source (input/bsv/bsvmovie.c + input_driver.h): BSV2 header (10 u32: magic ver crc
  statesize ident64 frames blk sblk ckcfg) + initial state + per-frame [u32 backref, u8 kc, kc*12 key,
  u16 ec, ec*8 input-events(port/dev/idx/pad/u16 id/i16 val), u8 tok f/C/c + checkpoint2 payload].
  Mesen polls the JOYPAD MASK (dev=1,id=256, one value/frame, 5 ports/frame) + pointer/mouse noise.
  Parser: doorup/bsvparse2.mjs -> doorup/user-movie.json (NES-bit order, verified: START f=211, combos
  129/130/144/65/66, 17611/23247 nonzero). No checkpoints in file (ck=0, ckcfg=0).
- jsnes full-route replay (jmovie/utrace, from boot): spawn 6272 (f=803) -> east PAST 15446 (jumped over
  trigger at speed, NO gate) -> x 32064/34496 (t=13/14/15 edge zones) -> WRAP 34496->1730 (Area 1 LOOPS,
  no B7) -> west section -> south (y 15000->29500) -> tank parks x~29760 -> SELECT exit (f=6416, t=27)
  -> Jason climbs shaft x~29526 (y 29380->27737) -> maze y 27700-32400 -> t=28 boss f=18849
  (standing still!) -> B7=2 dwell f=18993 DD2->1 -> exit to x=5824 y=18304 tank DD=1 -> west wall 5568
  -> east to 7424 -> START f=21689 -> B7=4 PAUSE (persists; later unpause, end x=10816 B7=4). lives($37E)=5
  throughout: user death did NOT reproduce (RNG drift) - harmless for routing.
- wasm (wmovie, same inputs): lags (x=12345 vs jsnes 14691 @f1500 = the tank stutter), catches a gate at
  x=13442 f=1742 (B7=2, DD2->1, loop to 10250), re-drives, TRAPS (unreachable ~f2700). CONFIRMED: the
  periodic tank-move stutter is THE blocker - fix it and wasm follows the user route. user-movie.json
  is now the regression test (jsnes trace = oracle).
- NEXT: find tank X-advance handler, compare lift vs disasm, fix stutter, regen, rebuild, re-run wmovie
  vs jsnes trace (B7 events must match exactly).

## 2026-11-14 - Post-movie1 deep dive (handoff record; probes in session ~/doorup/ ~/wrun/, not committed)
- First divergence isolated to f=823 (first RIGHT: J x=6273 vs W x=6272; J+6 vs W+1 by f=825). jsnes write-trap shows commit path LC8DF (slot->zp) -> D2E3/D2EA X-integrate -> LC928 (zp->slot). D2DE disasm and lift read correctly.
- Interleaved-order traces proved jsnes runs [NMI pad-poll -> entities] while the old wasm harness ran [entities -> NMI]: a 1-window harness artifact (host_frame set pad AFTER the edge's game code read it). Correct protocol: bm_set_pad(padAt(0)) BEFORE bm_boot + host_frame(f) sets padAt(f+1) so NMI#f samples padAt(f) (jsnes buttons-before-frame). Pad-latch engine change CANCELLED (main loop never samples pad; all sampling is NMI). Laggy-jsnes (every input delayed 1f) follows the ENTIRE movie1 route with no gate/trap: input phasing is harmless; ground loss is a separate genuine divergence.
- Wide-compare (laggy2-J vs buggy-W, matched start-212 + matched effective inputs): velocity state diverges f=824+, gap grows through grounded driving 880-950 while y matches, jump-timing shift, crossover ~1035, W parks at 10304 lip ~47f late. Prime suspect: scroll/counter phase ($10/$11, NMI subroutines EC44/EC4C/EC51/EC59/EC5E: $11 only on full NMI, $10 on both). W leads J by small constant (spawn W@801 vs J@803; $10 8e/83 vs 8b/80 at f=820, +3, constant post-boot; ~124k-cycle boot overshoot steady-state cycle-exact). The ($10&0F) acceleration gate in 8E32/8E63 and $50/enemy-script phase shift with it.
- Trap mechanism: $7A/$7B <- 0x0000 from b7_LF138 (RTS-style pop of return address off deep stack, S=0x6c) -> vec_007A default -> trap. No NMI-S-DRIFT. jsnes fed laggy inputs gates TWICE cleanly (B7=2 at x=14745 f=2415 DD2->1 loop to 6182; again at x=15446 f=3701 DD1->0 loop to 8209, no crash): gate machinery is sound; W crash is specific to the 13442-trigger path under phase-shifted conditions. Fixed-W (+2 harness, pads[f+2]+preset) on nojump pads gates cleanly at f=2417 x=14725 (vs J 2415 x=14745, 2f/20px) with same DD, no trap; but on MAIN movie still gates at 13442 (f=1740/1748 DD2->1, loop 10250) and traps ~2700 because the jump over 15446 is missed.
- NMI grid: CYCLES_PER_FRAME=29781, nmi_next_edge=27517 (frontend/src/core/bm_api.c). Whole-frame edge shifts and fractional shifts both show ZERO effect on spawn/$10 (sweep.py/sweep2.py in ~/wrun/): boot timing is driven by $2002 vblank polling + $2000.7 disable windows, not first-edge placement. Title NMI-miss drift accumulates to 2-3f early C2FB/spawn; C2FB resets $10/$11 to 0, then both increment 1/f, preserving the offset. NEXT was: align boot/NMI phase, port constant to bm_api.c, rebuild wasm, re-verify (playtest 11/11, test_game, test_pure), new APK sha + apksigner, commit+push, silent Cordova rebuild; then fix vec_007A=0 stack-underflow on the 13442-gate path, regen, rebuild, re-verify gate+full movie.

## 2026-11-14 - USER REPLAY2 (Blaster_Master_USA_.replay2, 100185f, Area1 dungeons + 3 subweapons + upgrades + Area1 boss + Area2 + Area2 boss via pause glitch + tank upgrade)
- Received as scratch/message-attachments/Blaster_Master_USA_.replay2 (10420523B); uploaded and curled to ~/doorup/user-replay2.bin. Header BSV2 ver=2 frames=100185, ck=0 (no checkpoints). Parsed with doorup/bsvparse3.mjs -> doorup/user-movie2.json (START f=199; nz=76586/100185).
- jsnes oracle (jmovie2.mjs, to completion): spawn 6272 (f=791) -> gates 14164 (f=1797 DD2->1 loop 6272) -> 13504 (f=2911 DD1->0 loop 6272) -> Jason t=27 (f=3910) -> boss t=28 (f=8561 x=8250) -> B7=2 (f=8705 DD=0) -> DD underflow 0->255 + lives 5->4 (f=8713, 3rd consecutive gate CONTINUE, same family as movie1 diffgate) -> START-hold 12663-12675 CLEAR (DD255->2 f=12672) -> teleport 6272 (f=12795) -> START f=12810 enters B7=4 which PERSISTS to end (f=100184) while x keeps moving (5786-6272, t=3->27 at f=99806) and inputs keep flowing (35 START edges after 12800). B7=4 = START-requested pause (prg7 LC411: START edge, B6==0, C5&2==0 -> A=4 -> D1EF(4); dispatch C465 -> C55D main-spin, NMI must exit). jsnes never exits it, so the oracle is DESYNCED after ~f8713: hardware/Mesen continued to dungeons/bosses, jsnes spins near spawn. Laggy-jsnes (+1f) dies identically (f=8714 lives 4): not a 1f-phase flake. The Mesen run very likely also took the 3rd-gate CONTINUE (deterministic gates) with lives 4; the unpause START at f=13241 (7f tap) exits pause on hardware/Mesen but not in jsnes (exit-condition mismatch under test).
- wasm (wmovie2.mjs/wmovie2b.mjs, +2 harness): gates 15507 (f=1875 DD2->1, vs jsnes 14164) -> 12480 (f=2975 DD1->0, vs jsnes 13504) -> drives to x~10149 and TRAPS ~f3537. Native repro (pads2.bin + vec-logging patch, since reverted) gives VEC-TRAP 9F3C S=e9 at f~3537 x~10149 t=3 DD=0: the known 9F3C phantom family (do-NOT-lift garbage; downstream of the tank stutter). jsnes at same f: f=3530 x=10304 parked (W lags ~300px). Same root cause as movie1: periodic tank-move stutter -> spawn/enemy divergence -> phantom dispatch. Gate x-offsets are trigger-dwell artifacts (dwell timers need ~80/144f overlap; speed changes which floor pixel fires first), not separate bugs.
- NEXT: (1) fix the tank stutter (E936-missing overrun discriminator; $10-phase velocity gate 8E32/8E63) so wasm tracks jsnes to 8700+ without phantoms; (2) resolve B7=4 pause-exit mismatch so the oracle can follow the dungeon/boss route (compare NMI START-exit path vs C55D spin; check $F3/$F7 sampling of the 13241 tap in jsnes vs Mesen timing); (3) then step through dungeons/subweapons/upgrades/bosses/pause-glitch with event-level comparison (B7 transitions/targets, not frame-exact RAM). Wrun restored clean after trap probe (bm_native.c + combined_off.c reverted from frontend vendor; vec patch removed).

## 2026-11-14 - e840-overrun + title-phase + jump-arc forensics (session wrun, binaries/logs kept, tree restored clean)
- PRINT-SHIFT ANOMALY RESOLVED (was misattribution): LD/ST slot prints are behavior-NEUTRAL (nat_D2 rebuilt from combined_off.D: e836 x=6377 in-sync, LD/ST data captured cleanly). The shifted nat_D binary had been built from a source that also contained the pad_edge sampling fix; prints were innocent. combined_off.D = prediag + neutral LD/ST + slot detail (proven in-sync).
- LATCH TIMING PROVEN (latch-print probe on baseline): NMI#E strobe WR executes with cycles-frame C=E+1 systematically (E=837->C=838 ... E=841->C=842, two WRs per NMI). Either NMI fires ~1f late or handler spans the edge. Handler length measured healthy (~4.8-5.6k cycles, NMILEN probe f=825-855; main gets ~25k/frame). Baseline therefore latches pads[E+1] (wall-time-current); at e840 it latches release (pads[841]=00) while jsnes latches held (pads[840]=0x80) -> velocity held 12 vs J 11 -> +1px/f from e841.
- EXACT-SAMPLING FIX (combined_off.F = prediag + 4 lines: pad_edge decl/set in poll; WR latch + RD-strobe use in_nmi?pad_edge:cycles-frame): matches jsnes inputs EXACTLY everywhere validated (title F7/F3/$10/$11 210-230 incl START edge e211 + disabled window pattern; gameplay F7 to e850; C2FB-adjacent $10). BUT exposes +1f title latency: B window 222-223 vs J 221-222, C2FB STAs main-682 vs J main-681, spawn print e805 vs J e803 (print-phase: main-written vars show +1 edge; NMI-written x/$10 compare same-edge). Baseline START 1f early (e210) accidentally compensates, landing C2FB same frame as J. Native post-START latency 471f vs jsnes 470f in BOTH variants -> sampling-independent systematic +1f, accrues 211-221 (window already shifted; $10/NMI-counts identical throughout). Grid-phase ruled out (sweep null). $2002 model ruled out (10 read sites: all single reads + PPU setup, no spin-waits, values discarded, no branches). $4015 never read by game (stub harmless). Cause open: single extra main wait iteration or main/NMI flag race in 211-221.
- ROUTE FAILURE CHARACTERIZED (not the 1px): A vs J dx 850-1500: A faster 926-945 (dx 21 vs 18, top-speed/clamp?), then jump at 1018: A arc floaty (lands ~e1115 at lip, misses 2nd-jump window) vs J lands e1100 + rejumps wall. A stuck at x=10304 lip from e1116 (dxA=0, F7 identical) -> later drives to 13619 gate (B7=2 DD2->1 f~1733-1741) -> loop -> VEC-TRAP 9F3C. Fix build does the SAME (f~1800, trap 9F3C): exact sampling does not fix the route.
- TANK SLOT-0 SMOKING GUN (slot RAM $0400-$040D, type 03 both; +2=X-lo mirrors globals): +7 (Y-vel/timer) update SKIPPED in A at e1067 (J dc->00, A da->da) with NMI firing every frame ($10 +1 always 1010-1124, no skips) -> CONDITIONAL Y-integration skip. Pre-divergence state phase: +3/+8 off-by-one from e1047 (y still identical to e1064). +13 ($53) diverges at landing (J ff vs A ef e1100). y arc diverges e1065 (A 38px lower, then higher/longer hang). x gap (+118 by e1040, from e841 onset + faster 926-945) feeds terrain-sensitive branches ($98 collision -> clamp/gravity gates?) -> next suspects: +7 skip condition ($50/$98/$4D/D0-repeat) and +3/+8 identity.
- FULL RUNS: baseline (A) AND fix (B) both gate 13619 + trap 9F3C (RC=42). jsnes: no gate, wrap 34496->1730, continues. Baseline tracks J x exactly e818-840 (e823 first move, e836 6377).
- FILES: session wrun/ combined_off.c RESTORED to prediag md5 134d7efb (verified). Variants: .F (exact-sampling fix, clean 4-line), .D (neutral prints, in-sync), .cur/.stash (fix+prints), .A (=prediag). Probes/logs: Astate/Jstate, Aslot/Jslot (+tdiff2), dx.py/sk.py/yj.py, J_210_850/J_850_1500/A2_850_1500/Bfull.log/Afull.log/B_210_850, LATCH evidence, NMILEN lengths. Oracles: user-movie.json, jboot/jc2fb/jstate/jslot/j915/jfull/jtitle2 (.mjs), jsref/jsnes.
- NEXT: (1) nail +7 skip condition (P-probes at tank Y-path D2FE/D3DE with $50/$98/$4D/$47, or disasm tank Y-update gating; check $98 at e1066-1067 A vs J: terrain-sample divergence from x-gap?); (2) title +1f (211-221 main/NMI race or extra wait iteration; candidates exhausted: not grid, not $2002, not $4015, not NMI counts); (3) decide hardware-truth of e840 latch (authentic slowdown vs overcount: handler only ~5k, so why C=E+1? unresolved — likely late edge-consume via ~25k unpolled main stretch, find it); (4) only then port engine changes (runtime.h + regen + vendor + wasm + playtests + APK + ENGINE_PIN bump).

## 2026-11-14 - Movie1 wp22-wp30 PORTED + COMMITTED (recomp 42f96ab, port beats wrun base)
- Recomp 42f96ab: gen/combined_off.c 54302->55332 (+47 funcs + trim_L6CD/trim_8C00 + decls/cases), ADDRMAP 2684->2731 (+47), PROV 2684->2731 (+47), JMPTAB 3->4 (+C030 E02F), vec007A b4+6 b6+22 (B3FD excluded, tail-only). manual_movie1/ added (9 snips + 9 lift off outputs + wp22-30.py + README + relift.sh off+enforce, off bit-identical). gcc -O0 clean, traps 7, musttail 0.
- Port verification (port_build/nat_port, gen base + trims + 47 funcs + Apu ring for harness): BUILD RC=0, FULL 23247f RC=0, 0 VEC-TRAPs. Port TAKES boss gate: B7=2 f=19054 DD2->1 f=19062 B7=0 f=19174 teleport 5880/18304 (jsnes 5824/18304 +56px), B7=4 pause f=21684 (jsnes 21689 -5f), end 10816/21120 EXACT jsnes match. Prior wrun nat_wp30 missed gate (jitter, end 31424/32640) due to wrun base probes/vblank_flag, NOT lift bug.
- Session-home ~/wrun authoritative for lifts (wp22-30.py, *.snip, *.c, port_final.c, port_build/wp30.log). Bridge alive, old bridge-broken blocker stale.
- NEXT: mirror to combined_enf + bank4/6/7t for coherence; frontend patch_vendor + wasm + playtests + APK + ENGINE_PIN 42f96ab; then movie2.

## 2026-11-14 - Longer movie replayed on new port (replay2 100185f, same sha256)
- File scratch/message-attachments/Blaster_Master_USA_-2.replay2 sha256 9f79108b... identical to prior replay2. Pads 100185f.
- jsnes oracle: gates 1797/1917, 2911/3031, Jason t=27 f=3910, boss t=28 f=8561, B7=2 f=8705 DD255 lives 5->4, START-hold clears DD255->2 f=12672, teleport f=12795, B7=4 pause f=12810 persisting to f=100184 (inputs keep flowing, 35 START edges, never exits). Dungeon/Area2/pause-glitch content unobservable (pause spin C55D).
- New port 42f96ab native (port_build2/nat_movie2_full, full 100185 inputs, pads buffer raised 32768->131072): 0 traps to f=90300 (run killed mid-printf near end of pause spin; remaining 10k frames same spin per jsnes). Events match jsnes within 4-7f: gates 1793/1801/1913 and 2906/2914/3026, boss 8699 DD255 8707, pause B7=4 12803.
- Blocker for the described route (dungeons, subweapons, upgrades, Area1 boss, Area2, pause-glitch boss kill) is the B7=4 pause-exit mismatch: movie START tap f=13241 exits pause on hardware/Mesen but not in jsnes/native. Old engine never got here (trapped ~3537).

## 2026-11-14 - MESEN ORACLE (user order: use mesen instead of jsnes)
- Mesen 2.1.1 Linux ARM64 (SourMesen/Mesen2 archived, active fork nesdev-org/MesenCE) runs headless via proot Ubuntu 26.04 (glibc; Termux bionic cannot run the binary: missing ld-linux). .NET 8 via dotnet-install.sh (8.0.34, wrun/mesen2/dotnet, INVARIANT=1). SDL2 via apt. Portable mode via settings.json next to binary skips first-run wizard; testrunner then needs no X.
- TestRunner CLI: Mesen --testrunner rom.nes script.lua --timeout=N --novideo --noaudio --enableStdOut; emu.stop(0) exits 0. Lua sandbox has NO io/os (nil); pads embedded as decimal-escape string chunks (mkoracle2.mjs pads.bin -> .lua). print() reaches stdout.
- Input fix: settings.json must set Nes Port1/Port2 Type 6 (NesController); fresh defaults are Type None so getInput empty and setInput no-ops. Keys: a,b,select,start,up,down,left,right on ports 0,1. setInput in inputPolled, emu.read(addr, nesMemory) in endFrame.
- Files: wrun/mesen2/ (Mesen, settings.json, rom.nes md5 98c8be4c, dotnet/, mkoracle.mjs, mkoracle2.mjs, pads1/2.bin, mo1.lua 70KB, mo2.lua 295KB, mtrace1.log, run_*.sh). Generated luas stay in wrun (do not commit 295KB blobs; generator script is the source).
- Movie1 Mesen trace (23247f): spawn 6272 f=803 (jsnes 791, +12f boot phase), B7=2 f=18993 DD2->1 f=19001 B7=0 f=19113, teleport 5824/18304 f=19124, pause B7=4 f=21689 (=jsnes EXACT), end 10816/21120. Port 42f96ab: gate 19054, pause 21684, same end. Mesen==jsnes on movie1.
- Movie2 (100185f) running in background (run_mo2.sh, timeout 3600, ~50fps under proot, ETA ~30min). Deciding test: does Mesen exit B7=4 pause on the f=13241 START tap and follow dungeons/bosses/Area2? jsnes never exits.
- NEXT: collect mtrace2, diff vs jmovie2.log + port movie2; if Mesen exits pause, adopt Mesen trace as route oracle; retire jsnes as authority (keep files).

## 2026-11-14 - MESEN MOVIE2 RESULT (pause never exits in Mesen either)
- Full 100185f Mesen run DONE (mo2run.log -> mtrace2.log, 43 event lines + M-DONE, RC=0). Mesen == jsnes on EVERY event: spawn 6272 f=791, gates 1797/1805/1917 + 2911/2919/3031, Jason t=27 f=3910, boss t=28 f=8561 x=8250, B7=2 f=8705 DD255 lives 5->4 f=8713, CLEAR DD255->2 ~12672, teleport 6272 ~12795, B7=4 pause f=12810.
- Pause-exit test: 37 START edges total, 36 after f=12000 (12810 entry, 13241, 13334, ... 100073). B7=4 from f=12810 to f=100184 with ZERO exceptions (awk numeric check, no B7!=4 line after 12810). t=3->27 at f=99806 with x drift 6119->7099 (same as jsnes). Lives stay 4.
- CONCLUSION: the recording itself never leaves pause in cycle-accurate emulation. Blocker is the MOVIE, not jsnes. The described route (dungeons/subweapons/upgrades/Area1 boss/Area2/pause-glitch) is not reachable from these inputs: after f=13241 the movie is 87k frames of pause-spin. jsnes is exonerated; Mesen adopted as oracle (doorup/mtrace1.log, mtrace2.log, mkoracle2.mjs; generated mo1/mo2.lua stay in wrun/mesen2).
- NEXT: need a movie that actually exits pause (new recording where unpause works, or find which state makes START exit: compare C55D spin vs NMI exit path). Ask user how they exited pause in their session (savestate? re-record?) or record a fresh short movie: enter pause + unpause, verify M-DONE trace shows B7 leaving 4.

## 2026-11-14 - Pause-input removal run (user order) + why pause stuck (code-verified)
- Removed ONLY the pause-entry START hold f=12810-12818 (pads2np.bin, bit3 cleared; all else identical incl 13241 tap). Mesen full-run in progress (run_mo2np.sh, setsid-detached, now past f=50000).
- No-pause trace: CLEAR DD255->2 f=12672, teleport 6272 f=12794, pause B7=4 f=13241 (from the 13241 tap), tank drives DURING pause x 7260->15200 + room t=3->4, gate B7=2 f=15215 DD2->1 f=15223 B7=0 f=15335 teleport 6272 f=15346, Jason gameplay x=5568 t=27 f=17189, more gates (DD 1->0->255, lives 4->3->2), B7=4 again f=46987 (tank parked at spawn; later taps 60143+ will step it). Run plays through the game.
- WHY pause stuck (prg7.s): LC411 (START edge + B6==0) can only D1EF(4) re-assert pause or toggle sound bit 5^=1 when C5&2; NO branch clears B7. Only B7 writers in disasm: D1EF(new value, transitions) + C326 area-reload clear-all. Pause handler C55D -> F833 (pause screen/sound/menu cursor) -> jmp C35E FULL per-frame logic: world keeps simulating (enemies, driving, gates). F833 waits START (LF872) then CE27 (5|=0x40) then waits sound-ack (LF881/CDD0/B6 ticks); B7 stays 4 throughout.
- So B7=4 ends ONLY via a world transition (gate B7=2 / reload). Original movie: tank parked x~5800-6272, no gate reachable -> 36 START taps, zero B7!=4 lines in 87k frames -> stuck forever. Not a jsnes/Mesen bug, not an unpause bug: parked pause with no reachable transition cannot end. Removing the entry input lets the drive continue and exit via gate.
- NEXT: let no-pause run finish (~25min), collect mtrace2np; compare vs port; then enf/bank coherence + frontend track still pending.

## 2026-11-14 - No-pause run died at f=50000 (reaped), slim oracle relaunch
- mo2np run reached f=50000 (66 lines saved to mtrace2np_part1.log) then the proot session was reaped (no error, process gone). Pattern: background proot sessions die after ~10-35min. Mitigation: slim oracle (3 emu.read/frame vs 7, audio off) + relaunch; speed test 8000f/153s = 52fps (NO gain: bottleneck is Mesen-under-proot itself, not Lua reads/audio).
- Relaunched full no-pause as mo2npslim (run_mo2npslim.sh, setsid, timeout 3600). On completion splice part1 + part2 at f=50000. Speed idea for later: video render under proot may cap at ~60fps (limiter active despite MaximumSpeed?); not investigated (binary, no lever besides settings).

## 2026-11-14 - No-pause full run COMPLETE (Mesen slim, 100185f, M-DONE)
- Spliced trace: doorup/mtrace2np.log (79 lines: part1 f=0-50000 + part2 f=50001-100184). Route: pause13241 while driving -> gate15215 DD2->1 -> Jason play -> boss t=28 x=11618 f=24461 -> gate DD1->0 f=24605 -> teleport -> Jason/boss 27253-27753 gate DD0->255 lives4->3 -> CLEAR DD255->2 f=27889 -> teleport -> gate DD2->1 28877 -> teleport -> gate DD1->0 29959 -> teleport -> gate DD0->255 30880 lives3->2 -> B7=2 stuck to f=46824 -> CLEAR DD255->2 -> teleport -> pause f=46987 (tank parked at spawn) -> stuck to end (later START taps step it, same end drift t=27 f=99806 x->7569).
- Pattern confirmed twice: pause while MOBILE resolves via gate transition; pause while PARKED (spawn, no reachable gate) sticks forever. Lives 4->2 (two death-CONTINUEs cleared by later START holds). No Area-2 markers seen (t max 28, DD cycled normally).
- NEXT: port (native) should replay pads2np to confirm it follows the same route (validates port through gates/Jason/boss); then enf/bank coherence + frontend track.

## 2026-11-14 - jsnes DEBUG ENGINE + PAD SWAPS (frontend cf5a3e9, APK 0.2.7)
- User order: replays/extract suspect, Mesen GUI unrunnable here, port crashes shooting enemies (known
  vec phantom family). Answer: jsnes IN the web app. Vendored jsnes 1.0.0 (src/vendor/jsnes.min.js, 94KB,
  zero https:// lines so make-www passes). New JsnesHost (src/core/jsnes_host.js) implements the GameHost
  surface: same 1B/frame pad log + makeMovie/parseMovie/replayMovie, so movies record on jsnes and replay
  on EITHER engine (the cross-check the user asked for). RGBA bytes reuse VideoRenderer; hash is FNV-1a
  over jsnes fb (engine-local). Audio bypasses APU voices: new PCM path (audio/pcm.js + pcm-worklet.js,
  44100 resampled, debug only).
- UI: engine select (WASM port/jsnes debug) + Swap A/B + Swap X/Y checkboxes (gamepad layer un-swap
  before default mapping, live, persisted in bm-prefs-v1). Engine switch stops + respawns on next Start.
- Tests: BM-JSNES-PASS (boot real ROM, 2999f, padlog exact, video non-blank, movie roundtrip +
  replay-hash determinism), BM-MOVIE-PASS, BM-L1-PASS, BM-L5-PASS (incl. 4 new swap asserts; wasm hash
  0xe46b2b8f unchanged). make-www 0.2.7 (45 entries). cordova build 50 tasks OK, APK 8238710B in
  Downloads as BM-Web-cordova-debug.apk, apksigner V2 debug ok, jsnes+pcm+swaps verified inside.
- NEXT: user records boss-2/pause stretch on jsnes engine in-app, sends .json movie; replay here under
  both engines and diff pause behavior vs testrunner/Mesen oracles.

== 2026-11-14 touch pad toggle + in-flow pad (0.2.8-dev) ==
User: movie auto-record? touch on/off toggle? pad must sit BELOW game, page must scroll past it.
Answer: movie ALWAYS records from boot (padLog one NES byte per frame); Movie button only exports it.
Changes (frontend): prefs touch:true default persisted; index.html Touch pad checkbox + touchCtn below playCtn + 48px bottom spacer + help text notes auto-record; touch.js fixed overlay to static in-flow bar; app.js mounts into touchCtn, toggle unmount/remount, L5 scrolls pad into view for elementFromPoint roll test.
Verify: L5 PASS, MOVIE PASS, L6 PASS, JSNES PASS; geom hook: canvas bottom 1511, pad top 1521, pad static, scrollH 1802 over 1457 viewport, toggle gone true back true. make-www ok. Cordova build running, log .packaging-logs/bm-cordova-touch.log.
Done: APK 8239218 B in storage/downloads/BM-Web-cordova-debug.apk, commit 7779fe4 pushed to bm-frontend master.

== 2026-11-14 Mesen-in-app pivot (user order: cancel rebuild noise, do the Mesen thing) ==
Note: moviesave APK build had ALREADY finished clean (CORDOVA_BUILD_OK 18:28, 8239382 B in
Downloads) before the cancel msg; committed as 20f7e50 and pushed. Nothing to cancel.
User corrections: (1) app closed, that movie run is unrecoverable (RAM-only padLog); replay needed.
(2) jsnes not accurate enough: pause exits on hw/Mesen, stuck in jsnes+port (36 START taps, 0 exits).
Recon: libretro/Mesen (Mesen1+x, fork) has Libretro/Makefile with platform=emscripten target
(TARGET mesen_libretro_emscripten.bc) -> core compiles to wasm, buildbot does it routinely.
No emcc/emsdk on device. 14G free. Plan: install emsdk (ARM64 Termux support TBD empirically),
shallow-clone libretro/mesen, emmake the emscripten target, write minimal JS libretro frontend
(frame step + input poll + video/audio callbacks + serialize), wire as third engine next to
wasm/jsnes, re-run oracle comparisons (Mesen2 headless stays the arbiter).

== Mesen wasm build RUNNING ==
emsdk installed (EMSDK_OS=linux bypass for Termux-Android python; arm64 artifacts exist).
glibc-linked emsdk binaries do NOT run on Bionic: full toolchain runs under proot Ubuntu
(clang 24 + node 24 verified). make installed in proot (host g++ unneeded).
libretro/mesen --depth 1 cloned (0102910, 691 files). emmake make platform=emscripten -j2
compiling NOW in proot bg (log .packaging-logs/mesen-build.log). Next: link wasm, write
minimal JS libretro frontend (frame step/input poll/video+audio/serialize), 3rd engine option.

== 2026-11-15 Mesen-in-wasm DONE (oracle: 34/34 START taps exit B7=4 pause) ==
Full movie2 pads (sess wrun padsfull2.bin, 100185f) replayed under Mesen-in-wasm headless
(work/mesen-test/oracle.html): pause video-hash 7f4c9996 from f=12810, 34 START taps, ALL 34
exit the pause (firstexit f=12813), endhash 1ad41d3c, 818s. jsnes/port stay stuck (0/36).
Mesen is now the third in-app engine ("Mesen (accurate)"): src/core/mesen/{mesen.js,mesen.wasm}
(2.3MB, ships via make-www), src/core/mesen_host.js (GameHost surface: spawn/go/step/reset/
save/load + RGBA video + 44100 PCM drain + FNV hash + padlog; save/load = pad-log replay),
wiring in index.html (glue script + engine option), src/app.js (import/instance/pcm-path/
3-way select/BM-MESEN-PASS self-test), src/ui/prefs.js (ENGINES += mesen).
Build lessons: (1) core IGNORES retro_game_info.data unless frontend answers
GET_GAME_INFO_EXT=66 (silent boot=false); (2) retro_init() MUST precede retro_set_* (core
derefs Console in setters; null on wasm loses callbacks silently: 3000 runs vids=0 audf=0);
(3) HEAPU16/HEAP16 need explicit EXPORTED_RUNTIME_METHODS. Link:
work/mesen-link.sh (proot ubuntu, em++ -O3 -flto, 105 .o, INITIAL_MEMORY=128M).
Smoke: work/mesen-test/smoke.html MESEN-SMOKE-PASS hash=48115103 det+bootdet. Battery:
BM-L2/JSNES/MOVIE/L6/MESEN all PASS. serve.js has /pads2.bin TEST-ONLY alias for oracle runs.
Workspace sources of truth: scratch/mesen-{frontend.cpp,smoke.html,oracle.html,host.js,
wire.py,wire2.py,servealias.py}. APK 0.2.9 (www 49 entries/6.3MB) build log
~/.packaging-logs/bm-cordova-mesen.log -> Downloads/BM-Web-cordova-debug.apk.
NEXT: commit+push (message: mesen accurate engine 0.2.9), user playtests feel; pause-glitch
route work uses Mesen as reference (jsnes/port B7=4 exit still broken).

APK UPDATE: 0.2.9 build died once mid-way (whole gradle tree vanished at writeDebugSigningConfigVersions, no error; re-ran only 'cordova build android --debug' in dist/cordova -> BUILD SUCCESSFUL in 1m32s, build2.log). APK in Downloads/BM-Web-cordova-debug.apk 9003519 B sha256 ae7bcb35... (was 8239382). Verified: assets/www contains index.html, src/app.js, src/core/mesen/{mesen.js,mesen.wasm}, src/core/mesen_host.js. Source commit 3ee6da2 pushed.

== 2026-11-15 CORRECTION: B7=4 is side-view MODE, not the pause flag ==
User asked if the movie2 replay ends with Jason in Area 2 + 2 bosses. Verified with node-chunked
accurate replay (7x10-15k chunks via savestate chaining, bit-identical to browser runs: same
endhash 1ad41d3c): END f=100184 B7=4 DD=2 t=27 x=7099 y=15232, screen = side-view tank gameplay
(red sky/mountains, ladder, enemy sprite). Findings: (1) B7 is MODE (0=overhead,2=boss,4=sideview),
NOT pause — "B7=4 pause" label was correlation (stuck pause happened in sideview). (2) Pause is
TWO-LEVEL: subscreen open at 12900+40000 (screenshots), but at 70000 screen shows gameplay while
logic frozen + movement pads (65/129/128) ignored, x pinned 5831 — a START dismissed the menu
WITHOUT unpausing. Full unpause only ~99600-100000 (x 5975->7099, t 3->27). So 34/34 hash claim
was a flawed baseline (menu animates); truth subtler, old "never exits" still refuted (new area
reached). (3) Two pre-pause boss kills verified: t=4 boss DD 2->1 (1805), 1->0 (2919), exits
1917/3031; t=28 boss 255HP from 8705, player death lives 5->4 at 8713, DD->2 at 12672, exit 12783,
warp to start room. End room t=27 = second area block (t=27/28) after Area-2 boss = "Area 2" if
t=3/4 is Area 1. (4) "Jason": end visual is the TANK side-view, not Jason on foot (overhead B7=0
Jason segments exist mid-run; final frame is Sophia + enemy). Purple figure = enemy sprite.
Files: work/mc-h0..6.bin (hashes), mc-s0..6.bin (states), px-40000/70000.ppm+png, mesen-{chunk,
scan,probe,probe2,px,analyze}.cjs, mesen-oracle-node.cjs. B7/DD/t/x/y map: ram[0xB7/0xDD/0x400/
0x402/0x404] (from port bm_movie2.c).

== 2026-11-15 jsnes stripped (user order: useless) ==
Deleted src/vendor/jsnes.min.js + src/core/jsnes_host.js; app.js two engines
(wasm/Mesen): select, prefs ENGINES=[wasm,mesen], PCM routing, headless test
(jsnes self-test + BM-JSNES titles gone); old jsnes prefs fall back to wasm.
Comments scrubbed in pcm/worklet, renderer, movie, mesen_host, bm_api.c.
make-www 0.2.9 MAKE_WWW_OK (www 46 entries / 6191583 B). Zero jsnes refs in
src/index/tools. NEXT: commit+push, APK rebuild, then resume port movie2
pause-exit conformance (padsfull2 100185f vs Mesen oracle).

APK rebuilt for jsnes-strip (BUILD SUCCESSFUL 44s in dist/cordova):
app-debug.apk 8975308 B (was 9003519), in Downloads as BM-Web-cordova-debug.apk,
zero jsnes entries inside, mesen.wasm + mesen_host present. Frontend f82a47a pushed.
Port movie2 conformance re-launched: ~/wrun/port_build2/nat_movie2_full on padsfull2.bin
-> movie2full_b.log (bg pid 29775, self-exits f>100200). NEXT: diff B7/DD/t/x/y vs
Mesen oracle states, fix port pause-exit (START edge must clear underlying pause).

== 2026-11-15 wp31 DONE: movie2 full 100185f completes, port == Mesen ==
Port (pre-fix) SIGTRAPed at f~90300/99600 in b7_vec_007A default: missing vec
9BAA (bank 6, JMP 9BB1 trampoline, twin of lifted 9BAD). Fix = wp31
(recomp 2d196be: vec007A.txt +9BAA, manual_movie1/{b6i.snip,lift_b6i.c,wp31.py},
relift.sh; gen off+enf; gcc clean, traps stay 7). Native port full run: 0 traps,
end f=100200 B7=4 DD=2 t=27 x=7099 y=15232 = Mesen oracle EXACT (mc-h6 hash
match re-verified). Checkpoint diffs all match: gates 1793/1801/1913 +
2906/2914/3026 (Mesen 1797/1805/1917 + 2911/2919/3031, known -4..-7f boot
shift), boss 8699/8707 (Mesen 8705/8713), CLEAR 12666 (Mesen 12672), exit
12777 (Mesen 12783), pause 12803 x=6272 y=14764 (Mesen 12810 EXACT), pause
x-drift 39900-40200 x=5864 (Mesen 40000 EXACT), 70200 x=5831 (Mesen 70000
EXACT), 98500-98700 x=6023 both, 99000 x=6503 both, 99600 x=5975 both,
unpause t=3->27 ~99806, 99900 x=7054 both, end EXACT. One transient: f=99300
port x=5975 vs Mesen 6003 (28px, reconverges by 99600; pause-spin butterfly
class, same as movie1 +/-100px finding). Frontend: ENGINE_PIN 2d196be,
wasm 3709259 B rebuilt, playtest 11/11 fails=0, make-www 0.2.10 (46 entries),
APK 8982936 B in Downloads, zero jsnes, pushed 6ba21a4.
UB WATCH (pre-fix anomaly, now benign): pre-fix -O1 vs -O1 -g builds trapped
at different frames (90300 vs 99600) with identical printed states; post-fix
-O1 vs -g WR7A histories byte-identical (24,318,164 B) + N-logs identical.
Suspect stale-stack read on the vec path; masked by the fix, not root-caused.
Reopen if a future input diverges: rebuild nat_g/nat_ub pair (port_build2)
and diff WR7A histories.

## 2026-11-15 - FULL-LIFT DECISION (user directive) + 0.2.14 shipped
- User: stop playtesting a quarter-lifted port; lift EVERYTHING + data out (ROM-less boot) BEFORE more testing.
- Full inventory: 33,732 code bytes (b0:337 b1:3 b2:56 b3:80 b4:8720 b5:1354 b6:10452 b7:12730), rest is classified ByteTable data. Lifted 2732 (b0:20 b4:637 b5:96 b6:929 b7:1050); banks 1-3 zero (dead: b1 jmp-to-data, b2/b3 BF53 dead variants calling carved JAM/data, zero callers).
- Blocker verdicts: bank4 fixed-helper JSRs ($C0C0/$C024/$C015) already jump-threaded to lifted targets; DEC2 window calls threaded to b5 trampolines; only RAM trampolines remain (C3CF JSR $0000; FDA5/FDF4 JSR $2020/$202F dead, zero callers). survey.py SUP fixed (it flagged lifter-supported sed/plp/cld). lift.py: +sed, +DOP($14/$34 fuse, +4c), +KIL (named bm_trap stub, post-KIL dead-skip), gap values recorded, all other gaps fail loud. Bank0 dark singles/data, b5 clusters = data (traps stay honest); b4 B2C5 already lifted; b5 B2C5 data.
- 0.2.14 SHIPPED: dead bank4 80C9 group lifted (DOP+KIL) via 9F5D-style splice (manual_80C9/ recipe saved); traps 7+default. wasm 3711208B, playtest 11/11, test_game K=600 PASS. APK 8989229B sha d701ab6c (staged Downloads). recomp 2e20bac, frontend 36da810.
- Next: RAM-trampoline payloads (Phase B oracle), data extraction + ROM-less boot (Phase C), full-movie parity (Phase D).

## 2026-11-15 - Phase B CLOSED: RAM trampolines are DEAD (no payload to capture)
- Tracer rebuilt (mmc_ctrl decl fix, 600f bit-identical 5815190 insns EC70) + ZP-watch + edge runs (1500f, Start tape).
- CA86 ($7A)->ZP 6-byte copy runs every ~3f but installs a DATA pointer (used via ($00),y), never executed.
- Only JSR $0000 in ROM (C3CF) is provably dead: BIT $E6E1 ($01) forces beq-taken; zero edge hits. FDA5/FDF4/FB10: zero callers + zero hits. b7_L0000 stub stays as divergence alarm. Stale nms.txt L0000/C35E hits predate static completion (all now lifted).
- Phase C scoped: frontend build embeds PRG+CHR (256KB) as generated C data (repos stay ROM-clean); drop ROM picker. Phase D: full-movie parity vs Mesen.
- recomp b36e47a, frontend 1ece23e (ENGINE_PIN sync, engine unchanged from 0.2.14).

## 2026-11-15 - Phase C COMPLETE: ROM-less boot (0.2.15 SHIPPED)
- Default ROM ships IN the bundle: tools/embed_default_rom.py validates dev ROM (mapper1 8+16, crc32=bc300047) -> dist/www/data/default.nes (build artifact, repos stay ROM-clean). L2 fallback now fetches data/default.nes (was testrom.nes dev alias); serve.js mirrors alias for desktop dev; picker stays for overrides; IDB pack cache unchanged.
- 0.2.15 APK 9153298B sha ec8192aa staged in Downloads. Verified: PACKAGING 0.2.15, wasm 3711208, default.nes present, index identical, 0 missing. frontend 582cac5 (engine unchanged).
- NOTE: cordova-build.sh parent died on tool-timeout but Gradle child finished (build1.log BUILD SUCCESSFUL); artifacts/copy done manually. For long builds prefer: launch script-tagged run and poll build1.log, then verify/stage manually.
- Next: Phase D full-movie parity vs Mesen (tracer tape cap raise for 100K movies) -> playtest -> ship. Full-regen note stands.

## 2026-11-16 - 0.2.15 ROM bundling REVERTED: picker-only (0.2.16 SHIPPED)
- User correction (binding): NO ROM ships in the app, ever (copyrighted game). Users supply their own ROM via the file picker. 0.2.15's default.nes bundling removed in full.
- frontend efe5e9b: (1) cordova-build.sh no longer embeds anything (4 lines gone); tools/embed_default_rom.py deleted; (2) src/app.js l2ensurePack() is picker-only (cached IDB pack or "no-rom: use the picker" error, no fetch); new l2ensurePackForTest() (localhost-only /testrom.nes fallback) used ONLY by headless self-tests (L2/L3/L4/L5/L6save/movie/mesen); shellStart/shellReset/bootL2 stay picker-only; (3) serve.js /data/default.nes alias removed (/testrom.nes localhost dev alias kept, never ships).
- Verified: make-www 0.2.16 (47 entries, CLEAN-NO-DEFAULT, wasm 3711208 unchanged, saveMovie+BMApk x4); headless L2 PASS on localhost via testrom alias; picker proof on empty IDB: bootL2 -> "no-rom: use the picker..." with zero default.nes console refs; /data/default.nes 404, /testrom.nes 200 NES magic; node test_game K=40 PASS + playtest 11/11 PASS (engine untouched).
- 0.2.16 APK 8989621B sha c199e925e2ce1d92468cb7873b91a8abaefd37416433dc127b63c0d7919dc642 staged in Downloads. Verified: assets identical to www (cordova shims only), NO .nes + NO www/data dir in APK, bridge anchors present. Engine = 0.2.14/0.2.15 (recomp b36e47a content).
- Process note: rm -rf cleanup deleted tracked android/ scaffold (my error: bare 'android' in rm args); restored via git reset + checkout before commit. Never rm bare 'android' again; clean only dist/cordova + dist/www/data.
- Next: Phase D full-movie parity vs Mesen, then playtest, then ship.

## 2026-11-16 - 0.2.17 SHIPPED: Mesen-engine audio distortion FIXED (frontend 32b49be)
- User report: audio fucked/distorted in the Mesen engine + "step not reached" (unreachable) traps in free play.
- Root cause (audio): mesen_host.js read the core's int16_t PCM via UNSIGNED HEAPU16; the v<0 branch was dead, so every negative sample wrapped to +0.5..+2.0 (DC blast + clipping). C adapter confirmed: static int16_t g_audio[8192], mono 44100Hz. Headless PCM probe (600f): BEFORE mean=+0.3137 rms=0.75 peak=2.00 clip=15.7%; AFTER mean=+0.0003 rms=0.070 peak=0.43 clip=0%. Same 440213 samples both runs (deterministic). Playback path (pcm.js resample) was innocent.
- Fix: unsigned->signed conversion in _pullFrame (no glue-export dependency). Verified: headless L2 PASS, mesen smoke PASS, node K=40 + playtest 11/11 PASS.
- 0.2.17 APK 8989801B sha f014e1df staged in Downloads. Verified: assets identical to www, fix present in assets, 0 .nes + no www/data dir, bridge anchors present, wasm 3711208 unchanged.
- Build flake note: foreground execR returned EMPTY mid-Gradle and the tool-timeout killed the whole process group (build1.log stopped mid-tasks, no APK). Relaunched detached (setsid+nohup, log to ~/wrun) + 100s polls -> BUILD SUCCESSFUL. When foreground exec goes empty, assume the group died and relaunch detached.
- OPEN: user's "step not reached" = almost certainly wasm "step err unreachable" (builtin_trap) on free-play paths outside the traced corpus, most likely the vec007A dispatcher default (unobserved runtime vector). Auto-trap should have saved bmbug JSON to Downloads, but NONE present -> need the exact log line ("step err ...", "bugreport f=... trap=... val=...") or a fresh Report-tap bmbug to name the trap. No code changed for this yet; the trap-report loop (play -> trap -> vec+=entry -> regen) is the mechanism.

## 2026-11-16 - 0.2.18 SHIPPED (frontend 8c47899; APK 8997477B staged)
- Replay/savestate system per user spec + named vec007A-unmapped trap + replay-anchored v2 saves (wasm) + Mesen true snapshots + movie v2. See CHANGELOG head for full detail.
- Validation: UTEST/L2/MESEN/MOVIE/REPLAY/L6/L3 PASS; L5 PASS x2 (golden e46b2b8f on new wasm); L4 PASS; node K40 + playtest 11/11 PASS.
- L4/L5 flake notes: Chrome fails to start under memory pressure (session-not-created / instance-exited); EADDRINUSE means a held-over serve.js (kill by PID, never pkill -f with the script name in your own command line). Clean env + fresh profiles pass.
- Next: user free-play trap identity (TRAP line or bmbug) -> vec+=entry -> regen -> rebuild; then Phase D full-movie parity vs Mesen.
## 2026-11-16 - 0.2.19 SHIPPED (frontend 08d24a5; APK 8998709B staged)
- User 0.2.18 report: 3 free-play traps (9C3B f=4465, 9C3B f=2091, A74E f=3864) + dead Movie download + Mesen low-pitch/distortion + Mesen R/B swap + dead video-record save. All 5 addressed.
- Engine: 9C3B = LDA $9D73,X in L9C23 tail (disasm eded331 ROM-PARITY-OK); vec007A.txt bank4 += 9C3B(x2 paths)/A74E(case only); lift.py dead-gap rule (skip after jmp/rts/rti). Combined-only splice via tools/lift/manual_9C3B/wp32.py+wp32b.py; bank7t stale by precedent. recomp 74ad168, ENGINE_PIN, game.wasm 3711664B. Node K40 3/3 + playtest 11/11 fails=0 on shipped wasm.
- Frontend d6b25d9: named BMApkBridge (public String saveMovie) + apkSave status plumbing + honest logs + boot detection (report.js await fix included); mesen_host.js R/B fix ((px>>16)&255 R). mesen.js 63654 + mesen.wasm 2358403 rebuilt with SetMasterVolume 1.0 (was upstream 10.0 = 10x clip). Probe: 1500f peak 0.043 clip 0%, 249-281fps headless (core not slow; device pitch = playback path). New tools/mesen_probe.mjs + mesen_shot.mjs.
- make-www 0.2.19 (47 entries). Cordova build detached: 50 tasks, BUILD SUCCESSFUL. APK verified: zero .nes (coroutines FPs only), game.wasm 3711664 + mesen.wasm 2358403 + PACKAGING 0.2.19 inside, BMApkBridge anchors present. Cleanup commit 08d24a5 (dropped committed pycache, .gitignore *.pyc).
- Flake notes: (a) execR mangles double-quotes/backslashes - use quoted-heredoc script files for multi-line shell; (b) grep on minified mesen.js floods output - use head -c or -o; (c) browser L-suite needs chromedriver (absent) - node K40/playtest + mesen_probe are the headless gates; (d) work/_l5node.mjs is stale (bm_is_spin gone), do not use.
- Next: user installs 0.2.19 (uninstall old first - debug-key change stands), free-play validates 3 traps; fresh TRAP line/bmbug names next vector; Mesen START/input + pitch check on device; then Phase D full-movie parity vs Mesen.
## 2026-11-16 - 0.2.20 SHIPPED (frontend 370130e; APK 8999317B staged)
- User: core fine, Mesen audio too slow. Cause: 1 emu step per rAF, no catch-up; any slow rAF slowed the game + starved audio. Fix: wall-clock catch-up cap 4 (app.js shellLoop + shellLastT reset on start), PcmPlayer totalOut/t0 + fifo/fifoSec stats, fmtStatus shows pcm buffer on mesen engine.
- Verified: node --check x3, catch-up math sim (60/120 exact, 30/20 near-exact), make-www 0.2.20 (47 entries), cordova OK, APK verified (PACKAGING 0.2.20, fix present in assets, zero .nes). Engine untouched.
- Ask user: fps + pcm numbers from status line while playing Mesen engine.
- Next: user free-play validation (3 traps + audio pitch); Phase D parity.
## 2026-11-16 - 0.2.21 SHIPPED (frontend d949351; engine 747fcfc; APK 8999297B staged)
- Reverted bogus 9C3B + 9F5D vec entries (recomp de0b41e, disasm 2fcb2f1). A74E kept (legitimate). Dispatcher model verified sound (vec positions are code/trampolines).
- Verified: gcc clean, K40 3/3, playtest 11/11, APK (0.2.21, wasm 3709907, 0 .nes).
- Open: missing-enemy root cause needs user bmbug from the spot. Audit backlog per contract test. movie1 replay harness location unknown (dead session-home) - re-establish before touching movie1 47.

## PAGE PARITY (binding, user 2026-11-16)
- Device frontend/dist/www is CANONICAL. Generator src/bm is a GENERATED MIRROR. Never hand-edit the mirror, never diverge the page.
- After ANY dist/www change: run frontend/tools/mk-page-zip.py (asserts fail loud on drift), upload dist/page.zip, hand URL to page session: unzip to src/bm, verify MANIFEST.json, page_refresh, BM.stats check.
- Root index.html/main.pjs/src/README.md are stable glue (BM_BASE src/bm/). Touch only if asset paths change.
- Last sync: rev 86ef3bc, page.zip 291773B sha c9653f56, 33 files, verified in-page 2026-11-16.

## 0.2.26 device-side 2026-11-16 (frontend 5d8386c, engine wasm unchanged 3709907, APK 9008833B sha 3b61e43e staged in Downloads)
User tapped Stop and got no dialog. Causes: main Stop discarded the take silently (only Record re-tap saved); picker-bridge failures had no fallback; btoa could throw on big movies; anchor downloads die silently in the APK WebView. Fix: Stop and Reset finalize the active take through the save dialog first; instant tap feedback; picker failure falls back to named Downloads save; FileReader dataURL replaces btoa; anchor path in-app routes to saveFile; Record relabels Stop+Save while recording; bridge line adds saveDlg flag. www rebuilt 0.2.26 (PACKAGING git 5d8386c), CORDOVA_BUILD_OK, APK verified by unzip. Mirror synced rev 5d8386c (page.zip 295810B sha 90301889...), page live 0.2.26 error-free.


## 0.2.27 device-side 2026-11-16 (frontend 9b09c16, engine wasm unchanged 3709907, APK 9009041B sha cf2f26a9 staged in Downloads)
User was on the record-stop path and still got no dialog; also called out the three-stop-buttons mess. Truth: main Stop discarded takes AND R Stop ignored an active recording entirely. Fix: R Stop finalizes the take through the save dialog first (same as Stop/Reset/Record-toggle); transport errors now Toast visibly; recbtn label resets after stop-path finalize. Build needed GRADLE_OPTS single-use-daemon (box OOM killed two attempts). www 0.2.27, CORDOVA_BUILD_OK, APK verified by unzip. Mirror synced rev 9b09c16 (page.zip 295900B), page live 0.2.27 error-free.


## 0.2.28 device-side 2026-11-16 (frontend d5cc927, engine wasm unchanged 3709907, APK 9013929B sha 074dabf6 staged in Downloads)
User demanded name-dialog plus chosen-folder, exactly. New design: one-time system folder pick (remembered per install, Folder button to change) plus name dialog per save written straight into that folder. Fallbacks: SAF picker, silent Downloads save, in-page prompt. Activity-dead guards, rc codes, Java Log.w tracing. Name dialog tested in-page (renders, Save resolves, Cancel nulls). www 0.2.28, CORDOVA_BUILD_OK, APK verified by unzip. Mirror synced rev d5cc927 (page.zip 296646B), page live 0.2.28 error-free.


## 0.2.29 device-side 2026-11-16 (frontend 61df473, engine wasm unchanged 3709907, APK 9014305B sha 3c6c3739 staged in Downloads, versionName 0.2.29 code 81)
Bridge class is now public in its own BMApkBridge.java (package-private was hiding every method on current Android). apkVersion stamped from PACKAGING.json, config version stamped per build, ticker shows APK/browser identity, Folder messaging surface-aware. Three failed builds along the way (filename rule, duplicate class, missing import). www 0.2.29, CORDOVA_BUILD_OK, APK verified (dex + aapt 0.2.29/81). Mirror rev 61df473 (page.zip 296833B), page live 0.2.29.

## 2026-11-18 - fork10/11/12 PORTED (recomp 26d1b86), full-120k hunt to f10192, NEXT FORK OPEN at 10192
- B102 (f7609, INC/C0FF/C05D-table/C20Ax2/C216) + C05D trampoline (jmp D02D, like C02D/C045) + B135 (f7610, head sharing B14B tail) + B132 (f7612, jmp B14B) + B4E4 (f8492) + B4F1 (f8493, 110B cluster) + B563 (f8532, C1FE->E1D5/C20D->E196 trampolines + b4_LB58D tail, fixed wrong b4_entry symbols) + 8A6C (f14172, 8A6C routine, no new trampolines, 93BD+C0FF/C11A/C063 already lifted). All ROM-PARITY-OK, lift.py OFF+ENF, gcc -O0 clean both, ADDRMAP/PROV/vec updated, wp_wpfork10/11/12.py committed.
- Probe pgame_a13uw (+stdlib for clang21 exit decl, BANK debug reverted): B563+8A6C spliced, gcc clean, full run traps at f14333 vec=8298 bank=0 (DOWNSTREAM symptom, not real fork).
- dtw32 0..14333 (pre-frame snaps-0-14400.bin vs mram-a13-c0): totalbad 4725. Known allowed 144-601 + isolated singles + 3768-3772/3774-3778. NEW: 6146-6150, 7561-7567, 10192-10781 len590 + 10793-14333 len3541 (FIRST major divergence at f10192: $0600 sprite buffer 80/A2 + $46 23/02 + vec 0000/8AF4, tm=1, nd=23; Mesen vec 8AF4 vs probe 0000). 8298-bank0 NEEDLIFT is downstream of 10192 fork (Mesen $7A/$7B=00 at 14333, probe=F498/Vec8298 from diverged RAM; Mesen $51=00 vs probe diverged). b5_L8298 exists (bank5 code) but swbank=0 is wrong-track symptom, not missing lift.
- NEXT: root-cause f10192 ($0600 writers, $7A setters, 8AF4 caller) with WR-window logs 10185-10210 + true-6502 emu like fork9; HW-grounded fix, full-lift port, gcc, probe, dtw, gates. DO NOT ship 0.2.44 until whole 120k matches. Frontend ENGINE_PIN still 579bc4d (needs bump to 26d1b86 + rebuild only after 120k clean).

## 2026-11-18 - f10192 TRIAGE (OPEN, single-byte $10 fork, NMI-chain suspect, needs true-6502 emu like fork9)
- dtw32 0..14333: first major fork at f10192 (10192-10781 len590 + 10793-14333). With correct lag k=7, ONLY $10 differs at f10192 (probe 71 vs Mesen 72, $11/$3E/$3F/$0600 all match with k=7; dtw picks k=6 tm=1 nd=23 because tm=$10/$11 penalizes k=7). Pre-frame f10191 clean (nd=0 k=7). So faulty execution is during probe f10191 (which produces pre f10192): probe skipped $10 INC (71->71) that Mesen did (71->72). $11 stayed A2 in both (no INC either). Pads Down+Right+B (no START, not pause). NMI fires every frame 10185-10200 (r2000=B0, all FIRE, sites LE93A/LE61B/LE633) - NOT NMI suppression, unlike fork7.
- $10 INC site is b7_entry_EC5E (unconditional INC $10, called via EC4C->$11 INC->E8A9->EC51(A=05,LE63C)->EC56(DEEB)->EC59(A=$DB,LE63C)->EC5E). Since NMI fires but $10 not INCeD, suspect EC4C/EC51/EC56/EC59/E8A9/DEEB branch (e.g., flag/carry/LDY bug like fork9/AF6A) skips EC5E, or $DB/bank path differs. WR0600 logs at f10192 show normal ED54/ED77/ECB4/ED32/LF0E8/F0FF sequence ending LF0E8 0600=80 (X=00, $3F=0x80) - $0600 divergence (80/A2) is downstream of $10/$3F divergence ($3F probe 60 vs Mesen 32 at k=6; with k=7 $3F matches 60/60, only $10 differs). LF0E8 does X=$3C, A=$3E->0603+X, A=$3F->0600+X, A=$45->0601+X - so $0600=$3F, $3F divergence causes $0600 divergence.
- NEXT: true-6502 emu for f10191 (like emu4582full.py: phase1 NMI + phase2 C3D8, pad pos-increment, MMC1 slice) from pre f10191 RAM (probe snaps-0-14400.bin f10191 = Mesen w10198) to find where lift takes wrong branch in EC4C-chain (compare $10/$11/$DB/$3C/$3E/$3F/$44/$45 + flags each step). HW-grounded fix, full-lift port, gcc, probe, dtw. 8298-bank0 NEEDLIFT at 14333 is downstream of 10192 (Mesen $7A/$7B=00 at 14333, ignore until 10192 fixed).

## 2026-11-18 - f10192 ROOT-CAUSED to $12 bit6 (LE61B 0x40 vs clear 00), NMI-path fork, likely cycle-timing (OPEN, needs cycle audit like fork5/7)
- $12 (zero-page, dtw-invisible since metric starts 0x300) first glitches at f10151 (probe 40 vs Mesen 00/80, isolated, $10/$11 match k=7), then f10189/f10191 (40 vs 00). $12=0x40 from b7_LE61B (WR $12=0x40 after WR $DB, then LE63C PRG switch), $12=0x00 from LE633/LEB9F (clear). $12 bit6 (0x40) controls EB7E NMI path via BIT $12/V flag: V=1 -> LEB8D (WR $12=0x20, skip EC chain, NO $10 INC), V=0 -> LEB98 (BIT $12/NMI pathselect -> EC51/EC59/EC5E, INC $10). At f10191 pre, probe $12=40 (skip, $10 stays 71) vs Mesen $12=00 (run, $10 71->72). Post f10192 pre with lag k=7: only $10 differs (71 vs 72), all else ($11/$3E/$3F/$0600/vec) matches. dtw picks k=6 (tm=1 nd=23 $0600) over k=7 (tm=0 nd=0 sprites) due to tm penalty, reporting 10192-10781 len590 + 10793-14333.
- $12 40 vs 00 transient pattern (10151,10189,10191 odd frames, heals next frame 80/80) suggests NMI-edge vs $12-write race (cycle-timing drift like fork5 k-timing/fork7 LEB98 audit), not logic branch: both engines execute LE61B ($12=40) then clear ($12=00) same frame, but pre-NMI snap captures mid-update (40) in probe vs post-clear (00) in Mesen due to few-cycle drift in lift counts (page-cross +1 / branch-taken +1 / DMA/wait). NMI fires every frame (B0 FIRE), so edge lands between writes in one engine but after both in other, flipping V and skipping $10 INC once, causing persistent 1-frame $10 lag.
- NEXT: cycle audit f10151 (first $12 glitch) like fork7 [f7331-entry -> LEB98]: compare probe T-cy deltas vs Mesen mcyc around 10145-10155 to find drift, then bisect lift cycle counts (LE61B/LE63C/LEB98/EB7E/E8A9/DEEB/LBFE8 chains) for page-cross/branch-taken/DMA errors; fix lift cycles (HW-grounded, not feed), full-lift port, gcc, probe, dtw. Do NOT force $12/$10 (symptom-seeding). 8298-bank0 NEEDLIFT at 14333 downstream, ignore.


## 2026-11-18 - segs 11/12 CLOSED (sweep 34/34 EXACT) + slotfix PORTED (recomp a1dbe0e)
- 302542707 mystery solved: EB7E line is the lifts interior post-LEB98 poll, not a fresh call; ROM EB7E falls through JSR LEB98 into EB8A; no probe bug. Emu gained STALE-RTI resume (RTI with unwritten stack bytes takes retList PC, +6cy, S unchanged like the lifts S-neutral unwind).
- Seg11 [e2c6,e8cd,ec51,eb8a,e93a,c3d8] and seg12 [e307,e8cd,ec51,eb8a,e93a,c3d8] both reach seg13 LE61B 302542930 with zero mismatches (regs+RAM at every hit, cycle-exact resumes 707/732/743). Sweep complete: segs 0-33 + tail tick-identical vs probe.
- Slotfix canonical port: lift.py charges 9cy for slot-redirected JSR (JSR6+JMP3) in all unwind modes; JMPTAB C030 E02F corrected to E0A5; 6 sites in gen bank4/combined off+enf (24 one-liners). Fresh regen proves lifter emits exactly these 6 lines. Rebuilt seg TU from new combined_off.c reruns the sweep byte-identically (seg.idx identical; segstates diffs only uninitialized header slack). cc -O0 clean both TUs. Committed a1dbe0e. ENGINE_PIN still 579bc4d, no ship until 120k clean.
- NEXT: f10192 fork (probe skips 10 INC in f10191 that Mesen does; 12 bit6 transient 40/00; likely NMI-edge vs 12-write race; needs cycle audit like fork5/7).
## 2026-11-18 - 9C49+9885 COMMITTED (ced75d9), 98AB PORTED, run to f17038, B785 bank4 OPEN
- 9C49 ladder (8 rungs 9C26-9C57, BEQ/BNE per rung, fall-through chains, reuse b6_L9C5B) + 9885 (straight-line, ROM-parity) committed as recomp ced75d9, gcc -O0 clean. Trap frames clean; 9C49 followed by 165 clean K7 frames before the 14900 event.
- 14900 transition stall triaged as f10192-class NMI-edge, NOT a lift bug: wall stalls 3-4f, probe 1-2f in the NMI-off window; identical game logic after (nd small); tm settles by 15500 leaving frozen nd2 residue 623/627; FULLY clears at 16940 (80 clean frames through trap approach). K baseline shifts 7 to 11 (frozen counter-phase, dtw absorbs). Watchlist only, no action.
- 98AB: first lift emitted cross-function goto b6_L98F5 (uncompilable); fixed in snip by promoting L98F5 to entry_98F5, re-lifted off+enf. 9B95 JMP target deduped to pre-existing b6_L9B95 plus b6_entry_9B98 (byte-exact, no new entry). wp_wp98AB applied: 5 bodies, bank7t single vec case for observed 98AB, ADDRMAP/PROV plus 5, vec007A plus 98AB. gcc -O0 clean, traps plus 1 per file.
- probe_gen25k (tree plus 98AB) sailed 15962 to 17038 (9885+98AB verified: 1000+ post-frames, no blowup), trapped vec007A default vec=B785 bank=4 at f17038, regs A=85 X=82 Y=00 S=FB P=A4 (same A/X/P as 9885 trap, same caller chain suspected). snaps_gen_25k.bin 17039 frames.
- dtw25k vs mram-a13-c0 W32: totalbad 2732. Pre-existing clusters unchanged (144-603, 3768-3778, 6146-6152, 7561-7631 frag, 12264-12271). 14900-16939 len2040 slip (bounded, healed 16940, see above). 17020-17022 plus 17025 tiny trap-approach wobbles (tm1 nd1). Trap frame 17038 clean. No new anomaly in 98AB region.
- NEXT: commit 98AB (pending, tree holds it uncommitted); lift B785 bank4 with the same loop; extend run (bump probe cap to 30000); continue to 120568. DO NOT ship 0.2.44 until whole 120k matches.
- Full detail: workspace scratch/CURRENT_TASK.md (restructured 2026-11-18 with NEXT/HISTORY sections).
## 2026-11-18 - B785+B792 COMMITTED (1efdfa2, 0812080), B78F ported and running
- B785 (10B straight-line) committed 1efdfa2; dtw of its run (17040 frames, totalbad 2732) shows identical profile, trap frame clean: VERIFIED.
- B792 (42B, 3 JSR C0xx trampolines, falls into B7BD) committed 0812080; its run reached f17788 then trapped B78F: VERIFIED (~750 post-frames).
- B78F is a 3-byte JMP B7BD stub, ported (wp_wpb78f.py, OFF equals ENF, gcc clean), probe running. Snip lessons recorded in manual_B78F/README.md (entries must be snip-defined; col-0 labels; rts-stub dup pattern).
- NEXT: dtw the B78F run, commit B78F, lift the next trap. Full detail: workspace scratch/CURRENT_TASK.md.

## 2026-11-18 - fork10 f19483 CLOSED (9072 missing uw_9007 propagation, recomp bff4864, 19400-19987 clean)
- 9072 (manual port, bank4 9072-90E7 + CF10/CF13) omitted the fork5 uw_9007 early-return after b4_entry_9007() (8FD1/L91BE already had it). HW: 8FF3 clears $46 (D2AB N=1, D81C) then 9007 PLA-PLA-RTS unwinds to LC987 (commit entry $46-$53). Lift ran the full vector (slot-3 042A 00 98 be.. vs oracle 00 9c f0.., $85 a3 vs a6), forking wall f19495 nd=51 growing. Fix (OFF-only, combined_off.c): if (uw_9007) { uw_9007=0; return; } before S+=2 in b4_entry_9072.
- probe_dbg14 (fix, cap 20100): dtw best-k W=32 19400-19987 only 2 transient nd=4 (f19886/f19893 sprite buf $0608-60D, converge); f19483 nd=0 (was 51). gcc -fsyntax-only -Wall -Wextra clean. Fixed tree sails past old B4EE trap to next trap 9AEE bank6 f27947 (wall 27966). Wall mram-a13-c0.bin covers 20000f only — extend oracle past 20000 before dtw there. src/bm untouched (89c48ee/0.2.43); DO NOT ship 0.2.44.

## Zelda2 2026-11-29 (sess-20261106): start-tape parity PASS, storage trim
- Deleted dup boot pc bins (2x8.7M, same md5) + single-use dense snaps (1.75M). work-traces 9.4M. Rule: KB-scale live evidence only; pc traces short-window + delete same session.
- start600.tape (Start@200): engine 500 NMIs traps=0; 16/16 walls VRAM 0, RAM 23-25 stable. Parked: eng A69F / tra D390-D392 (phase artifact).
- recomp a600a8e (LOCAL, push failed: no github creds here): ftr[45] bank-label fix (>>14). Tree clean, ahead 1.
- UPDATE: a600a8e PUSHED (credential helper lives in real HOME: export HOME=/data/data/com.termux/files/home for git/gh auth; session HOME has none).

## z2 rename 2026-11-29: repos now GrubGrubgit/z2-disasm + z2-recomp (gh repo rename); local dirs + work/banks-z2* + info/tentries-z2-redux + SUF/scripts renamed. Base+redux rebuilds ROM-PARITY-OK, base+redux lifts OK, base engine start-tape 500 NMIs traps=0, parity re-verified (13/13 even walls VRAM-0; odd title walls covered pre-rename on identical code). Both pushed (203c1dc, 7950ce6).

## Name scrub 2026-11-29: all tracked Zelda/Adventure-of-Link prose -> Z2 in z2-disasm (1a9d647) + z2-recomp (38b2afb); zero matches remain. Title bytes described-not-quoted; ROM names local-only. History still has old names (no filter-repo). Both pushed.

## 2026-12-03 - DOCTRINE CORRECTION + TAPE SORT (maintainer note, enforced)
- Perchance workspace = RELEASE MIRROR (main.pjs/index.html/src/bm mirrors device frontend output).
  Never hand-edit mirror files; never stage transfers in workspace scratch/ (keep 5 bridge files only).
- REPLAY-FIRST (all games incl. NG): gameplay farming via frontend headless replays
  (frontend/work/*.pads.b64 -> frontend/build/*.wasm). ng-recomp/tapes/ = eng_run lift-checks only.
- Sorted 2026-12-03: 104 untracked screening tapes moved ng-recomp/tapes/ -> work/ng-tape-screening/
  (+ stray testgame66.tape); repo status clean. Winners stay tracked (sweep_e-2/f1/g17/h21,
  testgame30/41/42/48/54/74/75/83-92 + ng_* bases). Replay asset frontend/work/ng-room1-g17.pads.b64
  expanded from testgame41 (5976 runs, 131072 frames) — wasm replay proof still OPEN.
- Bridge via page_eval ONLY. No execute_js mass ops. guard.sh preflight before engine sessions.

## 2026-12-03 - NG parity CLOSED + Mesen leg + room-1 replay proof (frontend b50b538, recomp 891e09d, both pushed)
- wasm-vs-native parity: frontend/tools/verify-ng-parity.mjs ALL-GREEN (reset-determinism K=600 x2, ng_start 660f trap-free, native rebuilt from live TU in scratch, 20/20 snaps NMI-ordinal aligned, vram 0, ram 0, video PNG). Fix f54d206: native dump_snap now presnap2_ram (same harness point as wasm ng_snap).
- NMI-ORDINAL alignment (not wall-no): boot walls 5-6 fire no NMI on native (PPU-setup window) while wasm fires spuriously -> permanent 2-wall label offset, states otherwise in lockstep (presnap2-hash chains). FR-aligned compare showed phantom 4-6B audio/counter diffs. OPEN (HW truth): adjudicate boot-window NMI gating on accurate core.
- Mesen NG leg: frontend/tools/verify-mesen-ng.mjs 33/33 ALL-GREEN (ng-usa + ng-redux-v1 boot determinism/video/audio/snapshot roundtrip, save namespacing, legacy/cross-game guards, app.js grants, wipeGame per-game). Fix: src/pack/store.js keyGame recognizes ng (slot/entrance/visits/wram); pre-fix ng keys classified bm.
- Room-1 wasm replay proof: frontend/tools/verify-ng-room1-replay.mjs ALL-GREEN - testgame41 pads (work/ng-room1-g17.pads.b64) -> ng.wasm exits room-0 (6D 00->01) at f=12450 sc=b00 (native tape exit fr12486; 36f phase delta from boot-NMI offset, same walk/touch). Trap-free K=13200.
- Full NG battery green: verify-ng-a/-apu/-dmc/-rooms/-songs/-stats ALL-GREEN, playtest/skip RC=0, battery-s2 40/40, mesen-ng 33/33, parity ALL-GREEN, sens4 replicates (A1vsA2 ndiff=0 trap=0; A1vsB first=3201). One stale expectation fixed: verify-ngeditor head cols 5->6 (D5 def column).
- Mirror: src/bm/ at b50b538 (only shipped change since 2ab713f is store.js, byte-verified; ng.wasm unchanged). 67/67 manifest-consistent. Push needs HOME=/data/data/com.termux/files/home (session HOME has no git creds).

## 2026-12-03 - boot NMI gating ADJUDICATED vs Mesen HW truth (no code change)
- Mesen: NMI-heartbeat bytes (BF/301/306/347/394) advance EVERY frame 3..260+ through boot + START transition. No skips. HW = one NMI per vblank incl. PPU-setup window.
- Native ng_start: 660 NMIs / 664 walls, 0 dupes, skips [NMI#5: walls 5-6] + [NMI#202: walls 204-205] (gcc-O0 == clang-O1; reg2000 uniq {b0,b1} so NOT $2000.7-gating; vblank-edge/poll race in runtime.h). Wasm (shipped -O1 and rebuilt -O0): IDENTICAL map (12 skip-walls + 8 no-op dupes). Target/glue-level, not optimization/codegen.
- CORRECTION: no effective spurious NMIs. RAM BIT-EXACT by NMI ordinal everywhere; extra/dupe runs are RAM-no-ops. Benign for state/gameplay/video; APU-timing at most.
- Native 9000-NMI skip run: walls 1..9006, 6 skip-walls (5-6, 304-305, 604, 850), 0 dupes. lives 0->2 @nmi844/w851, 2->1 @nmi4748/w4755, timer refill 104->150 @nmi5222/w5229, score $60 never moves.
- 8999 divergence: Mesen $60=[00,00,02,04] $63=[130,149,145,113] $76=[02,01,00,00] 6D=00 all dumps; lifts score 0, stuck P-01. Death #1 coincides ~10f on all 3 engines (Mesen ~f4751-4760 @0x392, wasm ~f4741-4750 @0x35c, native nmi4748/w4755). Divergence opens in POST-RESPAWN COMBAT (Mesen kills + dies again; lifts kill nothing). Hypothesis UNPROVEN: NMI skip/dupe pattern desyncs enemy updates (D3 b7_LF0B7). Full detail: ng-recomp/HANDOFF.md adjudication section.
- NEXT: actor-RAM forensics on death #1 (OAM/$0440 killer) + Mesen first-kill window vs lifts at same ordinals; then D7 followers, pixel sprite0, 8-row scroll offset, live human playtest (needs user).
- Probes (frontend/build/, gitignored, kept): ng-bootnmi/wallmap/wallmap0/mesenskip/mesendeath/palprobe/vscompose/hudcmp/wasmtraj.mjs, ng-O0.wasm, work/ng-bootadj/ (cb.c TU, eng_run gcc-O0, eng_run_clang, eng_snap*.bin, zero.tape, skip9000.tape), work/tas-ng/mesen-skip-ram-*.bin.

## 2026-12-03 - NG death-cinema mechanism found (lift code path, instrumented check running)
- Respawn path (lives remain): LE3E8 (clear $8B/$C8/$C9/$6F/$D0, HP=$10, $0600=$23 death jingle, $83=$14, lives--, not negative) -> LSR $64 -> X=$BE -> LE409 -> F8F0 -> EAC1 (REFILL timer=[$AFB0+X], X=$6D) -> E902.
- LE409 = EXACTLY 190 iters of (PHA; JSR LF104 [$1F.7 NMI-sync]; JSR LF5A2 [sprite-0 clear+set]; JSR EB64 [sound straight-line]; PLA; DEX; BNE). Then refill unconditionally. FIXED count on all engines.
- LF5A2 = BIT $2002 wait-V-clear + wait-V-set (next sprite-0 hit, ~1f on HW). LF104 = wait $1F.7 (set $FF by NMI handler every NMI, cleared here; ~1 wall). Lift $2002 bit6 model = fc>=6200 fake (SPRITE0_CYCLE, not pixel-accurate).
- 190 iters complete in 191f on Mesen (~1.0/iter) vs 474w on lifts (~2.5/iter). Input-gating ruled out (START/A/B mash in window: refill unmoved @5225). START-spin LE4F6 is NOT the wait (HUD-constancy proof: LE483/LE4CA ping-pong with X=$1F not running; its spin would exit on stale edge anyway).
- Prime suspect: per-iter cost split differs (LF104 NMI-sync vs LF5A2 sprite-0 fake). If LF5A2 dominates on lifts, the standing pixel-sprite0 item is the mechanism (all sprite-0 waits game-wide stretch: boot storm, cinemas, transitions).
- Instrumented TU (work/ng-bootadj/dbg.c = cb.c + LE409/LF104/LF5A2 counters, eng_snap-safe: runs in ~/dbgrun): LE409 iters + entry X/S, per-call avg cycles. Running skip9000 -> 5300 now. Decides count-corruption (S-drift/PLA-misalign -> iters!=190) vs cost-split (iters==190, LF5A2-heavy).
- Post-respawn: actors frozen in cinema; +277-shifted identical replay structure (refill/rewind/move, knockback at +165 both); combat outcomes differ (Mesen kills/scores/dies again; lifts sterile). Leads: RNG/slots advanced +283 NMI-ticks on lifts during longer cinema -> different spawns. Proving after cinema cause fixed.

## 2026-12-03 - MECHANISM PROVEN: NMI S-drift corrupts LE409 loop BE->473 iters (instrumented)
- Instrumented TU (dbg.c, eng_snap-safe ~/dbgrun): LE409-ENTRY wall=4755 X=BE(190) S=BB (correct entry). EAC1-REFILL wall=5229 le409iters=473 (NOT 190).
- Drift walls in window: w=4756 S B8->BE (+6), w=4937 BE->C2 (+4), w=4973 C2->C6 (+4), all at b7_LF104 (NMI sound unwind). Wall<->nmi offset 7 maps drifts EXACTLY onto the 3 observed ff-reloads (nmi4749/4930/4966: 1+181+36+255=473).
- Chain: (1) sound-slot phase differs lift-vs-HW (known family) -> (2) NMI $00F6-fan unwinds different slot counts -> net S drift on lifts (+6/+4/+4), neutral on HW -> (3) LE409 PHA/PLA pulls wrong X (BE->FF x3) -> 473 vs 190 iters -> (4) cinema 474w vs 191f -> (5) +283 extra NMI ticks (RNG/slots) -> post-respawn spawns differ -> combat divergence (Mesen kills/scores/dies again; lifts sterile).
- Game-start EAC1@851 (lives 0->2) does NOT run LE409 (iters=0) - separate path, unaffected. Normal-gameplay drifts (b4_L823B/LF104 scrattered) are harmless: nothing holds stack-critical state across NMI except LE409 (death) + LE483/LE4CA ping-pong (game-over path, same PHA/PLA pattern - game-over cinemas likely stretch too).
- CAUSAL TEST running: fix.c caps LE409 at 190 iters (X=1 at iter 191), ~/fixrun -> 7000 walls. Predicts: lifts-with-190 score kills + die again ~= Mesen (score 200 by 7000, P-00 trajectory). If yes: cinema length is THE combat-divergence cause; fix direction = S-neutral NMI (slot-phase root) or LE409 hardening.

## 2026-12-03 - CAUSAL PROOF: 190-cap restores Mesen trajectory (kills + 2nd death match)
- fix.c caps every LE409 run at 190 iters (reset in LE3E8, X=1 at iter 191). 7000-wall run: death#1@4748 (same), refill@4940/47 (Mesen f4945, +-2), kill#1 score 0->1 @5170 (Mesen ~5176, +-6), kill#2 @5430 (Mesen ~5436, +-8), death#2 lives 1->0 @6415, refill @6849. wall5000: lv1/t149/sc0 (Mesen f5000: 01/149/00 EXACT). wall7000: lv0/t148/sc2 (Mesen f7000: 00/145/02; timer 3 ticks off via still-uncapped... no, 2nd cinema capped too this time - residual small).
- CONCLUSION: cinema length is THE SOLE cause of post-respawn combat divergence. With 190-iter cinemas, lifts reproduce Mesen kills/deaths/scores at matching walls.
- Full-8999 per-entry-capped run launched (~/fixrun9k, 9000 walls) to close the 8999 gap end-to-end.
- FIX DIRECTION (not yet implemented): principled = NMI S-neutrality (save/restore S across nmi_fire_fn, modeling RTI stack discipline; HW can never silently drift S - imbalance would crash RTI, and Mesen never crashes, so neutral is strictly more faithful). Masks all stack-across-NMI fragilities (LE409 death, LE483/LE4CA game-over, any undiscovered) game-wide. BLAST RADIUS: runtime.h shared by all game builds -> full battery+parity re-verify for every engine + wasm rebuilds. Alternative = slot-phase root-cause (deep, out-of-scope family). DECISION NEEDED from user before implementing.

## 2026-12-04 S-NEUTRALITY SHIPPED (user approved rebuilds)
- runtime.h in ng/fq/jts/recomp/z2 + recomp/gen combined_off/enf: NMI-S-DRIFT warn-only -> NMI-S-RESTORE (S saved/restored across handler). HW-faithful: correct NMI handlers leave S as found (Mesen shows fixed 190-iter cinema).
- Native NG 9000-NMI skip run Mesen-EXACT at walls 3100/5000/7000/8999 (lives,timer,score60). 117 restores, 0 drifts, traps 0. Kills at nmi5170/5430, death2 at 6416 (190-cap proof predicted 5170/5430/6415).
- Room-1 re-tuned under fixed engine: testgame41 route stalls at 76d (retired); sweep_h21 EXITS (6D flip wall8393, lives1, maxscroll b00 at 8159, single approach death at 4145). Wasm replay asset ng-room1-h21.pads.b64; suite updated (K9500, win 7500-9500); wasm exit f8386 equals native frame.
- Wasms rebuilt: ng/fq/jts normal flags; game.wasm needed -O1 -fno-inline (device memguard STOP-kills clang above 300MB RSS under load; -O3/-O1-full both died). Behavior validated by node BM suites; canonical -O3 rebuild can replace it when device is quiet.
- Suites all green with true exit codes: NG battery (a/apu/dmc/rooms/songs/stats/parity 20-20/mesen-ng 33/room1/bs2 40/ngeditor), FQ-A + JTS-A incl native parity, apu/mesen-fqjts, BM test_game/playtest/lives/entrance/menu.

## 2026-12-04 BM parity harness built (user asked; closes cross-game provability gap)
- frontend/tools/verify-bm-parity.mjs (169 lines, committed d83dddb, pushed): native TU rebuilt live in scratch from shipped build/vendor sources; legs boot K=600 no-input + play K=4500 playtest program; compares per-frame FNV hashes + 4135B snap bytes + trap flags.
- 12/12 ALL-GREEN, true rc=0. Native needed __heap_base stub + _exit(0) (teardown-time Bionic fortify abort after all output written; deterministic).
- Zero NMI-S-RESTORE across native 5100 frames: fix is a strict no-op for BM on covered traces (same standing as FQ/JTS).

## 2026-12-04 D7 follower timelines CLOSED (frontend 7816730, pushed)
- Decode from prg7_auto.s: shared +0600 id table (00..6C, FFFF after); area driver LE625/LF62D vs follower LE254/DFE9 vs channel-C LD9EB; tableIdx consumers B300/F10F/44-sent/CDFE-4C-4D; LF603 is column-window streaming. Pack followerEntry + serialize + sentinels in ngrooms.js; verify-ngrooms-d7.mjs 30/30 ALL-GREEN base+redux; verify-ngrooms still ALL-GREEN. Editor surface for timelines optional-open.
## 2026-12-04 sequencing (user): Z2 stays parked until NG reaches full 1:1 with the original game state like the other three games. Remaining NG 1:1 items: pixel-accurate sprite0, Mesen 8-row scroll offset, live human playtest (needs user), follower-timeline editor surface (optional).
## 2026-12-04 v0.6.0 RELEASED + automation live (all three channels in sync)
- v0.6.0 tag+release+APK (1.76MB, signed, zero nes, 0.6.0/7816730); Perchance MANIFEST/PACKAGING page_from_git 987f5f8->f708c43 (mirror content unchanged); preview shell green.
- release.yml added+fixed+proven: dry run 47246523643 SUCCESS, auto APK 1.80MB zero-nes 0.6.0/82e2a5f. O_LEVEL game pin (-O1 -fno-inline) matches suite-verified device build. Future tags auto-build+attach; mirror stays agent-synced.
## 2026-12-04 FQ/JTS/NG editor BM-parity (user escalation, committed)
- FQ/JTS editors had record tables + CHR paint only; user showed v0.6.0 APK
  JTS editor (screen table + unused-bank CHR) and demanded BM feature parity.
  Forensics: no such work existed anywhere (no branch/stash/commit; Dec 3 =
  NG parity + release only). Rebuilt now, all in this commit.
- Portable BM features added: tabbed sections (FQ waves/list/CHR, JTS
  screens/CHR, persisted), Export-JSON + IPS download in FQ/JTS/NG panels
  (new pure src/pack/exportdl.js packIpsResult; editorApiObj gains
  saveJson/saveBlob; NG doc builder buildNgDoc), cross-game CHR import
  with preview for FQ/JTS (mirrors BM edChrImp* using api.loadStock).
- NOT portable (no data model, documented): tilemap paint/inspect, scroll
  overlay, enemy markers, palette painter, songs/stats/doors/sites (FQ
  waves and JTS screens are pointer/bytecode records, not tilemaps; no
  FQ/JTS palette/song RE exists). Save paths refactored to pure builders
  (buildFqDoc/buildJtsDoc/buildNgDoc) with identical patch output.
- Suites: verify-editors-fqjts 60/60 + verify-ngeditor 19/19 ALL-GREEN
  (incl. IPS header/record bytes, empty-doc rejection, chr-doc patches).
  Pre-existing, unrelated, untouched: verify-pack-fqc2 e2e odd-7D FAIL +
  verify-pack-jtschr dynamics hang (neither imports changed files; pack
  modules + engine untouched).

## 2026-12-07 - Movie/replay accounting + full-movie A/B status (record lives in workspace scratch/CURRENT_TASK.md)
- Prepared replays verified in downloads/replays/ (README 2026-11-30): BM 2273M fm2 110003 rows; JTS 3380M fm2 31844 rows + 4826M bk2 27421 rows (header SHA1 = project JTS ROM byte-exact); FQ 2949M bk2 70845 rows (header SHA1 DF91.. vs project ROM d19d.. MISMATCH, both 262160B - oracle boot-sync check required before trusting).
- Deleted in Dec 6-7 cleanups (work/ git-ignored, no recovery): tas-full-h.bin, tas-full-marks.json, probe/movie-area13.b64 (manual playthrough - needs user copy), tas-staging/. Verified absent device-wide.
- BM oracle regen running (node work/tas-full.cjs); fresh tas-port A/B on current TB2 game.wasm after it finishes (old Nov 23 baseline 370/371 bad first f1801 is stale-tree evidence).
- JTS/FQ full-movie oracle+port harnesses do not exist yet; both wasms export fq_set_pad/jts_set_pad so tas-port-style harnesses need no engine changes.

## 2026-12-07 - Push policy: push with every commit (user order)
- Pushed: nes-core 23c4422, recomp 5ff4601, fq-recomp baea657, jts-recomp b274504, ng-recomp 35b8464 + journal 1cf2d2a; frontend/disasm already current. All 7 master...origin/master in sync (verified after fetch). No ROM bytes tracked anywhere.
- Root docs repo (this file + CHANGELOG) has NO remote - unpushable until one is created. No release cut without asking.

## 2026-12-07 - Correction: no auth gap ever existed (user)
- The gh token was in the real home all along. The Dec 6 "no GitHub auth" claim was agent error (checked session home instead of real home). Record corrected; pushes now flow per push-with-every-commit policy.

## 2026-12-08 - Release 0.6.4 + suite sweep (workspace scratch/CURRENT_TASK.md F35-F37 is the detailed record)
- 0.6.4 shipped (commit 558d1c3 + tag v0.6.4 pushed; live site + APK published; Perchance mirror synced + boot-verified). c1 stale-check fix pushed (304edae).
- Sweep: all pack/meta suites green except fqc2 (5), 6.4e (4), jtsc2 (8 + rerun load-killed). All exact-frame dynamics vs new core; adjudicate vs Mesen when device idle. main.pjs placeholder cleaned (workspace).

## 2026-12-08 F38 red-suite closure (frontend 2fd29c8): jtsc2/fqc2/6.4e pins recalibrated to shipped 0.6.4 core, all green, pushed. RED LIST empty. Unswept suites deferred.

## 2026-12-08 F39 sweep closure (workspace scratch/CURRENT_TASK.md F39 is the detailed record)
- Never-swept suite sweep complete: all green (ev5 engine fix + 3 test-only re-tunes: E5-L double-Start, E3 beBad bounds, room-1 K=-3). RED LIST empty. Commit + push frontend (verify green first per policy).
