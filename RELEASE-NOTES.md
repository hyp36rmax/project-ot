# PROJECT OT — VO EXPERIENCE | RC2

**v0.8.0-rc.2 · Windows x64**

<!-- VIDEO SLOT: Christmas showcase -->

## Local VS and LAN VS

Two players, one PC. Play side by side, stack P1 above P2 or give each player a dedicated display. Choose original 4:3, Hor+ or Vert+ where supported. Widescreen layouts cover 16:9, 21:9 and 32:9.

| Local VS · side by side | Local VS · stacked |
|---|---|
| ![Local VS with both players fighting side by side](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/local-vertical-combat.jpg) | ![Local VS with P1 above P2](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/local-stacked-combat.jpg) |

<!-- VIDEO SLOT: Local VS -->

On LAN, press **F6** during combat to change your aspect ratio independently. Under **Display**, toggle **Player Name** and **Network Ping** separately. Both default to Off. Player names use 24 px at standard scale. Ping appears only when a valid round-trip measurement becomes available.

![LAN VS on Space Carrier with player name and ping](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/lan-space-carrier-p1.jpg)

<!-- VIDEO SLOT: LAN VS with ping -->

## What changed during combat

How quickly does each player’s input register during a match? Short Local VS tests compared Flycast 2.7 with Flycast Lean VOOT during Temjin vs. Raiden combat.

Local VS input comparisons include Flycast Lean VOOT running alongside PROJECT OT Experience. Separate renderer measurements cover frame pacing.

![Pre-RC2 Local VS software tests vs Flycast 2.7. Average median input time down 21%, share over 16.67 ms down 49%, P95 frame interval down 33%.](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/combat-performance.png)

| Local VS measurement | Flycast 2.7 | Flycast Lean VOOT |
|---|---:|---:|
| P1 median input time | 10.70 ms | 8.25 ms |
| P2 median input time | 10.47 ms | 8.52 ms |
| Inputs taking over 16.67 ms | 38/165 (23.0%) | 18/153 (11.8%) |

P1 and P2 medians averaged **8.39 ms**, down from **10.59 ms**. Software input time improved by **2.20 ms (21%)**. Inputs taking longer than one 60 Hz frame dropped from 23.0% to 11.8%, a **49% relative reduction**.

A separate renderer test measured **33% shorter frame intervals at P95**. P1 dropped from 28.52 to 19.27 ms. P2 dropped from 28.57 to 19.13 ms.

**Test conditions** — Pre-RC2 builds, Ryzen 9 5950X, RTX 3090, DX11 widescreen, 1080 px internal height. Each run covered 11 seconds of combat. Input testing used one run per build. Renderer testing compared one Flycast 2.7 run with two pooled Lean runs.

**Measurement limits** — Synthetic inputs entered at JVS read in instrumented Flycast 2.7 and through Lean’s controller worker. Timing stopped at host detection. Different input paths limit direct comparison. Results exclude physical button-to-screen latency.

## VMU support

Load custom VRs, colors and emblems in **Solo, Local VS, LAN VS and Training**. Local VS keeps names and VMUs tied to player slots. LAN VS uses each station’s Player 1 name and VMU regardless of who hosts.

Choose **CUSTOM LOAD** at character select. Returning challengers can load again. Press **F9** to cycle VMU views. Choose **Large** to see your custom emblem.

New cabinet profiles enable native VMU support. Older LAN profiles use a temporary session copy when needed, preserving original operator settings.

![Both custom VMU emblems in two-player Training](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/2p-training-vmu-large.jpg)

## Four secret arenas

Play Distorted Shrine, Tangram Zero Orbit, Space Carrier and Training Grid in Training, Local VS and LAN VS. Choose a stage by name in CPU Training. In 2P Training, select a stage in-game. For Local VS and LAN VS, use [secret arena inputs](https://github.com/hyp36rmax/project-ot/blob/main/docs/training-and-arenas.md#secret-arena-inputs).

| Distorted Shrine | Tangram Zero Orbit |
|---|---|
| ![AJIM in Distorted Shrine](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/ajim-distorted-shrine.jpg) | ![Combat in zero gravity](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/tangram-zero-orbit.jpg) |
| **Space Carrier** | **Training Grid** |
| ![Prototype Raiden on Space Carrier](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/space-carrier-prototype-raiden.jpg) | ![Training Grid combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/training-grid.jpg) |

## Training and Command Guide

Record P1 or P2 into any of six shared slots. Choose **Once** for a single take, **Loop** for repeated practice or **Random** to mix recordings from one player. Your other controller stays live.

RC2 handles simultaneous Start presses during 2P Training setup, recognizes an additional native stage and keeps recording active when you resume from a menu.

Press **F4** to cycle Training overlays or turn them off. Check execution with Input History and Input Rhythm. Frame Data and a color-coded Frame Meter show Startup, Active and Recovery. Cancel Meter shows when you can interrupt recovery. Each player gets independent readouts in 2P Training.

| 1P Training | 2P Training |
|---|---|
| ![Input rhythm, history and frame data](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/training-osd.jpg) | ![Separate P1 and P2 training readouts during combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/2p-training-osd.jpg) |

<!-- VIDEO SLOT: 1P Training -->
<!-- VIDEO SLOT: 2P Training recording and playback -->

Open **VR Moves** for special moves and cancels unique to your Virtuaroid. **Basic Moves** and **Advanced Techniques** cover shared mechanics. **Glossary** explains weapon notation and directional arrows.

| VR Moves | Advanced Techniques |
|---|---|
| ![Temjin special moves and cancels](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/guide-vr-moves.png) | ![Command Guide technique breakdown](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/guide-advanced-techniques.png) |

## Controllers

RC2 adds Reflex Adapt profiles for Saturn and Dreamcast Twin-Sticks, Saturn Control Pad, Saturn 3D Control Pad and Dreamcast Controller. Raphnet profiles remain available.

| Twin-Stick | Special | Quick Message during intros |
|---|---|---|
| HORI EX | Tap Back or Start | Hold A and move your left lever |
| TANITA | Tap Square or Start | Hold Select and move your left lever |

[Controller setup and shortcuts](https://github.com/hyp36rmax/project-ot/blob/main/docs/controllers.md)

## Before upgrading

Extract RC2 into a new writable folder. Keep your existing installation until you’ve checked saves and settings. Use matching builds on both LAN stations. See [Match Board and Direct Connect](https://github.com/hyp36rmax/project-ot/blob/main/docs/lan-vs.md#match-board), [installation](https://github.com/hyp36rmax/project-ot/blob/main/docs/getting-started.md) and [VMU setup](https://github.com/hyp36rmax/project-ot/blob/main/docs/multiplayer.md).

## Compatibility

PROJECT OT targets 60 FPS and 1,000 Hz controller polling. Two views can increase CPU and GPU load. Minimum hardware specifications and Steam Deck support remain unconfirmed. LAN VS supports local networks only. No internet netplay.
