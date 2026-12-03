# The Haunted — Mary vs Sister Morning

A first-person 3-lane forest runner: run toward the manor, **dodge the trees** (they can't be vaulted), **vault fallen trunks and stone fences**, and stay ahead of Sister Morning, who is rustling through the mist behind you.

## Play

```
open index.html   (double-click works — it's one self-contained file)
```

| Action | Desktop | Mobile |
|---|---|---|
| Change lane | `A`/`D` or `←`/`→` | swipe left / right |
| Vault | `Space` | swipe up, or quick tap |
| Run again | `Enter` | — |

Trunks and fences: **vault**. Trees: **dodge**. The Sister's rustle grows louder as she closes — when it reaches you, she does. Reach the manor and you win.

Vaulting a fallen trunk cleanly gives you a small **speed boost**: the pace lifts, the FOV widens, and the camera dips low over the ground for a beat before easing back — a lunge, not just a jump.

## What's inside

- **One file.** All art is embedded as base64 and the music is an embedded MIDI piano score rendered through a Web Audio synth (low, film-music style). The only external dependency is three.js from a CDN, so it needs a network connection on first load.
- **Sound is gesture-locked.** Browsers require a click/tap before audio may start — press **Run** and it comes up with the wind bed, dampened footsteps, and the piano. On iPhone, set the session to *playback* (done in code) so the silent switch doesn't mute it.

## Settings panel

A hidden settings panel for fine-tuning the run. **Tap 3 times on the top area of the splash screen (over the title)** to reveal it; tap again (or the ×) to hide it. Every label carries a tooltip with a sentence of context — hover, focus or tap it. The panel stays open into a run, so you can tune the mix and the mechanics live.

**Sound & motion** — music bus gain, piano transpose, footstep/impact volume, wind bed, trunk-vault boost, camera dip depth, and how long the camera holds low.

**Game mechanics** — pace, chase (Sister's closing speed), obstacle spacing, starting gap, jump height, vault clearance, and lunge frequency. Each is a live multiplier, so moving a slider changes the real game logic instantly — e.g. push **Chase** up to make Sister Morning close in faster, or **Spacing** up for a more forgiving forest.

## Assets

Source art by **The Legomen** (hand-drawn, near-black silhouettes on solid backdrops):

```
Assets/        generated source images (splash, Mary, Sister Morning, trees, obstacles)
Art Reference/ original references + Haunted_score.abc (the melody behind the piano track)
```

## Versions

- **v0.2** — trunk-vault boost with low camera dip, Enter to restart, and the hidden settings panel with game-mechanic tuning
- **v0.1** — first playable build (git tag `v0.1`)
