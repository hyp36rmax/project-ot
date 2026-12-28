# PROJECT OT

## Engineering & Technical Journal

**Revision V1.4 | December 2026 | Release Candidate 2**

[Development Journal](development-history.md) · [Engineering & Technical Journal](technical-journal.md) · [Secret Arena Research](secret-arena-research.md)

| | |
|---|---|
| Game | Virtual-On: Oratorio Tangram M.S.B.S. Ver. 5.66 |
| Original hardware | SEGA NAOMI |
| Runtime | Flycast Lean VOOT |
| Runtime foundation | Flycast v2.7 |
| Platform | Windows x64 |
| Release | `v0.8.0-rc.2` |

PROJECT OT development began with a straightforward objective. Preserve original NAOMI gameplay while improving how Virtual-On runs on modern hardware.

Early research focused on widescreen rendering, missing geometry and Twin-Stick compatibility. Subsequent development expanded into linked cabinet synchronization, input latency, frame delivery, Training Mode and native game behavior.

This journal documents engineering decisions, discoveries, performance measurements and lessons learned throughout development.

Some experiments became permanent improvements. Others helped identify limitations or eliminate approaches unsuitable for competitive gameplay.

Both remain valuable parts of PROJECT OT history.

## Contents

| Chapter | Research |
|---|---|
| 01 | [Engineering Progression](#01-engineering-progression) |
| 02 | [Runtime Efficiency](#02-runtime-efficiency) |
| 03 | [Input Acquisition and 1000 Hz Polling](#03-input-acquisition-and-1000-hz-polling) |
| 04 | [Flycast 2.7 vs. Flycast Lean VOOT](#04-flycast-27-vs-flycast-lean-voot) |
| 05 | [Frame Pacing and Cabinet Synchronization](#05-frame-pacing-and-cabinet-synchronization) |
| 06 | [Training Mode and Frame Data Research](#06-training-mode-and-frame-data-research) |
| 07 | [Local VS and LAN VS Architecture](#07-local-vs-and-lan-vs-architecture) |
| 08 | [Secret Arena Discovery and Implementation](#08-secret-arena-discovery-and-implementation) |
| 09 | [Hardware Requirements and Performance Headroom](#09-hardware-requirements-and-performance-headroom) |
| 10 | [Engineering Direction Beyond RC2](#10-engineering-direction-beyond-rc2) |
| 11 | [VMU Architecture and Customization](#11-vmu-architecture-and-customization) |
| 12 | [Training Recording and Playback](#12-training-recording-and-playback) |
| 13 | [Controller Compatibility and Input Routing](#13-controller-compatibility-and-input-routing) |
| 14 | [RC2 Release Engineering](#14-rc2-release-engineering) |

---

# 01. Engineering Progression

Original widescreen research identified three separate problems affecting Virtual-On on modern displays.

- Horizontal clipping.
- Render-target aspect projection.
- Native game visibility calculations.

Correcting projection alone expanded visible gameplay space, but some objects remained missing outside original 4:3 boundaries.

Understanding why required investigating how NAOMI game logic determined which objects entered rendering.

### Beyond 4:3

Traditional widescreen adjustments can change projection without changing how a game determines visibility.

An object may fall within an expanded viewport while original game logic still considers it outside visible boundaries.

Rendering cannot display geometry absent from submitted scene data.

PROJECT OT research addressed each stage independently.

| Area | Problem | Engineering approach |
|---|---|---|
| Horizontal clipping | Geometry restricted to original viewport | Correct clipping behavior |
| Projection | Incorrect proportions across display configurations | Account for actual render-target aspect |
| Visibility | Objects missing outside original viewing area | Investigate and expand applicable visibility calculations |
| Presentation | Incorrect scaling or positioning | Maintain viewport-relative presentation |

Preserving original vertical field of view remained important throughout Hor+ development.

Extending horizontal visibility should reveal additional arena space while retaining familiar character proportions and camera behavior.

### Runtime and Experience Architecture

PROJECT OT separates native Runtime responsibilities from player-facing functionality.

```mermaid
flowchart TD
    A["PROJECT OT<br/>Experience"] --> B["Controllers and Input"]
    A --> C["Display and Graphics"]
    A --> D["Training and Command Guide"]
    A --> E["Network and Sessions"]
    A --> F["Audio and VMU"]

    B --> G["Flycast Lean VOOT"]
    C --> G
    D --> G
    E --> G
    F --> G

    G --> H["SH-4"]
    G --> I["PowerVR"]
    G --> J["AICA"]
    G --> K["JVS and Cabinet Link"]

    H --> L["Original NAOMI<br/>Virtual-On 5.66"]
    I --> L
    J --> L
    K --> L
```

This separation allows individual features to evolve without introducing unnecessary dependencies across unrelated systems.

| Engineering principle | Objective |
|---|---|
| Arcade authenticity | Preserve original mechanics and simulation |
| Competitive responsiveness | Minimize avoidable input and presentation delays |
| Runtime efficiency | Reduce unnecessary CPU and GPU workloads |
| Frame consistency | Maintain stable gameplay and frame delivery |
| Modular architecture | Develop individual systems independently |
| Hardware accessibility | Accommodate modest and enthusiast PC configurations |

Original simulation speed remains a fundamental requirement.

Faster host execution provides additional performance headroom. Guest gameplay must continue operating at intended arcade timing.

[Flycast Lean VOOT engineering documentation](https://github.com/hyp36rmax/flycast-lean-voot/blob/main/docs/ENGINEERING.md)

---

# 02. Runtime Efficiency

Running one NAOMI cabinet places different demands on a PC compared with running two linked cabinets simultaneously.

Local VS introduces two independent SH-4 workloads, rendering pipelines, audio streams, controller assignments and cabinet communication.

Optimizations considered relatively minor during Solo gameplay can become considerably more valuable under linked operation.

## Identifying avoidable work

![Historical component studies](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/01-components.png)

Early profiling isolated several areas consuming unnecessary host resources.

| Subsystem | Investigation |
|---|---|
| SH-4 | Repeated compiled-code lookup |
| PowerVR | Tile Accelerator parsing |
| Texture processing | Repeated palette calculations |
| DX11 | Redundant rendering state changes |
| Transparency | Translucent geometry sorting |
| DXGI | Presentation buffering |
| Cabinet Link | Excessive active waiting |

### Historical engineering measurements

| Study | Measurement | Before | After | Reduction |
|---|---|---:|---:|---:|
| R&D-03D | TA parser | 854.255 µs | 788.963 µs | **7.64%** |
| R&D-03E | SH-4 execution | 18,121,266 cycles | 16,789,886 cycles | **7.35%** |
| R&D-04A | SLAVE link active cycles | 11,144,486 | 67,436 | **99.39%** |

Each measurement represents an individual study.

TA parser and SH-4 research used matched saved Solo combat. Cabinet communication research used linked gameplay.

These percentages cannot be added together to calculate overall Runtime improvement.

## SH-4 execution

SH-4 recompilation translates original game instructions into executable host code.

Repeatedly locating compiled instruction blocks introduces additional CPU work.

Earlier investigation identified an opportunity to simplify lookup during MMU-disabled execution while retaining existing handling for MMU-enabled operation.

Matched combat measurements demonstrated a 7.35% reduction in sampled execution cycles.

Subsequent experiments involving floating-point operations and instruction handling produced mixed results. Candidates introducing insufficient benefit or compatibility concerns were reverted.

## PowerVR and DX11

Rendering research extended across command processing, texture conversion, transparency and presentation.

| Historical component study | Measured reduction |
|---|---:|
| Translucent sorting | 16.0% |
| Palette texture conversion | 11.9% |
| DXGI presentation latency | 7.9% |
| TA parsing | 7.64% |
| DX11 state management overhead | 5.8% |

Some results represent experimental implementations.

For example, R&D-06A demonstrated reduced palette conversion work during isolated testing. Its measured implementation remains historical and contributes no claimed improvement to current consolidated Runtime source.

## Cabinet communication

One of our largest component-level improvements came from investigating SLAVE cabinet behavior.

While waiting for communication, repeated polling consumed considerable CPU resources.

Waiting for incoming data within an existing communication deadline provided an opportunity to reduce unnecessary processing.

| SLAVE cabinet measurement | Active cycles per sample |
|---|---:|
| Previous implementation | 11,144,486 |
| Revised implementation | 67,436 |
| Reduction | **99.39%** |

This measurement applies specifically to sampled communication waiting.

Overall cabinet CPU utilization includes SH-4 execution, rendering, audio and additional responsibilities.

## Lessons from rejected experiments

Several approaches were investigated and subsequently rejected.

| Experiment | Outcome |
|---|---|
| Palette row-pointer optimization | Historical study |
| Load-result handoff | Reverted |
| Floating-point execution changes | Reverted or rejected |
| FTRV optimization | Reverted or rejected |
| Local PAL8 unpacking | Reverted or rejected |

Preserving unsuccessful research helps avoid repeating experiments and provides context for future development.

[Detailed performance evidence](https://github.com/hyp36rmax/flycast-lean-voot/blob/main/docs/performance/PERFORMANCE.md)

---

# 03. Input Acquisition and 1000 Hz Polling

Virtual-On requires simultaneous directional inputs, independent weapon operation and precise timing.

A player can change direction, initiate a dash, rotate, fire and transition into another action within a very short period.

Understanding responsiveness requires examining each stage between physical input and visible gameplay.

## Input delivery

```mermaid
flowchart TD
    A["Physical Controller"] --> B["USB or Wireless Report"]
    B --> C["Host Input Acquisition"]
    C --> D["Player Ownership and Routing"]
    D --> E["Native JVS Input"]
    E --> F["SH-4 Game Execution"]
    F --> G["PowerVR Rendering"]
    G --> H["Frame Presentation"]
    H --> I["Display Output"]
```

Improving one stage can reduce unnecessary waiting. Every subsequent stage still contributes to overall responsiveness.

## Controller acquisition study

Earlier sampled controller acquisition operated considerably below our gameplay target.

| Measurement | Earlier implementation | Optimized implementation |
|---|---:|---:|
| Effective polling frequency | 33.54 Hz | **996.72 Hz** |
| Poll interval P95 | 31.57 ms | **1.29 ms** |
| Acquisition-to-delivery P95 | 0.433 ms | **0.059 ms** |

### Measured improvements

![Earlier and optimized polling](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/02-polling.png)

| Metric | Improvement |
|---|---:|
| Effective polling frequency | 29.7× |
| P95 poll interval | 95.9% reduction |
| Acquisition-to-delivery P95 | 86.4% reduction |

A separate extended measurement recorded:

| Measurement | Result |
|---|---:|
| Total polls | 63,151 |
| Effective polling frequency | 984.84 Hz |
| Poll interval P95 | 1.466 ms |
| Poll interval P99 | 1.667 ms |

## Why 1000 Hz?

A 60 Hz gameplay frame spans approximately 16.67 milliseconds.

| Polling frequency | Nominal interval | Acquisition opportunities per gameplay frame |
|---|---:|---:|
| 60 Hz | 16.67 ms | 1 |
| 125 Hz | 8 ms | 2.08 |
| 250 Hz | 4 ms | 4.17 |
| 500 Hz | 2 ms | 8.33 |
| 1000 Hz | 1 ms | 16.67 |

Increasing acquisition frequency provides more opportunities to receive an updated controller state before native game sampling.

Actual results depend on controller hardware, USB reporting rates, wireless communication and Windows scheduling.

A 1000 Hz host polling target does not guarantee one millisecond of physical input latency.

## Separating gameplay from menu processing

Controller configuration introduces responsibilities unnecessary during active gameplay.

- Device identification.
- Controller assignment.
- Profile selection.
- Mapping configuration.
- Menu presentation.
- Connection status.

Rebuilding menu information during every gameplay poll creates avoidable overhead.

RC2 separates menu-facing updates from high-frequency gameplay acquisition while retaining immediate handling of controller ownership changes.

---

# 04. Flycast 2.7 vs. Flycast Lean VOOT

Performance comparisons needed to answer a particularly important question.

**How quickly does each player's input register during actual combat?**

Startup time, menu navigation and loading behavior were excluded from active combat measurements.

Local VS provided our primary comparative workload.

**Engineering responsibilities**

Flycast Lean VOOT handles NAOMI execution, rendering, presentation and native cabinet communication. PROJECT OT Experience handles controller acquisition, player ownership, input routing and session coordination.

Individual Runtime studies measure specific engineering changes. Local VS input delivery and overall resource measurements reflect integrated configurations.

## Benchmark configuration

| Component | Configuration |
|---|---|
| CPU | AMD Ryzen 9 5950X |
| GPU | NVIDIA GeForce RTX 3090 |
| Display | 240 Hz |
| Renderer | DirectX 11 |
| Internal rendering height | 1080 pixels |
| Game | Virtual-On: Oratorio Tangram 5.66 |
| Match | Temjin vs. Raiden |
| Environment | Stage 6 |
| Workload | Two linked cabinets |
| Measurement period | Active combat |

## Published RC2 performance comparison

![PROJECT OT RC2 combat performance](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/project-ot-local-vs-performance-comparison-320.png)

| Measurement | Flycast 2.7 | Flycast Lean VOOT | Improvement |
|---|---:|---:|---:|
| P1 median software input | 10.70 ms | 8.25 ms | 22.9% |
| P2 median software input | 10.47 ms | 8.52 ms | 18.6% |
| Average of player medians | 10.59 ms | 8.39 ms | **21%** |
| Inputs exceeding 16.67 ms | 23.0% | 11.8% | **49%** |
| Renderer frame interval P95 | 28.55 ms | 19.20 ms | **33%** |

### Inputs exceeding one gameplay frame

A 60 Hz game has approximately 16.67 milliseconds between simulation frames.

Individual inputs taking longer than this interval deserve attention alongside typical input delivery measurements.

| Runtime | Samples exceeding 16.67 ms | Percentage |
|---|---:|---:|
| Flycast 2.7 | 38 / 165 | 23.0% |
| Flycast Lean VOOT | 18 / 153 | 11.8% |

Measurements demonstrated a 49% relative reduction in sampled inputs exceeding one gameplay frame.

## Historical SYNC18 comparison

Earlier matched development measurements provide additional context.

### Software input delivery

| Measurement | Flycast 2.7 | Lean VOOT | Reduction |
|---|---:|---:|---:|
| P1 median | 10.70 ms | 8.25 ms | 22.9% |
| P2 median | 10.47 ms | 8.52 ms | 18.6% |
| P1 P95 | 26.70 ms | 21.67 ms | 18.8% |
| P2 P95 | 22.56 ms | 20.65 ms | 8.5% |

### Frame delivery and presentation

| Measurement | Flycast 2.7 | Lean VOOT | Reduction |
|---|---:|---:|---:|
| P1 frame interval P95 | 28.53 ms | 20.28 ms | 28.9% |
| P2 frame interval P95 | 28.57 ms | 24.52 ms | 14.2% |
| P1 next-Present proxy P95 | 41.07 ms | 35.78 ms | 12.9% |
| P2 next-Present proxy P95 | 39.26 ms | 35.03 ms | 10.8% |

The published 33% renderer improvement came from a separate study.

| Renderer study | Flycast 2.7 | Lean VOOT |
|---|---:|---:|
| P1 frame interval P95 | 28.52 ms | 19.27 ms |
| P2 frame interval P95 | 28.57 ms | 19.13 ms |

## Host resource utilization

Responsiveness improvements introduced tradeoffs worth documenting.

| Resource | Flycast 2.7 | Lean VOOT | Change |
|---|---:|---:|---:|
| GPU utilization | 36.71% | 33.31% | −3.40 percentage points |
| CPU utilization | 3.06% | 5.41% | +2.35 percentage points |
| Memory | 806 MiB | 862 MiB | +56 MiB |

Lower GPU utilization accompanied improved delivery measurements. CPU utilization and memory consumption increased during this comparison.

Higher-frequency controller acquisition and additional host functionality remain areas for further optimization.

## Understanding measurement limitations

Published comparisons used short pre-RC2 development captures covering 11 seconds of combat per run.

Input measurements used one run per build. Renderer measurements compared one Flycast 2.7 run against two pooled Lean runs.

Synthetic inputs entered through different acquisition paths. Instrumented Flycast 2.7 received inputs at JVS read, while Lean received inputs through its controller worker.

These differences limit direct comparison.

Software timestamps provide insight into input delivery and presentation behavior. Physical controller response, display scanout and pixel response require separate external measurements.

[Published RC2 benchmark methodology](https://github.com/hyp36rmax/project-ot/blob/main/RELEASE-NOTES.md#what-changed-during-combat)

---

# 05. Frame Pacing and Cabinet Synchronization

A stable FPS counter provides limited information about frame consistency.

Two systems can report approximately 60 FPS while delivering individual frames at noticeably different intervals.

## Discovering delayed frame presentation

![Illustrative frame queue](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/03-presentation.png)

During development, investigation extended beyond game execution into what happened after rendering completed.

A completed frame can remain queued before reaching a display.

Additional buffering may provide smoother delivery under some workloads while introducing unnecessary presentation delay under others.

Reducing avoidable queue depth became an important part of competitive responsiveness research.

## Two independent cabinets

```mermaid
flowchart LR
    subgraph P1["Player 1"]
        A["Input and JVS"] --> B["SH-4"]
        B --> C["Rendering and Audio"]
    end

    subgraph P2["Player 2"]
        D["Input and JVS"] --> E["SH-4"]
        E --> F["Rendering and Audio"]
    end

    B <--> G["Native Cabinet Link"]
    G <--> E
```

Each cabinet maintains independent responsibilities while exchanging native communication data.

A slow cabinet can affect its linked partner. Reducing unnecessary waiting and maintaining consistent execution on both sides became particularly important.

## SYNC25 engineering measurements

| Measurement | P1 | P2 |
|---|---:|---:|
| Software input delivery P95 | 19.69 ms | 19.21 ms |
| Press P95 | 23.20 ms | 17.90 ms |
| Release P95 | 19.01 ms | 19.31 ms |
| Frame interval P95 | 20.82 ms | 20.83 ms |
| Next-Present proxy P95 | 30.18 ms | 28.89 ms |
| Sustained FPS | 59.89 | 59.88 |

No audio underruns or missed audio events were observed during sampling.

### Adjacent development comparison

| Measurement | SYNC24 | SYNC25 | Reduction |
|---|---:|---:|---:|
| Process CPU, core equivalents | 1.165 | 1.128 | 3.2% |
| Render-thread CPU, core equivalents | 0.199 | 0.185 | 7.0% |
| Memory | 864.95 MiB | 861.71 MiB | 0.4% |
| P1/P2 input gap P95 | 17.88 ms | 14.38 ms | 19.6% |

P1 press P95 increased by 2.71 ms between adjacent candidates.

Tracking both improvements and regressions remains important when evaluating responsiveness.

## Evaluating synchronization during combat

Matching cabinet frame counters at every observation point provides limited information when sampling independent processes.

Separate capture timestamps, host scheduling and initialization can introduce differences between observed frame counters.

Active combat provides more meaningful comparisons.

| Observation | Purpose |
|---|---|
| Player health | Confirm consistent damage |
| Player movement | Compare position and direction |
| Weapon interactions | Confirm corresponding gameplay outcomes |
| Stage identity | Verify matching environments |
| Round progression | Verify consistent match transitions |
| Rematches | Confirm continued session integrity |
| Audio continuity | Identify execution or scheduling interruptions |

Historical automation observed small frame-count differences between independently sampled cabinets. Those observations alone cannot establish a gameplay synchronization regression.

Competitive qualification focuses on actual gameplay behavior.

---

# 06. Training Mode and Frame Data Research

Virtual-On introduces an interesting challenge for frame data research.

Traditional fighting games often describe individual attacks through Startup, Active and Recovery.

Virtual-On adds three-dimensional movement, projectiles, independent weapon gauges, directional attacks, transformations and complex cancellation behavior.

Applying familiar frame data terminology required understanding how individual actions behave during native gameplay.

## Shared action recognition

```mermaid
flowchart TD
    A["Native Gameplay"] --> B["Input and Movement"]
    A --> C["Animation and Action State"]
    A --> D["Weapon and Projectile Events"]
    A --> E["Action Availability"]

    B --> F["Shared VR Recognition"]
    C --> F
    D --> F
    E --> F

    F --> G["Input History"]
    F --> H["Frame Meter"]
    F --> I["Frame Data"]
    F --> J["Cancel Meter"]
    F --> K["Input Rhythm"]
```

Developing an individual implementation for every attack would introduce considerable maintenance overhead.

Shared recognition provides consistent handling across common actions while supporting individual VR behavior.

## Recognizing actions

| Move category | Recognition context |
|---|---|
| Standing attacks | Weapon selection and native action state |
| Crouching attacks | Posture and weapon state |
| Ground dash attacks | Movement direction and dash state |
| Aerial attacks | Jump and airborne state |
| Close combat | Proximity and action state |
| Special attacks | VR-specific sequences |
| Transformations | Native transformation and animation state |
| Advanced cancels | Action transitions and eligibility windows |

Temjin's Blue Slider and Cypher's flight transformation require additional context beyond conventional weapon input recognition.

## Establishing frame timing

Existing community research provided a valuable foundation.

| Reference | Contribution |
|---|---|
| Porcupine | Frame timing research and established measurements |
| Mizuumi | Move descriptions, command references and techniques |
| Native gameplay observation | Action timing, transitions and individual behavior |
| PROJECT OT Training | Real-time presentation and practice tools |

One of our most important engineering discoveries involved separating observable Runtime events from gameplay timing.

Projectile creation alone cannot establish an entire active period.

Repeated firing intervals describe weapon behavior. Recovery requires understanding when normal action availability returns. Cancel eligibility requires identifying valid transitions into another action.

### Player-facing terminology

| Measurement | Meaning |
|---|---|
| Startup | Frames before an attack becomes effective |
| Active | Frames during applicable offensive activity |
| Recovery | Frames before normal action availability returns |
| Cancel Window | Frames permitting a qualifying transition |
| Input Rhythm | Timing between successive inputs |

## Frame Meter

![Frame Meter: RC2 Walking RW](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/04-frame-meter.png)

RC2 presents familiar color-coded action phases.

| Color | Phase |
|---|---|
| 🟦 Steel Blue | Startup |
| 🟧 Amber Orange | Active |
| 🟪 Mauve Purple | Recovery |
| 🟩 Green | Cancel eligibility |

Cancel eligibility appears in a separate lane beneath attack phases.

Frame Range adjustments allow players to inspect shorter or longer periods of gameplay.

Compact Frame Data provides immediate access to Startup, Active and Recovery. Frame Meter visualizes timing alongside applicable cancellation opportunities.

![RC2 Training Data configuration](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/rc2-training-data-configuration-375.png)

## Recovery and cancellation research

Development included targeted investigation into attacks with incomplete timing information or discrepancies between existing references and observed behavior.

Apharmd B, Apharmd S, Angelan and Raiden provided particularly useful cases during recovery research.

Walking Center Weapon attacks also highlighted differences between weapon activation, continued firing and opportunities to transition into another action.

Rather than applying a universal frame adjustment, individual discrepancies required comparison against native observations.

Shared corrections could then benefit equivalent actions across multiple Virtuaroids.

Individual measurements retain their original evidence and limitations.

## Input Rhythm

Input Rhythm adds another dimension to Training Mode.

An input sequence can contain all required commands while still failing because of incorrect execution timing.

Observing spacing between directional changes, weapon presses and releases provides useful feedback during advanced techniques.

Raiden's weapon transitions presented one particularly demanding timing challenge.

## Independent two-player Training

![Independent two-player Training meters](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/independent-two-player-training-meters-376.jpg)

Each cabinet maintains independent player observations.

- Input History.
- Frame Meter.
- Frame Data.
- Cancel Meter.
- Input Rhythm.
- Recording and playback ownership.

Training overlays become available during active gameplay. Pausing hides gameplay overlays, while F4 cycles through available views and Off.

Training-specific low-energy warning suppression remains separate from standard gameplay.

### Command Guide integration

Command Guide connects individual inputs with practical gameplay information.

| Category | Content |
|---|---|
| Basic Moves | Shared controls and movement |
| VR Moves | Character-specific attacks and cancels |
| Advanced Techniques | Shared execution techniques |
| Glossary | Directional inputs, weapon notation and frame terminology |

Documented techniques and live observations serve complementary purposes.

**Observe native gameplay. Understand mechanics. Provide useful information without inventing precision.**

[Training and Command Guide](https://github.com/hyp36rmax/project-ot/blob/main/docs/training-and-arenas.md)

---

# 07. Local VS and LAN VS Architecture

Original NAOMI Virtual-On competition relies on communication between independent arcade cabinets.

Preserving that relationship became central to PROJECT OT multiplayer development.

## Local VS

Local VS operates two independent cabinets on one PC.

Each cabinet maintains individual execution, rendering, controller ownership and VMU assignments.

### Single-display configurations

| Display | Stacked | Side by Side |
|---|---|---|
| 4:3 | Fixed | — |
| 16:9 | Hor+ | Vert+ |
| 21:9 | Hor+ | Vert+ |
| 32:9 | — | Two independent 16:9 views |

**Stacked Hor+** expands horizontal visibility across each player's viewport.

**Side by Side Vert+** accommodates narrower viewports by expanding vertical visibility.

![RC2 Side by Side Vert+ Local VS](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/rc2-side-by-side-vert-local-vs-368.jpg)

### Dual Display VS

![Dual Display: Raiden](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-layouts-322.png)

![Dual Display: Temjin](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-layouts-323.png)

Dedicated displays provide each player with an independent gameplay presentation.

This configuration closely follows a traditional linked arcade installation while retaining a single host PC.

Arcade Cabinet Mode extends this arrangement through persistent cabinet operation, reduced menu interaction and operator-controlled access.

## LAN VS

LAN VS distributes cabinet operation across independent PCs.

```mermaid
flowchart TD
    A["LAN VS"] --> B["Match Board"]
    A --> C["Direct Connect"]
    B --> D["Station Discovery"]
    D --> E["Challenge and Accept"]
    E --> F["Ready Confirmation"]
    C --> F
    F --> G["Compatibility and Session Checks"]
    G --> H["Native Cabinet Initialization"]
    H --> I["VR and Stage Selection"]
    I --> J["Linked Combat"]
```

![PROJECT OT populated Match Board](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/match-board-331.png)

## Network initialization research

Successfully discovering an opponent and exchanging packets does not guarantee successful native cabinet initialization.

Several independent systems must complete their responsibilities before gameplay begins.

| Observed behavior | Investigation |
|---|---|
| Waiting for opponent | Session readiness and communication |
| Network Check stalls | Native cabinet initialization |
| Network identification errors | Link configuration and station behavior |
| Wired and wireless differences | Adapter configuration and network conditions |
| Missing gameplay controls | Controller ownership and input routing |
| Incorrect aspect ratio | Per-station display configuration |
| Linked slowdown | Communication waits and synchronization |

Physical testing across separate PCs complemented automated two-cabinet sessions.

Wired Ethernet remains recommended for competitive play. Wi-Fi remains supported. Connection quality depends on network hardware, adapter drivers and wireless conditions.

## Independent station configuration

| Setting | Local VS | LAN VS |
|---|---|---|
| Player identity | P1 and P2 | Local P1 per station |
| Controller assignment | Independent | Station-owned |
| VMU | Separate P1/P2 | Local P1 per station |
| Display | Shared or dual | Independent |
| Aspect ratio | Layout-dependent | Independent |
| Network Ping | Unavailable | Supported |

LAN VS allows individual aspect-ratio adjustments during combat through F6.

Matching game and Runtime configurations remain important for compatibility. Players can retain individual presentation preferences.

## Player Name and Network Ping

![Player Identity](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/player-identity-371.png)

Player identity and network station identity serve different purposes.

Station names identify available machines during discovery. Player names identify participants during combat.

RC2 introduces optional player-name and network-latency overlays.

| Widget | Behavior |
|---|---|
| Player Name | Upper-left of each applicable viewport |
| Network Ping | Upper-right during LAN combat |
| Display/FPS | Independent diagnostic information |
| VMU | Individual card information and emblems |

Player names use 24 px typography at standard scale.

Network Ping displays valid round-trip measurements in milliseconds. Local VS never displays artificial network latency.

[Local VS](https://github.com/hyp36rmax/project-ot/blob/main/docs/local-vs.md) · [LAN VS](https://github.com/hyp36rmax/project-ot/blob/main/docs/lan-vs.md) · [Display configurations](https://github.com/hyp36rmax/project-ot/blob/main/docs/display.md)

---

# 08. Secret Arena Discovery and Implementation

Original NAOMI game data contains environments beyond conventional arcade stage selection.

Accessing these environments introduced several engineering challenges involving stage identity, geometry, collision, environmental resources and linked cabinet synchronization.

## Native stage identification

| Arena | Native identity | Development approach |
|---|---|---|
| Distorted Shrine | 10 | Expanded native encounter access |
| Tangram Zero Orbit | 20 | Standard VR combat in boss-associated environment |
| Space Carrier | 16 | Interpretation of incomplete native data |
| Training Grid | 8, logical 22 | Guidance environment integration and collision corrections |
| Tangram Core | 21 | Historical research only |

Tangram Core remains outside RC2's four playable secret arena additions.

## Distorted Shrine

Development focused primarily on exposing an existing environment through accessible selection commands while maintaining linked stage agreement.

## Tangram Zero Orbit

Tangram Zero Orbit introduced free-floating combat.

Conventional ground collision qualification provided little useful information in an environment without ground or arena obstacles.

Movement reversals and corresponding player state became more meaningful synchronization measurements.

Eight sampled movement reversals completed successfully during automated linked comparisons.

## Space Carrier

Space Carrier involved investigating incomplete environmental resources and evaluating how available components could support an orbital interpretation.

Research included:

- Native environment resource identification.
- Planet and starfield presentation.
- Directional illumination.
- Carrier movement.
- Propulsion effects.
- Stage naming and selection.

RC2 prepares required arena resources locally using compatible game data supplied by players.

## Training Grid

Training Grid required separate investigation into three systems.

| System | Responsibility |
|---|---|
| Visual geometry | Visible buildings and floor |
| VR collision | Player movement restrictions |
| Projectile collision | Weapon interaction with obstacles |

Early experiments expanded visible floor geometry to accommodate existing world boundaries.

Subsequent development restored smaller floor proportions and corrected applicable boundaries.

Linked engineering comparisons confirmed matching scene resources, original floor scale and boundary half-extents of 296 × 300.

All 25 sampled stationary positions matched during recorded automated comparisons.

## Linked arena validation

| Arena | Master stage ID | Slave stage ID | Automated outcome |
|---|---:|---:|---|
| Distorted Shrine | 10 | 10 | Match |
| Tangram Zero Orbit | 20 | 20 | Free-floating movement matched |
| Space Carrier | 16 | 16 | Match |
| Training Grid | 22 | 22 | Matching collision geometry |

Across 265 paired gameplay frames, no health discrepancies were observed.

All four automated sessions completed cleanly.

General physical LAN gameplay received separate validation across independent PCs.

## Hidden Virtuaroids

Character availability introduced another consideration for linked gameplay.

AJIM originally included calendar-dependent availability. PROJECT OT provides optional expanded access through hidden-character settings.

Prototype Temjin and Prototype Raiden retain their respective selection combinations.

RC2 extends applicable hidden-character access into LAN VS. Both stations should enable matching settings.

[Secret arena and character selection](https://github.com/hyp36rmax/project-ot#secret-virtuaroids)

*Companion publication: Secret Arena Research V1.1.*

---

# 09. Hardware Requirements and Performance Headroom

Supporting modern enthusiast hardware provides opportunities for higher rendering resolutions and multiple independent displays.

Performance on modest systems remains equally important.

## Development hardware

| Platform | Engineering role |
|---|---|
| Ryzen 9 5950X / RTX 3090 | Comparative performance research |
| Ryzen 5 2400G APU | Historical lower-end hardware reference |
| Steam Deck | Portable efficiency target |
| Original NAOMI hardware | Arcade gameplay and future latency reference |

Historical hardware results remain specific to tested configurations.

Minimum RC2 hardware requirements and Steam Deck support require dedicated qualification before establishing formal compatibility claims.

## Internal rendering workload

| Resolution | Dimensions | Solo pixels | Local VS combined | Relative workload per cabinet |
|---|---|---:|---:|---:|
| 480p | 854 × 480 | 0.410 MP | 0.820 MP | 0.20× |
| 720p | 1280 × 720 | 0.922 MP | 1.843 MP | 0.44× |
| 1080p | 1920 × 1080 | 2.074 MP | 4.147 MP | 1.00× |
| 1440p | 2560 × 1440 | 3.686 MP | 7.373 MP | 1.78× |
| 2160p | 3840 × 2160 | 8.294 MP | 16.589 MP | 4.00× |

Two independent 4K gameplay views require processing approximately 16.59 million internal pixels per frame before accounting for additional rendering operations.

Pixel counts illustrate potential rendering workloads. Actual performance depends on geometry, transparency, texture processing, CPU execution, synchronization and GPU architecture.

## Continued optimization opportunities

| Subsystem | Engineering opportunity |
|---|---|
| SH-4 | Dispatch and host execution overhead |
| PowerVR | Texture processing and draw efficiency |
| DX11 | State management and presentation buffering |
| Controller engine | Allocation and input delivery |
| Cabinet communication | Synchronization waits |
| Training | Diagnostic and overlay processing |
| Audio | Stable playback with minimal buffering |

Performance improvements should benefit standard gameplay before expanding additional diagnostic workloads.

Local VS remains a particularly useful optimization environment because it exercises two complete cabinets simultaneously.

---

# 10. Engineering Direction Beyond RC2

**NAOMI-accurate responsiveness remains a core design principle.**

Higher polling frequency, lower software delivery delays and more consistent frame presentation provide value when original game speed, input behavior and cabinet synchronization remain intact.

| Milestone | Engineering focus |
|---|---|
| RC1 | Dedicated NAOMI Runtime, Hor+, Twin-Sticks and linked gameplay |
| RC2 | Competitive responsiveness, Training, hidden arenas, multiplayer and accessibility |
| Beyond RC2 | Hardware comparisons, efficiency and expanded gameplay research |

## Original NAOMI comparisons

Access to original arcade hardware provides an opportunity to investigate behavior beyond software timestamps.

Future comparisons may include:

- Physical input-to-display latency.
- JVS input sampling.
- Original gameplay timing.
- Frame delivery consistency.
- Linked cabinet behavior.
- Audio timing.
- Rendering and visibility differences.

Controlled hardware measurements would provide additional context for evaluating Runtime accuracy.

## Asset and model research

Native resource investigation may expand toward:

- Scene inspection.
- Model visualization.
- Animation analysis.
- Texture and material investigation.
- Environment resource identification.
- Native resource cataloging.

Research remains focused on understanding original game behavior and supporting preservation.

---

# 11. VMU Architecture and Customization

VMU support introduces persistent player information beyond individual matches.

Customized Virtuaroids, colors and emblems provide a connection between original Dreamcast ownership and modern PROJECT OT gameplay.

## Supported save formats

| Format | Application |
|---|---|
| BIN | Complete VMU card image |
| VMU | Complete VMU card image |
| VMI | Individual save information |
| VMS | Individual save data |

Individual VMI/VMS imports require matching files.

Automatic backups help preserve existing save data during management operations.

## Player ownership

```mermaid
flowchart TD
    A["VMU Management"] --> B["Player 1 VMU"]
    A --> C["Player 2 VMU"]

    B --> D["Solo"]
    B --> E["CPU Training"]
    B --> F["Local VS · P1"]
    B --> G["2P Training · P1"]
    B --> H["LAN VS · Local Station"]

    C --> I["Local VS · P2"]
    C --> J["2P Training · P2"]
```

VMU assignments follow player identity independently of physical controller configuration.

## Native cabinet initialization

Individual cabinet profiles require compatible initialization for native VMU operation.

Earlier development relied on separate cabinet configuration files. Consolidating initialization reduced dependency on preconfigured installation data.

RC2 enables native VMU support for newly prepared cabinet profiles. Older LAN configurations can use temporary session copies while preserving original operator settings.

## LAN VS ownership

Cabinet communication roles must remain independent of persistent player ownership.

| Station | Cabinet role | VMU |
|---|---|---|
| Station A | Master | Station A P1 |
| Station B | Slave | Station B P1 |
| Station A | Slave | Station A P1 |
| Station B | Master | Station B P1 |

Changing cabinet roles should never transfer save ownership between stations.

Same-PC linked automation exercised independent custom saves, cabinet role reversal, round progression and rematch behavior.

## VMU presentation

![Custom VMU emblems in two-player Training](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/independent-vmu-emblems-during-two-player-training-378.png)

Independent VMU overlays provide access to card information and custom emblems.

RC2 uses consistent rounded borders, background alignment and viewport positioning shared with other gameplay overlays.

[VMU configuration and player identity](https://github.com/hyp36rmax/project-ot/blob/main/docs/multiplayer.md)

---

# 12. Training Recording and Playback

Recording and playback introduces a different challenge from conventional video capture.

Reproducing a gameplay interaction requires preserving individual input states and timing while allowing original game logic to process those inputs.

## Recording ownership

Two-player Training operates across linked cabinets with independent controller assignments.

Recording must retain several pieces of information.

- Selected player.
- Directional state.
- Weapon inputs.
- Turbo modifiers.
- Button presses and releases.
- Simultaneous actions.
- Gameplay timing.

One player's recorded sequence must remain independent of another player's live input.

## Recording workflow

```mermaid
flowchart TD
    A["Live Gameplay"] --> B["Select Recording Slot"]
    B --> C["Choose P1 or P2"]
    C --> D["Record Input Sequence"]
    D --> E["Stop Recording"]
    E --> F["Stored Training Take"]

    F --> G["Once"]
    F --> H["Loop"]
    F --> I["Random"]

    G --> J["Playback"]
    H --> J
    I --> J

    J --> K["Restore Live Control"]
    K --> A
```

## Six shared recording slots

![Recording and playback setup](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/engineering/recording-and-playback-setup-350.png)

| Playback mode | Behavior |
|---|---|
| Once | Execute a single recorded take |
| Loop | Repeat selected recording |
| Random | Select eligible recordings from one player |

Random playback supports reaction practice against multiple recorded responses.

The opposing player's controller remains available during playback.

Recordings remain temporary. Round resets or leaving Training can clear stored takes.

## Linked Training corrections

Final RC2 development addressed several issues exposed during two-player Training.

| Observation | RC2 correction |
|---|---|
| Simultaneous Start inputs | Improved linked Training initialization |
| Recording interrupted during menu transition | Retain recording when gameplay resumes |
| Additional native stage behavior | Expanded Training recognition |
| Independent player interaction | Preserve recording and playback ownership |

Accurate playback depends on maintaining gameplay-relative timing and consistent player routing.

A recorded input sequence may produce different results when starting positions, weapon gauges or gameplay conditions differ. Input playback alone does not restore complete game state.

---

# 13. Controller Compatibility and Input Routing

Twin-Stick hardware defines much of Virtual-On's original experience.

Supporting multiple controller generations requires understanding how individual devices expose directional inputs, weapons, turbo buttons and auxiliary controls.

## Controller ownership

PROJECT OT separates physical device identification from gameplay ownership.

```mermaid
flowchart TD
    A["Physical Controller"] --> B["Device Identification"]
    B --> C["Controller Profile"]
    C --> D["Player Assignment"]
    D --> E["Player 1"]
    D --> F["Player 2"]
    E --> G["Cabinet 1 Input"]
    F --> H["Cabinet 2 Input"]
```

Holding Start allows a connected controller to claim a player position.

Independent ownership remains particularly important when two identical controllers connect simultaneously.

## Original SEGA controllers

RC2 expands dedicated Reflex Adapt profiles alongside existing Raphnet support.

| Hardware | Reflex Adapt | Raphnet |
|---|---|---|
| Saturn Twin-Stick | Dedicated | Dedicated |
| Dreamcast Twin-Stick | Dedicated | Dedicated |
| Saturn Control Pad | Dedicated | Shared Saturn profile |
| Saturn 3D Control Pad | Dedicated | Shared Saturn profile |
| Dreamcast Controller | Dedicated | Dedicated |

Different adapters may expose identical physical controllers through different input arrangements.

Dreamcast gamepads provide one example.

| Adapter | Movement | Turning |
|---|---|---|
| Reflex Adapt | D-pad | Analog |
| Raphnet | Analog | D-pad left/right |

Dedicated profiles reduce manual input configuration.

## Modern Twin-Sticks

![Tanita VCD-18-c Twin-Stick, technical line drawing](../assets/journals/engineering/06-twin-stick-illustration.png)

[Hardware reference: Tanita VCD-18-c](https://www.tanita.co.jp/news/2024/0130/9975/)

Physical button placement influenced several controller-specific decisions.

| Controller | Special | Quick Message |
|---|---|---|
| HORI EX | Back or Start | Hold A with left lever |
| TANITA | Square or Start | Hold Select with left lever |

Quick Message operates during applicable introductions.

Custom arcade controllers require additional consideration because some PCBs expose right-lever directions through conventional face buttons.

Universal button assignments can interfere with those configurations. Device-specific handling preserves independent input arrangements.

## Alternative control schemes

Traditional gamepad support prioritizes D-pad movement.

Modern layouts provide analog alternatives, while keyboard support offers another way to experience Virtual-On without dedicated hardware.

Controller configuration includes input testing so players can inspect simultaneous directions and button combinations before entering gameplay.

[Controller compatibility and configuration](https://github.com/hyp36rmax/project-ot/blob/main/docs/controllers.md)

---

# 14. RC2 Release Engineering

Delivering a dependable release requires preserving development history, Runtime source, configuration compatibility and validated binaries.

PROJECT OT maintains separate repositories for different development responsibilities.

## Repository structure

| Repository | Responsibility |
|---|---|
| [PROJECT OT](https://github.com/hyp36rmax/project-ot) | Windows releases, documentation, player guides and development journals |
| [Flycast Lean VOOT](https://github.com/hyp36rmax/flycast-lean-voot) | Native Runtime source, implementation and engineering research |

PROJECT OT's managed Experience development remains separate from published native Runtime source.

## Native Runtime variants

RC2 includes distinct native Runtime builds for Solo/Local operation and LAN operation.

| Variant | Responsibilities |
|---|---|
| Solo / Local | Solo, Local VS and Training |
| LAN | Independent network cabinet operation |

Maintaining individual build receipts provides a record of which native executables correspond to each release.

## Release identification

| Property | Value |
|---|---|
| Release | `v0.8.0-rc.2` |
| Foundation | GOLD03 |
| Final integration | AJIM01 |
| Platform | Windows x64 |
| Candidate | `RC-v0.8.0-rc.2-GOLD03-AJIM01-C7F22D1B595EB561` |

## Preserving validated binaries

Rebuilding native software can produce different executable hashes because of toolchain configuration, build environment, metadata and other compilation inputs.

Matching source, functional behavior and byte-for-byte reproducibility represent separate engineering considerations.

RC2 retained original validated native binaries while preserving corresponding native source and build information.

## Public release packages

| Package | Purpose |
|---|---|
| [ProjectOT-v0.8.0-rc.2-Windows-x64.zip](https://github.com/hyp36rmax/project-ot/releases/tag/v0.8.0-rc.2) | Windows application |
| [Flycast-Lean-VOOT-v0.8.0-rc.2-Source.zip](https://github.com/hyp36rmax/flycast-lean-voot/releases/tag/source-v0.8.0-rc.2) | Corresponding native Runtime source |

Published SHA-256 checksums allow verification of downloaded packages.

[Package verification and native source](https://github.com/hyp36rmax/project-ot/blob/main/docs/packages.md)

## Release qualification

RC2 development combined automated engineering measurements with physical gameplay validation.

| Area | Qualification focus |
|---|---|
| Solo | Native gameplay, controller input and audio |
| Local VS | Independent players and linked combat |
| LAN VS | Station discovery and physical two-PC gameplay |
| Display | Aspect ratios, split layouts and dual displays |
| Controllers | Physical devices and simultaneous ownership |
| Training | Independent overlays, recording and playback |
| VMU | Save recognition and player ownership |
| Secret arenas | Stage loading, movement and collision behavior |
| Packaging | Source correspondence and archive integrity |

Individual engineering studies retain their original scope. Automated measurements, physical gameplay sessions and historical hardware results provide different forms of evidence.

---

# 15. Controller and Performance Update (v0.8.2-rc.2)

## Reducing Experience Host Overhead

During high-intensity Local VS and 2P Training sessions, we investigated additional CPU overhead associated with managing multiple gameplay instances.

We identified repeated display layout requests during combat, even when player viewports remained unchanged.

Experience now avoids redundant requests while continuing to respond to actual display and window geometry changes.

| Measurement | Previous | Updated | Reduction |
|---|---:|---:|---:|
| Local VS redundant layout requests | 1,200 | 0 | 100% |
| 2P Training redundant layout requests | 1,200 | 0 | 100% |
| Local VS Experience host CPU time | 1,109 ms | 578 ms | 48% |
| 2P Training Experience host CPU time | 922 ms | 563 ms | 39% |

*Matched 20-second development measurements at 1080p Borderless. CPU measurements apply specifically to PROJECT OT Experience.*

## Shared Memory Training Telemetry

2P Training manages independent gameplay instances, player inputs, recording, playback and up to ten Training widgets.

Flycast Lean VOOT and PROJECT OT Experience now exchange linked Training telemetry through shared memory, reducing repeated file access and addressing intermittent write failures.

```mermaid
flowchart TD
    A["PROJECT OT Experience"]
    B["P1 Flycast Lean VOOT"]
    C["P2 Flycast Lean VOOT"]
    D["P1 Shared Memory"]
    E["P2 Shared Memory"]
    F["P1 Training Widgets"]
    G["P2 Training Widgets"]

    B --> D
    C --> E
    D --> A
    E --> A
    A --> F
    A --> G
```

*Conceptual telemetry flow.*

## Performance attribution

| Improvement | Engineering ownership |
|---|---|
| Redundant layout elimination | Experience |
| Title video shutdown | Experience |
| Single application presentation | Experience |
| Training telemetry exchange | Flycast Lean VOOT + Experience |
| Controller customization | Experience |

---

# Preserving Virtual-On

PROJECT OT began with an interest in experiencing *Oratorio Tangram 5.66* properly on modern hardware.

Widescreen rendering led to investigations into visibility and scene processing.

Linked cabinets introduced opportunities to improve Runtime efficiency, input delivery and synchronization.

Training Mode opened another area of research into individual Virtuaroids, weapon behavior, movement and execution timing.

Hidden arenas revealed how much remains available to discover within original NAOMI game data.

Each development milestone provided a better understanding of how Virtual-On works.

Original arcade hardware remains our reference. Modern hardware provides opportunities to make that experience more accessible, flexible and useful for players interested in learning, competing and preserving Virtual-On.

**Preserve gameplay. Expand Runtime. Improve player experience.**

— HYP36RMAX

---

[Development Journal](development-history.md) · [Engineering & Technical Journal](technical-journal.md) · [Secret Arena Research](secret-arena-research.md)
