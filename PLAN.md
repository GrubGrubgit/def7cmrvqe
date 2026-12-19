# PLAN — Sunsoft MMC1 trio play-frontend build order (SPEC.md is authority on any conflict)

Rule: phases run in order; a phase is DONE only when ALL its acceptance
checks pass on the phone. Newest status goes in CURRENT_TASK.md, newest
entry on top of CHANGELOG.md.

## Scope (owner restructure 2026-12-19)

Product = three Sunsoft games only: Blaster Master, Journey to Silius, Fester's Quest. Castlevania II and Zelda II are PARKED (trees untouched, no grinds) until owner reactivates. Ninja Gaiden transferred to the 'ninja' session (ng-* trees and its frontend fork are theirs; do not edit). SPEC non-goals apply again: no TAS tooling / accuracy-research grinds — acceptance = SPEC/PLAN phone-playable gates. No new game onboarding without explicit owner approval.

## New game onboarding

A game name is enough to start. Use the device bridge and canonical
checkouts, not the Perchance generator or its release mirror. Reuse a
shipped game as the baseline for engine integration, controls, saves,
replay, editor support where applicable, and release checks. Run the
verification on-device as maintainer; do not hand the user the test steps.
For replay parity, validate the original-ROM reference route before using
its trace as an oracle. Record verified gates and remaining divergences
in CURRENT_TASK.md; a run reaching the end of its input is not a pass.

## P0 — Toolchain + host spikes (decision phase, no game code)
Goal: answer the unknowns with measurements, record decisions in SPEC.md.
- S1: can the recomp C plus a thin platform adapter build to wasm on
  device? (clang wasm target / emscripten availability, hello-frame test.)
  If no usable wasm toolchain exists: native-test backend behind the same
  section-5 interface, used for verification only — the browser build stays
  the product and the plan adapts.
- S2: canvas hello in the Bridge WebView at 256x240 scaled (layout +
  `pixelated` + rAF timing). S3: WebAudio hello (AudioWorklet tone +
  underrun counting). S4: Gamepad API visibility in the WebView with a
  Bluetooth controller paired (axes/buttons enumerate? hotplug fires?).
  S5: touch multitouch event test (3 simultaneous touches tracked?).
Acceptance: each spike names its result with numbers; SPEC section 3
updated with the chosen build. Kill anything that fails here, not later.

## P1 — Platform adapter (C side of the section-5 contract)
Goal: the game code builds as a library exposing exactly init/reset/
set_pad/run_frame/video/audio/save/load — nothing more.
Steps: wrap (don't fork) the engine sources; thin NEW adapter file
(`frontend/platform/bm_api.c`, game code untouched); build script
(`frontend/platform/build.sh`) producing the P0-chosen artifact.
Acceptance: adapter compiles warning-free; `reset()` twice gives
bit-identical first frames; save→run→load→run reproduces the post-load bytes.

## P2 — JS shell + main loop + canvas renderer (`core/`, `video/`, `app.js`)
Goal: boot to the title screen on the phone.
Steps: loader, rAF loop with fixed-timestep frame advance + frame-skip
policy, canvas upload path, integer/fill scale modes, portrait + landscape
CSS, FPS meter, `window.BM` skeleton (start/reset/frame/screenshot working).
Acceptance: title screen renders and matches the ROM reference capture;
steady 60fps for 60s on the phone; reset returns to the identical boot.

## P3 — Audio pipeline (`audio/`)
Goal: game sound out of the phone speaker, no crackle.
Steps: AudioWorklet fed from the game PCM ring, device-rate handling,
mute/volume, underrun counter wired to `BM.stats()`.
Acceptance: title music plays clean for 60s; underruns == 0 on the counter;
mute + volume behave.

## P4 — Inputs (`input/`: keyboard, touch, gamepad, agent bus)
Goal: every action playable with thumbs or a Bluetooth controller.
Steps: virtual-pad bus first; keyboard driver (dev); touch controls
(d-pad + diagonals + A/B/Start/Select, multitouch, both orientations);
gamepad driver (standard mapping, hotplug/reconnect, fallback per P0-S4);
agent driver (`setPad`/`press` on the same bus).
Acceptance: 60s of thumb play with simultaneous run+jump; Bluetooth pad
drives the same 60s; agent `press()` script starts a new game to first
room entry. No keyboard touched during the touch/pad checks.

## P5 — UI shell (`ui/`)
Goal: reusable components a player can operate blindfolded.
Steps: start/reset/pause, state slots (save/load), volume, scale mode,
status line (fps/audio/frames). Thumb-sized, framework-free.
Acceptance: every control works by touch alone; slots survive a page
reload (persist blobs locally); a fresh reader finds reset in <10s.

## P6 — Agent API + verification harness
Goal: the agent can play and check itself.
Steps: finish `window.BM` (section 7), document in `frontend/README.md`;
device-side checks per phase re-runnable in one command; FPS/underrun
regression thresholds recorded.
Acceptance: scripted agent session (start → new game → first room →
screenshot → slot save → reload) green twice in a row on the phone.

## P7 — Playthrough + polish
Goal: prove it is a game frontend, not a demo.
Steps: human-thumb playthrough of the opening area to first dungeon entry;
fix input/audio/video issues found; performance pass (sustained 60fps,
latency <100ms touch-to-photon); README + controls help in-app.
Acceptance: opening area completable by touch; no P0–P6 regressions;
final `guard.sh` + full-check run green, committed.
