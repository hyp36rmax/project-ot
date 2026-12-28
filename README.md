<!-- POT-MEDIA03:branding -->
<p><img src="https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/branding/project-ot-logo.png" alt="PROJECT OT — VO Experience logo" width="420"></p>
<!-- /POT-MEDIA03:branding -->

# PROJECT OT
### Virtual On Experience

**Original Virtual-On: Oratorio Tangram M.S.B.S. Ver. 5.66 arcade gameplay on modern Windows PCs.**

PROJECT OT pairs original SEGA NAOMI gameplay with modern controllers, expanded display options and linked multiplayer.

Built around the original arcade release, the goal is to make *Oratorio Tangram* more accessible without changing what made it special.

## RC2 Controller & Performance Update · `v0.8.2-rc.2` · Windows x64

[Controller & Performance release notes](docs/releases/v0.8.2-rc.2/RC2-Controller-Performance.md) · [Hotfix release notes](docs/releases/v0.8.1-rc.2/RC2-Hotfix.md) · [Original RC2 release notes and performance results](RELEASE-NOTES.md) · [RC2 setup](#installation) · [Package versions and checksums](docs/packages.md)

| RC2 highlights | What you can do |
|---|---|
| [Traditional Gamepad](docs/controllers.md#traditional-gamepad) | Customize Primary and Alternate bindings, remove unwanted assignments, assign Special and prevent accidental jumps while rotating. |
| [Single Application](docs/local-vs.md#one-taskbar-icon) | Play Local VS and 2P Training across one or two displays with one taskbar icon and Alt+Tab entry. |
| [Live graphics settings](docs/display.md#graphics) | Adjust Rendering Quality, VSync and filtering mid-match. Select **Resume** to apply changes. |
| [Update notifications](docs/getting-started.md#update-notifications) | Select **Update Available** on the Title screen to compare versions and open GitHub Releases. |
| Controllers | Use modern pads, arcade Twin-Sticks or original SEGA hardware with Reflex Adapt and Raphnet. |
| Local VS | Play side by side, stacked or across two displays. |
| LAN VS | Bring your own VMU, player name and display settings. Check ping during combat. |
| VMU | Load custom VRs in Solo, Local VS, LAN VS and Training. |
| Training | Record either player across six shared slots and practice cancel timing. |
| Command Guide | Look up VR-specific moves, cancels and advanced techniques. |
| Secret arenas | Play four additional stages in Training, Local VS and LAN VS. |

![Local VS with both players fighting side by side](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/local-vertical-combat.jpg)

<!-- VIDEO SLOT: Christmas showcase -->
<!-- VIDEO SLOT: Attract mode -->

## Getting Started

### Requirements

Windows x64 PC, compatible gamepad or Twin-Sticks, and your legally obtained *Virtual-On: Oratorio Tangram M.S.B.S. Ver. 5.66* game and SEGA NAOMI firmware.

### Microsoft Prerequisites

| Software | Official Download |
|---|---|
| Microsoft .NET 10 Runtime x64 | [Microsoft .NET 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) |
| Microsoft Visual C++ Redistributable x64 | [Microsoft VC++ Runtime](https://aka.ms/vc14/vc_redist.x64.exe) |

[Check installation prerequisites](docs/getting-started.md#microsoft-prerequisites).

### Installation

1. Open [RC2 on GitHub](https://github.com/hyp36rmax/project-ot/releases/tag/v0.8.2-rc.2). Under **Assets**, choose `ProjectOT-v0.8.2-rc.2-Windows-x64.zip`.
2. Extract into a new writable folder. Keep your earlier installation until you’ve checked saves and settings.
3. Place your compatible `vonot.zip` and `naomi.zip` in `data/`. Leave both compressed.
4. Launch `ProjectOT.exe`. First launch prepares arena resources locally.
5. Hold Start, release and tap again when prompted. Claim each controller separately for Local VS.

[Pick Up & Play Guide](docs/README.md) · [Native source and checksums](docs/packages.md)

## Features

### Original Arcade Experience

Play NAOMI 5.66 with original movement, weapons, combat mechanics and linked competition.

### Unified Experience

A dedicated Runtime and Experience framework bring original NAOMI 5.66 gameplay to Windows.

Configure controllers, displays and audio in one place. Choose Solo, Local VS, LAN VS or Training from Title.

### Solo

Claim a controller at startup, pick your Virtuaroid (VR) and take on CPU opponents.

![Solo combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/solo-combat.jpg)

<!-- VIDEO SLOT: Solo -->

### Controllers · Reflex Adapt, Raphnet and Arcade Twin-Sticks

Still playing with Saturn or Dreamcast Twin-Sticks? RC2 adds dedicated Reflex Adapt profiles for both, plus Dreamcast, Saturn and Saturn 3D pads.

In **Settings → Controllers**, choose **Gamepad** or **Twin Sticks** for each player. Mix controllers or use two matching sets.

Assign controllers, map buttons, calibrate analog sticks and test inputs directly in PROJECT OT.

#### SEGA controllers with USB adapters

| Original hardware | Reflex Adapt | Raphnet |
|---|---|---|
| Saturn Twin-Stick | Reflex Adapt Saturn Twin-Stick | Raphnet Saturn Twin-Stick |
| Dreamcast Twin-Stick | Reflex Adapt Dreamcast Twin-Stick | Raphnet Dreamcast Twin-Stick |
| Saturn Control Pad | Reflex Adapt Saturn Pad | Raphnet Saturn Gamepad / 3D Pad |
| Saturn 3D Control Pad | Reflex Adapt 3D Pad | Raphnet Saturn Gamepad / 3D Pad |
| Dreamcast Controller | Reflex Adapt Dreamcast | Raphnet Dreamcast |

Raphnet uses one profile for both Saturn pads. Reflex Adapt gives each pad its own layout. Use XInput mode for Reflex Adapt Twin-Sticks.

**Dreamcast pad tip:** Reflex Adapt uses D-pad movement and analog turning. Raphnet uses analog movement and D-pad left/right for turning.

#### Modern gamepads and arcade hardware

| Profile | How it plays |
|---|---|
| Arcade Gamepad (Twin-Stick) | Use both analog sticks like arcade levers. |
| Console Gamepad (Traditional) | For D-pad movement, assign ↑ ↓ ← → to Move Up, Down, Left and Right. Bind up to two inputs per action. |
| HORI EX Twin-Stick | Tap Back or Start for Special. Hold A with your left lever during intros for Quick Message. |
| TANITA Twin-Stick | Tap Square or Start for Special. Hold Select with your left lever during intros for Quick Message. |
| Custom / Brook / PCB Twin-Stick | Check right-lever directions on boards using face buttons. |

Xbox and compatible XInput gamepads work with both Game Pad layouts. For PlayStation controllers, use a compatible XInput setup.

Hardware testing covered all supported controllers across multiple configurations. Use **Test Controls** to check your setup before a match.

[Controller setup and shortcuts](docs/controllers.md)

#### Traditional Gamepad

Customize your controls under **Settings → Controllers → Game Pad (Traditional)**.

![Traditional Gamepad dashboard with Special assigned to RB](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/special.png)

| Feature | Function |
|---|---|
| Primary and Alternate | Assign up to two inputs per action. |
| Unassign | Clear individual bindings without affecting other assignments. |
| Jump Suppression During Rotation | Prevent unintended jumps while rotating. Off by default. |
| Special | Assign a dedicated button for supported Virtuaroid actions, including Cypher transformation. |

Simultaneous Left Weapon and Right Weapon inputs continue to activate Center Weapon.

[Controller setup and customization](docs/controllers.md#traditional-gamepad)

### Local VS: One PC, Two Players

Play linked cabinet matches on one Windows PC.

**Single Display:** At 16:9 or 21:9, choose **Stacked Hor+** or **Side by Side Vert+**. Each player gets independent controls and a separate view.

![Local VS with P1 above P2](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/local-stacked-combat.jpg)

<!-- VIDEO SLOT: Local VS -->

**Dual Display VS:** Give each player a dedicated monitor with independent display settings. Face two screens toward each other for head-to-head play.

Share an ultrawide screen or use separate monitors to recreate a two-cabinet arcade setup.

[Local VS Guide](docs/local-vs.md)

### Arcade Cabinet Mode

Build a dedicated twin-cabinet setup with modern PC hardware.

Both players keep independent controls. Share one screen or assign a monitor per player under **Settings → Display**.

Turn on **Settings → Gameplay → Arcade Cabinet Mode** to keep both cabinets running between matches.

### LAN VS: Local Network Multiplayer

Match Board lets players discover available stations, challenge opponents, accept matches and confirm readiness. Use Direct Connect if automatic discovery fails.

**Wired Ethernet recommended for competitive play.** Wi-Fi supported. Connection quality depends on your network hardware, adapter drivers and wireless conditions. Use matching RC2 builds on both PCs.

Each PC uses its own Player 1 name and VMU, regardless of who hosts. Press F6 during a match to change aspect ratio. Under Display, switch Player Name and Network Ping on or off independently. Both default to Off. Ping shows round-trip time in milliseconds when available.

![LAN VS on Space Carrier with player name and ping](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/lan-space-carrier-p1.jpg)

<!-- VIDEO SLOT: LAN VS with ping -->

[LAN VS Guide](docs/lan-vs.md)

### Modern Displays

Choose **Settings → Display → Session → Local VS**. Under **Single Display**, open **Arrangement & Fit** and set **Aspect Ratio**.

| Shared screen | Local VS layout |
|---|---|
| 4:3 | Stacked: P1 above P2 |
| 16:9 | Stacked Hor+ or Side by Side Vert+ |
| 21:9 | Stacked Hor+ or Side by Side Vert+ |
| 32:9 | Side by side: two 16:9 views |

Hor+ shows more scenery to either side. Vert+ shows more above and below your VR. Choose **Borderless** for selectable layouts or **Windowed** for a resizable window. For two monitors, choose **Dual Display VS** and set each player's aspect ratio separately.

[Compare layouts and monitor assignments](docs/display.md#single-display-and-dual-display-vs) · [Rendering Quality and VSync](docs/display.md#graphics)

| Network · player names | Display · gameplay overlays |
|---|---|
| ![RC2 player identity and station settings](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/network.png) | ![RC2 display layout, player name and ping options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/display.png) |

[Display Settings](docs/display.md)

### VMU Saves and Custom Virtuaroids

**Bring your VMU into every mode.** Load custom Virtuaroids, colors and emblems in Solo, Local VS, LAN VS and Training.

| Mode | VMU assignment |
|---|---|
| Solo | Player 1 |
| Local VS | Separate cards for P1 and P2, including dual displays |
| LAN VS | Each PC uses its own Player 1 card, regardless of cabinet role |
| 1P Training | Player 1 |
| 2P Training | Separate cards for P1 and P2 |

Open **Settings → Gameplay → Refresh VMU Library** and assign your cards before starting a session. At character select, choose **CUSTOM LOAD**, then pick your VR in **Customize Data Select**. Press **F9** to cycle VMU views or hide them.

[VMU setup and importing saves](docs/multiplayer.md)

![Both custom VMU emblems in two-player Training](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/2p-training-vmu-large.jpg)

### 1P and 2P Training

Want to punish a dash attack? Record it, loop it and practice your counter. Record a second attack with your opponent’s controller, then switch to Random and react to either attack.

![1P Training with input history, rhythm and frame meters](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/training-osd.jpg)

| Training tool | What to look for |
|---|---|
| Input History | Directions, button presses and releases |
| Input Rhythm | Frames between inputs |
| Frame Data | Startup, Active and Recovery counts |
| Frame Meter | Color-coded phases across a move |
| Cancel Meter | When a follow-up can interrupt recovery |

Press F4 to cycle overlays through Off. In 2P Training, each player gets independent readouts.

![Separate P1 and P2 training readouts during combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/2p-training-osd.jpg)

<!-- VIDEO SLOT: 2P Training recording and playback -->

Pause and open **Training → Record & Playback**. Choose P1 or P2 and one of six shared slots. Once plays a single take, Loop repeats it and Random mixes takes from one player. Your other controller stays live. Stop playback to regain control. Round resets or leaving Training can clear recordings.

### Command Guide

Open **VR Moves** for special moves and cancels unique to your Virtuaroid. **Basic Moves** and **Advanced Techniques** cover shared mechanics. **Glossary** explains weapon abbreviations and directional arrows.

| VR Moves | Advanced Techniques |
|---|---|
| ![Temjin special moves and cancels](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/guide-vr-moves.png) | ![Command Guide technique breakdown](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/guide-advanced-techniques.png) |

### Secret Virtuaroids

For Solo, Local VS and LAN VS, turn on **Settings → Gameplay → Unlock Hidden Characters** before play. For LAN VS, enable it on both PCs. At character select, hold both Turbos through confirmation.

| Virtuaroid | Highlight | Hold | Confirm |
|---|---|---|---|
| AJIM | Random | Left Turbo + Right Turbo | Press Left Weapon |
| Prototype Temjin | Temjin | Left Turbo + Right Turbo | Press a weapon button |
| Prototype Raiden | Raiden | Left Turbo + Right Turbo | Press a weapon button |

Release both Turbos before confirming to select standard Temjin or Raiden. In CPU Training, choose AJIM or either prototype directly as your opponent.

![Prototype Temjin at Distorted Shrine](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/prototype-temjin.png)

### Secret Arenas

In **CPU Training**, select an arena by name. In **2P Training**, choose your stage in-game. In **Local VS or LAN VS**, highlight a stage, hold Left or Right Turbo as shown below and press Start once.

| Arena | Highlight | Hold | Press |
|---|---|---|---|
| Distorted Shrine | Random | Left Turbo | Start |
| Tangram Zero Orbit | Random | Right Turbo | Start |
| Space Carrier | Floating Carrier | Left Turbo | Start |
| Training Grid | Floating Carrier | Right Turbo | Start |

Tangram Zero Orbit has no ground or arena obstacles. Training Grid has a bounded floor. [Training and arena guide](docs/training-and-arenas.md)

| Distorted Shrine | Tangram Zero Orbit |
|---|---|
| ![AJIM in Distorted Shrine](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/ajim-distorted-shrine.jpg) | ![Combat in zero gravity](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/tangram-zero-orbit.jpg) |
| **Space Carrier** | **Training Grid** |
| ![Prototype Raiden on Space Carrier](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/space-carrier-prototype-raiden.jpg) | ![Training Grid combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/training-grid.jpg) |

### Local VS Input Timing and Frame Pacing

PROJECT OT combines Flycast Lean VOOT Runtime optimizations with dedicated controller acquisition and input routing through its Experience framework. Published Local VS input measurements reflect both working together.

Short pre-RC2 combat tests showed a **2.20 ms (21%)** drop in software input time. P1 and P2 medians averaged **8.39 ms**, down from **10.59 ms**. A separate renderer test showed **33% shorter P95 frame intervals**.

![Local VS software timing comparison. Median input time fell from 10.59 to 8.39 ms and P95 frame interval from 28.55 to 19.20 ms.](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/rc2/local-vs-timing.png)

Tests used synthetic inputs and different input paths. Results cover software timing only, excluding physical button-to-screen latency. [Compare Runtimes and review test conditions](RELEASE-NOTES.md#what-changed-during-combat).

## Screenshots & Gameplay

| Solo: Runway | Local VS: Stacked |
|---|---|
| ![Solo combat on a runway](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@ffbaa20f255946e1856c4bfc9187c2f50d56c840/assets/rc2/solo-runway.png) | ![Both players caught in a blast from opposite viewpoints](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@362098c2b1398e13de38a4838c160be2feae1245/assets/rc2/local-stacked-blast.png) |
| **LAN VS: Distorted Shrine** | **LAN VS: Tangram Zero Orbit** |
| ![Close-range hit at Distorted Shrine from P1's view](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@362098c2b1398e13de38a4838c160be2feae1245/assets/rc2/lan-shrine-impact.png) | ![P2 firing across Tangram Zero Orbit in zero gravity](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@362098c2b1398e13de38a4838c160be2feae1245/assets/rc2/lan-orbit-crossfire.png) |

See [display layouts](docs/display.md), [Match Board](docs/lan-vs.md#match-board) and [Training controls](docs/training-and-arenas.md).

## Frequently Asked Questions

### What does PROJECT OT do?

PROJECT OT lets you play *Virtual-On: Oratorio Tangram M.S.B.S. Ver. 5.66* on Windows using original SEGA NAOMI software.

### Does PROJECT OT remake Virtual-On?

No. PROJECT OT runs original NAOMI arcade software through a dedicated Runtime and adds controller, display and multiplayer options.

### Does PROJECT OT change arcade gameplay timing?

PROJECT OT targets native 60 FPS gameplay and 1,000 Hz controller polling. Faster polling doesn’t change move timing or guarantee a 1 ms response on screen.

### Does PROJECT OT support arcade Twin-Sticks?

Yes. PROJECT OT includes HORI, TANITA, Custom/Brook, Reflex Adapt and Raphnet profiles. Hardware coverage varies by device and revision. Check [Controller Setup](docs/controllers.md) and run Test Controls before playing.

### Do original Saturn and Dreamcast controllers work on PC?

Yes. Match your controller and USB adapter to a [Reflex Adapt or Raphnet profile](#sega-controllers-with-usb-adapters).

### Can players use different controllers?

Yes. Assign compatible gamepads and Twin-Sticks independently in Local VS.

### Can two players share one PC?

Yes. Share one display or give each player a monitor in Local VS.

### How does Arcade Cabinet Mode work?

One PC runs two persistent NAOMI cabinet environments. Each cabinet keeps independent controls and display settings for dedicated arcade setups.

### Does PROJECT OT support widescreen and ultrawide monitors?

Yes. Supported layouts include original 4:3, widescreen 16:9, ultrawide 21:9 and super ultrawide 32:9.

### Does LAN VS work over Wi-Fi?

Yes. **Wired Ethernet recommended for competitive play.** Wi-Fi performance depends on network hardware, adapter drivers and wireless conditions. [LAN setup](docs/lan-vs.md) · [Connection troubleshooting](docs/troubleshooting.md#lan-stations-cannot-connect)

### Does RC2 support online play?

RC2 supports local networks only. No internet netplay or rollback.

### Does VMU support cover every mode?

Yes. Solo and 1P Training use P1. Local VS and 2P Training support separate cards. LAN VS uses each station’s local P1 card. [VMU setup](docs/multiplayer.md)

### Can players import existing VMU saves?

Yes. Use supported BIN or VMU card images. Keep matching VMI and VMS files together when importing individual saves.

### Can 2P Training record an opponent’s moves?

Yes. Record either player into one of six shared slots. Choose Once, Loop or Random and control your side during playback. [Training guide](docs/training-and-arenas.md)

### Where can players check startup, active and recovery frames?

Press F4 during Training to cycle through Frame Data and Frame Meter views. Each player gets independent readouts in 2P Training.

### How do players select AJIM, Prototype Temjin or Prototype Raiden?

Enable **Unlock Hidden Characters** in Gameplay settings. Follow [character select inputs](#secret-virtuaroids) for each VR.

### How do players unlock secret arenas?

In VS, highlight Random or Floating Carrier and use [arena inputs](#secret-arenas). In CPU Training, choose a stage directly.

### Does PROJECT OT include game files?

No. Supply your own legally obtained game and firmware.

### Which parts of PROJECT OT include source code?

PROJECT OT publishes corrected Flycast-derived Runtime source. C# Experience launcher source remains private. Separate repositories don’t settle launcher source obligations, installation requirements or proposed recipient terms. See [Runtime Source & Licensing](#runtime-source--licensing).

## Runtime Source & Licensing

[Archived RC1 release notes: validation, known limitations, Runtime source and licensing](RELEASE-NOTES-v0.5.0-rc.1.md)

## Behind PROJECT OT

PROJECT OT started with a simple goal. Keep original arcade gameplay intact and make VOOT easier to play on modern hardware.

Plug in two sets of Twin-Sticks, set up two displays and play head-to-head, just like a pair of linked NAOMI cabinets.

### Development Journals

Explore development decisions, engineering challenges and discoveries behind PROJECT OT.

| Journal | Overview |
|---|---|
| **[Development Journal](docs/development-history.md)** | From original SEGA NAOMI hardware and Twin-Sticks to widescreen gameplay, linked cabinets, competitive play and RC2. |
| **[Engineering & Technical Journal](docs/technical-journal.md)** | Flycast Lean VOOT, Runtime optimizations, input latency, frame presentation, cabinet synchronization, Training and VMU integration. |
| **[Secret Arena Research](docs/secret-arena-research.md)** | Discovering hidden environments, investigating unused stage resources and bringing four additional arenas into playable matches. |

**Built for Virtual-On fans, by a Virtual-On fan.**

## Downloads & Support

[Downloads & Releases](https://github.com/hyp36rmax/project-ot/releases) | [Pick Up & Play](docs/README.md) | [Compatible Controllers](docs/controllers.md) | [Known Issues](docs/known-issues.md) | [Report a Problem](https://github.com/hyp36rmax/project-ot/issues) | [Credits](CREDITS.md)

---

PROJECT OT remains an unofficial fan project with no SEGA affiliation or endorsement. Original game content and trademarks belong to their respective owners.

**Preserve VOOT. Improve how you play.**
