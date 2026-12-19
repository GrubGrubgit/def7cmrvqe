# SPEC — Sunsoft MMC1 WASM Engine play-frontend (Blaster Master · Fester's Quest · Journey to Silius)

## 1. Goal
Play the statically recompiled Blaster Master C code on the phone through a
custom JavaScript frontend. This is a native port, NOT an emulator: the
lifted C IS the game. The frontend is its platform layer — it does what the
NES hardware used to do (video out, audio out, input in, frame timing), using
Canvas, WebAudio, touch/Bluetooth/keyboard, driven frame by frame from JS.
The ROM is never executed; it stays on disk purely as the ground-truth
reference for verification captures.

Non-goals: emulation core, ROM execution, accuracy research, TAS tooling,
netplay, desktop-only features. Anything that only serves automated batch
verification is out of scope — this frontend exists to PLAY the game.

## 2. Target platform and constraints
- Primary: the Bridge Console app WebView on this phone (Chromium). No
  keyboard exists — touch controls and Bluetooth controllers are first-class
  inputs, not fallbacks.
- Secondary (portability): any modern desktop/mobile browser. Same code path;
  keyboard is a dev convenience only.
- On-device builds only (Termux toolchain). The perchance generator workspace
  (main.pjs / index.html / src) is never touched — the frontend lives in
  `frontend/` in this repo family (own repo, see section 4).
- Performance budget: full speed (60fps NTSC) on the phone with headroom;
  input-to-photon latency under 100ms on touch.

## 3. Architecture
```
+--------------+   +-------------------+   +---- wasm ----+   +----------------+
| recomp C     |   | C platform adapter|   | (one build)  |   | JS shell       |
| game code    +--->| (NEW, small: video|-->|              +-->| canvas | audio  |
| (own repo,   |   |  frame, audio PCM,|   |                |   | touch | gamepad|
|  untouched)  |   |  pad state, clock)|   |                |   | UI | agent API |
+--------------+   +-------------------+   +----------------+   +----------------+
```
- The adapter is a thin NEW layer that maps game-code needs onto the section-5
  interface; engine sources are wrapped, never forked. One build target:
  wasm for play (plus an optional native-test backend behind the SAME
  interface, decided in P0, used only for verification, never shipped).
- The ROM is not executed at runtime — it is the ground-truth reference for
  verification captures only (section 8).

## 4. Module map (all under `frontend/src/`, vanilla ES modules, no framework)
- `core/` — wasm host + frame loop: instantiates the module, owns
  requestAnimationFrame pacing, exposes `reset()`, `stepFrame(pad)`,
  framebuffer hand-off, audio pump, state save/load. The ONLY module that
  touches the compiled game code.
- `video/` — canvas renderer: 256x240 upload, integer-scale + fill modes,
  `pixelated` rendering, portrait/landscape layout, FPS meter. No game code.
- `audio/` — WebAudio pipeline: AudioWorklet fed from the game PCM ring
  buffer, device sample-rate handling, mute/volume, underrun counter.
- `input/` — ONE virtual-pad bus. Sources: `touch.js` (on-screen d-pad +
  A/B/Start/Select, multitouch, portrait + landscape layouts), `gamepad.js`
  (Gamepad API incl. Bluetooth controllers: mapping, hotplug, reconnect),
  `keyboard.js` (desktop dev only), `agent.js` (programmatic pad writes — the
  same bus the thumbs use, so agent play and human play are identical).
- `ui/` — reusable shell components: start/reset/pause buttons, state slots,
  volume, scale mode, status line. Framework-free DOM; styling must be
  thumb-usable on a 6-inch screen.
- `app.js` — wiring only: instantiates systems, routes lifecycle, exposes
  `window.BM` (section 7). No logic beyond composition.

## 5. Platform interface (the surface between game code and frontend)
- `bm_init(rom_bytes)` / `bm_reset()` — cold start, deterministic from power-on.
  (Reference bytes only; the game logic runs recompiled, not emulated.)
- `bm_set_pad(mask)` — NES pad bits: 01=A 02=B 04=Select 08=Start 10=Up
  20=Down 40=Left 80=Right. Latched per frame.
- `bm_run_frame()` — advance exactly one 1/60s frame.
- `bm_video_rgba()` — pointer to 256x240 RGBA after the frame.
- `bm_audio_read(buf, n)` — pull up to n PCM samples (rate declared by
  `bm_audio_rate()`).
- `bm_save(buf) / bm_load(buf)` — opaque state blob for UI save slots.
- Everything else (game internals) stays behind this wall.

## 6. Input requirements
- Touch: d-pad with diagonal support, A + B, Start + Select; multitouch
  (run + jump + direction simultaneously); buttons sized/placed for thumbs;
  no keyboard needed for ANY action including reset and slot save/load.
- Bluetooth: any controller Android pairs must just work via the Gamepad API
  (poll each frame, standard mapping, hotplug + reconnect toasts). If a
  controller class fails in the Bridge WebView, the P0 spike must say so and
  the plan adapts (fallback: Bluetooth keyboard events via key codes).
- Agent: `window.BM.setPad(mask)` / `BM.press(frames, mask)` write the same
  virtual pad; `BM.frame()` / `BM.screenshot()` read back pixels; all calls
  are safe to issue from the bridge eval channel.

## 7. Agent + UI surface (`window.BM`)
`start()`, `reset()`, `pause(bool)`, `setPad(mask)`, `press(frames, mask)`,
`frame()` (advance exactly one frame, returns state summary), `screenshot()`
(canvas data URL), `save(slot)`, `load(slot)`, `stats()` (fps, audio
underruns, frames run). Documented in `frontend/README.md` once built.

## 8. Verification (per system, bottom-up — detail in PLAN.md)
Each PLAN phase ships with acceptance checks that run on device (e.g. P2:
title screen renders matching the ROM reference capture; P4: touch d-pad +
Bluetooth pad each drive 60s of play; P7: full first-area playthrough by a
human thumb). No phase is DONE until its checks pass on the phone.

## 9. Budgets and house rules (binding)
- `work/` stays ROM + small run artifacts only. `frontend/` holds all code.
- `sh tools/guard.sh` before every engine/frontend session (6GB free minimum).
- User approval for any single write over 100MB. No silent background jobs:
  every run is started explicitly and killed explicitly.
- Commits: what changed + how verified (checks from PLAN.md, e.g. "P2 DONE:
  title renders, 60fps, 0 audio underruns/60s").
