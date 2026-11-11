# Blaster Master changelog (newest on top; fresh from the 2026-11-10 refocus — earlier lifting history preserved in git log)
## 2026-11-11 — Frontend L1 green (bm-frontend ad9b24f pushed): picker + drop-zone, iNES/NES2.0 parse, CRC32 + own MD5, pack v1 (8x16KB PRG + 16x8KB CHR, gap list fails loudly), IDB rom/packs/saves cache, wipe. Canonical device ROM builds zero-gap pack (hashes match record, log-only). Cross-restart reload byte-identical (crc 817b6e18 synthetic). WebDriver harness (real waits, SEVERE console gate) replaces dump-dom snapshots. Green twice, zero console errors. Next: L2 wasm core + C/JS contract.
## 2026-11-11 — Frontend L0 green (bm-frontend 29a4722 pushed): clang freestanding wasm spike (no emscripten; NMI+IRQ tails execute in node, sha256 stable twice), headless Chromium loop (console-error gate + screenshot + ready marker, green twice, zero errors), blank shell with window.BM.stats(). Full-engine no-gc-sections link proven (3MB, zero imports). SPEC section 9 freezes the toolchain. Next: L1 ROM loader + pack.
## 2026-11-11 — Static lift complete 2666/2666 (recomp bc23616 pushed, frontend pin 436e516): bank7t regen without EB96-EB97 exclude lifts NMI restore LEB91 + IRQ vector EB97 (ROM vectors NMI=EB7E RST=FFF4 IRQ=EB97); traps 8->7, combined 1.8MB gcc -O0 clean, maps unchanged 2666; no traces run, work/ 13M, guard 20GB free. Next: L0 toolchain + headless harness so untested boss and late areas get played with real input, no trace logging.


## 2026-11-11 — Frontend repo created (own remote bm-frontend, 739981d pushed): SPEC + L0-L7 bottom-up plan, ENGINE_PIN 2655b31, no code yet. How verified: git push master, clean trees.

## 2026-11-11 — Disasm now tracks actual disassembly in disasm/asm/prgN.s (commit 9af28c0, 32k lines, headers stripped; *.nes/*.bin/*.o still ignored). How verified: grep no /data/ paths, rebuild parity holds, clean trees.

## 2026-11-11 — Recomp vendored into recomp/gen/ (commit 2655b31): 5-bank lift 2664 groups, combined 1.8MB gcc -O0 clean (full C was never in git, work/ was ignored): disasm rebuild ROM-PARITY-OK, 5-bank lift 2664 groups, combined_enf.c 1.8MB gcc -O0 clean zero warnings, work/ 13M, guard 20GB free. How verified: rebuild.sh, da65 from committed info, gen_bank counts, gcc -c, guard.sh, clean trees.

## 2026-11-10 — Correction (user order): this is NOT an emulator — the lifted C IS the game and the frontend is its platform layer (Canvas video, WebAudio audio, touch/Bluetooth/keyboard input, frame timing); the ROM is reference-only, never executed. SPEC/PLAN/CURRENT_TASK rewritten around that model (single wasm build; platform adapter under frontend/platform/). How verified: docs read-back + grep + clean tree + commit.


## 2026-11-10 — Frontend spec + plan written (user order): new SPEC.md (JS play-frontend: start/reset, player + agent control, touch + Bluetooth, canvas + WebAudio, modular systems, C/JS contracts, budgets) and PLAN.md (P0 spikes through P7 playthrough, acceptance-gated per phase). CURRENT_TASK.md now points at them; frontend/ repo gets created in P1. How verified: docs read-back + grep-clean + clean tree + commit.


## 2026-11-10 — Refocused on the play-frontend (user order): work/ scratch cleared back to the ROM plus room for the frontend build (was 870M of old engine-test scratch, now under 1M); docs rewritten around the single goal — native-port platform layer plus custom frontend, full playthrough with real inputs. tools/guard.sh disk preflight added. How verified: du before/after, rebuilt-docs read-back, clean tree, commit.
