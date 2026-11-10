# Blaster Master changelog (newest on top; fresh from the 2026-11-10 refocus — earlier lifting history preserved in git log)

## 2026-11-10 — Frontend spec + plan written (user order): new SPEC.md (JS play-frontend: start/reset, player + agent control, touch + Bluetooth, canvas + WebAudio, modular systems, C/JS contracts, budgets) and PLAN.md (P0 spikes through P7 playthrough, acceptance-gated per phase). CURRENT_TASK.md now points at them; frontend/ repo gets created in P1. How verified: docs read-back + grep-clean + clean tree + commit.


## 2026-11-10 — Refocused on the play-frontend (user order): work/ scratch cleared back to the ROM plus room for the frontend build (was 870M of old engine-test scratch, now under 1M); docs rewritten around the single goal — headless emulator plus custom frontend, full playthrough with real inputs. tools/guard.sh disk preflight added. How verified: du before/after, rebuilt-docs read-back, clean tree, commit.
