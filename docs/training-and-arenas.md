# Training and secret arenas

Choose **Training** at Title. Set **Training Partner**, review Round Timer, armor and Weapon Gauges, then choose **Start Training**.

| CPU Training | 2P Training |
|---|---|
| ![Training Setup with CPU opponent, stage and behavior controls](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-training-cpu.png) | ![Training Setup with Player 2 selected and original VR and stage selection](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-training-p2.png) |
| Choose CPU Opponent, Stage and CPU Behavior in setup. Pick your own VR in-game. | Choose **Player 2**. Both players use their assigned controllers and select VRs and stage in-game. |

For custom VRs, [assign VMUs](gameplay.md#assign-a-vmu) before launch. Use separate cards for two players.

## Practice a move

Press **Esc**, open **Command Guide** and choose a VR. **Basic Moves** covers shared inputs. **VR Moves** groups special moves and VR-specific cancels. **Advanced Techniques** covers shared techniques. **Glossary** explains directional arrows, weapons and timing.

![Command Guide glossary with weapon and turbo abbreviations](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-glossary.png)

| Input | Meaning |
|---|---|
| LW / RW | Left Weapon / Right Weapon |
| CW | Center Weapon, LW and RW together |
| LT / RT | Left Turbo / Right Turbo |
| ↑ ↓ ← → | Move the indicated lever in the arrow direction |
| + | Press together |

## Read your inputs and frames

Overlays appear when combat begins. In 2P Training, watch your own side. Press **F4** to cycle views through Off. Press again for Compact. Open **Esc → Training → Training Data** to inspect a move.

![Training Data settings for frame displays](https://fastly.jsdelivr.net/gh/hyp36rmax/project-ot@27e6f6b6a015308d8b8ef1650b1562f4d9cc7f90/assets/rc2/training-frame-settings.png)

| Tool | What to check |
|---|---|
| Input History | Direction changes, button presses and releases, newest first |
| Input Rhythm | Frame spacing between inputs. Choose a technique to practice its sequence. |
| Frame Data | Startup before an attack, Active when it can hit or fire, Recovery before control returns |
| Frame Meter | Read Startup in green, Active in red and Recovery in blue. Adjust **Frame Range** to zoom in or out. |
| Cancel Meter | Under **Frame Meter**, turn on **Show Cancel Window** and choose **Cancel Into**. Look for when that follow-up can interrupt recovery. |

![2P Training with independent input and frame displays during combat](https://fastly.jsdelivr.net/gh/hyp36rmax/project-ot@27e6f6b6a015308d8b8ef1650b1562f4d9cc7f90/assets/rc2/training-meters.jpg)

## Record a two-player drill

Press **Esc → Training** during combat. Find **Record & Playback** on the right.

![CPU Training controls with six recording slots, Record From and Playback Mode](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-recording.png)

**CPU Training example:** Record From offers Player or CPU. With **Player 2** as Training Partner, choose Player 1 or Player 2.

1. Choose one of six shared slots. Under **Record From**, select **Player 1** or **Player 2**. Choose **Record** to resume combat and start recording.
2. Perform a move on that player's controller. Reopen Training and choose **Stop Recording**. Pick another slot for your next take.
3. Select a slot containing a recording. Empty slots disable **Play**. Set **Playback Mode**, then choose **Play** to resume combat. Use your other controller to respond.
4. Choose **Stop Playback** to restore live control.

| Playback Mode | Practice |
|---|---|
| Once | Replay a single take and check your response. |
| Loop | Repeat a dash attack while you practice a punish. |
| Random | Record two different attacks from one player in separate slots. React to a random take from that player. |

Recordings are temporary. Resetting a round or leaving Training can clear them.

### 2P Training telemetry

Flycast Lean VOOT and PROJECT OT Experience now exchange linked Training data through shared memory. This reduces repeated file access and addresses intermittent write failures. P1 and P2 retain separate inputs and overlay data. Recording and playback still follow your player selections.

## Secret arena inputs

In CPU Training, choose **Stage** by name. In 2P Training, use in-game stage selection. In Local VS or LAN VS, highlight the entry below, hold the indicated Turbo and press Start once.

| Highlight | Hold | Press | Arena |
|---|---|---|---|
| Random | Left Turbo | Start | Distorted Shrine |
| Random | Right Turbo | Start | Tangram Zero Orbit |
| Floating Carrier | Left Turbo | Start | Space Carrier |
| Floating Carrier | Right Turbo | Start | Training Grid |

Tangram Zero Orbit uses open-space play. Expect no ground or arena obstacles. Training Grid has a bounded floor. If the local arena resources are missing, see [first-launch preparation](getting-started.md).
