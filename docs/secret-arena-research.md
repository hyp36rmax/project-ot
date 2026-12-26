# PROJECT OT

## Secret Arena Research

### Discovering Hidden Environments in Virtual-On: Oratorio Tangram 5.66

**Revision V1.1 | December 2026 | Release Candidate 2**

[Development Journal](development-history.md) · [Engineering & Technical Journal](technical-journal.md) · [Secret Arena Research](secret-arena-research.md)

Nearly three decades after its original arcade release, *Virtual-On: Oratorio Tangram* continues to reveal interesting discoveries.

What started as an investigation into accessing additional battle environments eventually expanded into native stage architecture, unfinished development resources, environmental rendering, collision behavior and linked cabinet synchronization.

Each discovery presented a different engineering challenge.

One arena already existed in playable form. Another introduced free-floating combat. A third contained surviving development information without a complete environment. Our fourth discovery came from somewhere familiar to anyone who spent time watching an original arcade cabinet.

Attract Mode.

## Four Secret Arenas

| Distorted Shrine | Tangram Zero Orbit |
|:---:|:---:|
| ![AJIM in Distorted Shrine](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/ajim-in-distorted-shrine-319.jpg) | ![Tangram Zero Orbit](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/tangram-zero-orbit-364.jpg) |
| **Space Carrier** | **Training Grid** |
| ![Space Carrier in LAN VS](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/space-carrier-in-lan-vs-254.png) | ![Training Grid](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/training-grid-365.jpg) |

| Arena | Origin | PROJECT OT contribution |
|---|---|---|
| Distorted Shrine | Original hidden encounter | Expanded gameplay access |
| Tangram Zero Orbit | Original Tangram encounter | Ordinary VR combat |
| Space Carrier | Incomplete native stage data | Playable orbital interpretation |
| Training Grid | Original Guidance environment | Battle integration and collision corrections |

Original SEGA NAOMI *Oratorio Tangram 5.66* remains our reference throughout this investigation.

Native discoveries and PROJECT OT-specific interpretations are identified separately.

## Contents

| Chapter | Research |
|---|---|
| 01 | [Original NAOMI Stage Architecture](#01-original-naomi-stage-architecture) |
| 02 | [Distorted Shrine](#02-distorted-shrine) |
| 03 | [Tangram Zero Orbit](#03-tangram-zero-orbit) |
| 04 | [Space Carrier: Discovery and Resource Investigation](#04-space-carrier-discovery-and-resource-investigation) |
| 05 | [Space Carrier: Building an Orbital Environment](#05-space-carrier-building-an-orbital-environment) |
| 06 | [Training Grid: Attract Mode Discovery](#06-training-grid-attract-mode-discovery) |
| 07 | [Training Grid: Collision and Boundary Correction](#07-training-grid-collision-and-boundary-correction) |
| 08 | [Secret Stage Selection and Linked Gameplay](#08-secret-stage-selection-and-linked-gameplay) |

---

# 01. Original NAOMI Stage Architecture

Before introducing additional arenas, understanding how Oratorio Tangram identifies and initializes existing environments became our first priority.

Original game data separates several responsibilities across different execution modules.

| Module | Primary responsibility |
|---|---|
| `GAME` | Original arcade progression and encounters |
| `NETVS` | Linked competitive gameplay |
| `OPEN` | Attract Mode and introductory presentation |

Each module provided a different perspective on how SEGA organized environments, gameplay encounters and presentation.

## Investigating stage data

Early investigation identified several independent data structures.

| Structure | Recorded inventory | Purpose |
|---|---|---|
| Encounter descriptors | 20 records, 104 bytes each | Stage identity and encounter configuration |
| Local VS stage chooser | 16 entries, 20 bytes each | 15 standard arenas and Random |
| Environment table | 22 inspected entries | Environment configuration |
| Stage resource bindings | 21 inspected slots | Scene resource association |
| Linked battle parameters | 52-byte records | VS initialization |

An interesting distinction emerged almost immediately.

A stage name could exist without appearing in character or arena selection. Environmental information could survive without an associated scene resource. An environment could load successfully without supporting a complete competitive match.

Understanding these relationships became essential to identifying playable discoveries.

```mermaid
flowchart TD
    A["GAME<br/>Arcade encounters"] --> D["Native Stage Identity"]
    B["NETVS<br/>Linked gameplay"] --> D
    C["OPEN<br/>Attract Mode"] --> D

    D --> E["Environment Parameters"]
    D --> F["Scene Resources"]
    D --> G["Player Spawn Configuration"]
    D --> H["Mode Initialization"]

    E --> I["Playable Environment"]
    F --> I
    G --> I
    H --> I
```

## Native stage inventory

| Native ID | Arena | Standard VS selection |
|---:|---|:---:|
| 0 | Sanctuary | ✓ |
| 1 | Abandoned Quarry | ✓ |
| 4 | Storage Depot | ✓ |
| 5 | Undersea Plant | ✓ |
| 6 | Ascent Corridor | ✓ |
| 7 | Airport | ✓ |
| 8 | Floating Carrier | ✓ |
| 9 | Sanctuary 2 | ✓ |
| **10** | **Distorted Shrine** | Hidden |
| 12 | Autobahn | ✓ |
| 13 | Waterfront | ✓ |
| 14 | Deathtrap | ✓ |
| 15 | Space Dock | ✓ |
| **16** | **Space Carrier** | Hidden |
| 17 | Space Station | ✓ |
| 18 | Public Port | ✓ |
| 19 | Unholy Cathedral | ✓ |
| **20** | **Tangram** | Hidden |
| **21** | **Tangram Core** | Reserved |

Additional environment slots 2, 3 and 11 remain part of our research inventory. Their existence alone provides insufficient evidence of additional playable arenas.

Select and Continue also appear within original records as non-battle entries.

Training Grid receives a separate PROJECT OT identifier, discussed in Chapter 06.

## Establishing research evidence

Throughout development, discoveries progressed through several levels of investigation.

| Classification | Meaning |
|---|---|
| Identified | Original name or descriptor located |
| Associated | Corresponding environment or scene resources established |
| Initialized | Native environment successfully loaded |
| Playable | Ordinary VR movement, attacks and combat demonstrated |
| Qualified | Relevant collision, linked gameplay and session behavior evaluated |

Simply inserting a stage identifier into a selection menu would have overlooked several of these requirements.

## Research chronology

| Date | Discovery |
|---|---|
| November 22 | Original Shrine, Tangram and Tangram Core descriptors verified |
| November 23 | Stage 20 ordinary VR combat and linked match research |
| November 24 | Guidance and Space Carrier investigation |
| November 24–25 | Stage 16 resource compatibility, environmental behavior and collision |
| December | Orbital refinements, Training Grid corrections and multiplayer integration |
| December 25 | RC2 public release |

Original game and firmware archives remained unchanged throughout development.

---

# 02. Distorted Shrine

![Prototype Temjin at Distorted Shrine](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/prototype-temjin-at-distorted-shrine-341.png)

| Property | Native information |
|---|---|
| Stage ID | 10 |
| Hexadecimal ID | `0x0A` |
| Encounter ordinal | 8 |
| Encounter classification | 1 |
| Original CPU identifier | 17 |

Distorted Shrine provided our first significant opportunity to expand access to an existing hidden environment.

Original encounter information remained available across both arcade progression and linked gameplay modules.

## Native discovery

| Investigation | Finding |
|---|---|
| GAME encounter descriptor | Present |
| NETVS encounter descriptor | Present |
| Descriptor size | 104 bytes |
| Descriptor comparison | Byte-for-byte match |
| Linked battle parameters | Present |
| Standard VS selection | Absent |

This established an important distinction between stage availability and stage accessibility.

Distorted Shrine already contained functional native resources. Standard VS selection simply provided no conventional way to choose it.

## Entering Distorted Shrine

Early Training research used existing native encounter initialization.

Temjin versus Specineff demonstrated successful Stage 10 entry and ordinary gameplay, with seven scripted checks recorded during initial investigation.

Original execution also contained special handling associated with Stage 10 and Stage 20.

That relationship made Distorted Shrine an important reference when investigating Tangram.

Shared execution paths raised questions about gravity, environment behavior and encounter-specific conditions. Subsequent investigation established a need to evaluate each arena independently.

## Multiplayer integration

Distorted Shrine required no replacement artwork or custom collision geometry.

Development concentrated on preserving original behavior while extending access through Training and linked gameplay.

Automated LAN comparisons subsequently confirmed matching Stage 10 identity and sampled collision behavior across both cabinets.

### Access Distorted Shrine

| Mode | Selection |
|---|---|
| CPU Training | Choose Distorted Shrine |
| Local VS | Random + Left Turbo + Start |
| LAN VS | Random + Left Turbo + Start |

Distorted Shrine became our simplest example of expanding access to original arcade content while preserving native environmental behavior.

---

# 03. Tangram Zero Orbit

![Virtual-On combat in Tangram Zero Orbit](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/virtual-on-combat-in-tangram-zero-orbit-311.png)

| Property | Native information |
|---|---|
| Stage ID | 20 |
| Hexadecimal ID | `0x14` |
| Original name | Tangram |
| Encounter ordinal | 14 |
| Encounter classification | 3 |
| Original CPU identifier | 18 |

Tangram introduced an entirely different question.

**Could two ordinary Virtuaroids fight inside an environment originally associated with a boss encounter?**

Answering that required investigating dependencies between environment configuration, character selection, movement and original encounter behavior.

## Tangram and Tangram Core

Original game data contains separate records for Tangram and Tangram Core.

| Property | Tangram | Tangram Core |
|---|---:|---:|
| Native ID | 20 | 21 |
| Encounter ordinal | 14 | 15 |
| Encounter classification | 3 | 3 |
| Original CPU identifier | 18 | 18 |
| GAME descriptor | Present | Present |
| NETVS descriptor | Present | Present |
| Standard VS selection | Absent | Absent |
| Qualified ordinary linked battle parameters | Present | Unconfirmed |

Finding both descriptors established their original identities. Further research was necessary to determine whether either environment could support normal competitive gameplay.

## Native gameplay observations

![Tangram boss and ordinary combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/11-arena-03.png)

Initial experiments compared original boss-associated behavior against ordinary VR combinations.

| Experiment | Consecutive game updates | Outcome |
|---|---:|---|
| Boss-associated reference | 954 | Native encounter entry |
| Temjin vs. Raiden | 1,254 | Ordinary combat |
| Cypher vs. Raiden | 1,152 | Ordinary combat |
| Temjin vs. Raiden re-entry | 1,117 | Repeatable initialization |
| **Total** | **4,477** | |

Retained combat segments contained continuous native update indices within each individual recording.

Ordinary VR attacks, movement, damage, camera presentation and lock-on operated successfully without artificial physics or moveset adjustments.

## Discovering free-floating combat

Tangram provided an unusual opportunity to experience Virtual-On without conventional ground-based combat.

VRs could engage one another within an open environment, introducing different considerations for distance, positioning, movement and weapon trajectories.

Initial investigation questioned whether free-floating behavior depended entirely on Tangram's original boss actor.

Ordinary VR combinations demonstrated elevated and aerial movement without requiring CPU identifier 18.

Original encounter classification remained active during research. Establishing precisely how much behavior originates from stage identity versus encounter configuration would require further investigation.

**No forced zero-gravity modification was required.**

Tangram Zero Orbit became PROJECT OT's name for this playable environment.

## Research challenges

| Observation | Discovery |
|---|---|
| Initial simulation check failed | A pre-update marker had been interpreted as a gameplay frame |
| Boss reference timing differed | Training stopwatch behavior affected comparison |
| Negative vertical coordinates | Position alone provided insufficient evidence of faulty gravity |
| Ordinary VR movement | Boss actor dependency was unnecessary for demonstrated combat |
| Successful stage loading | Additional work remained for complete linked matches |

These discoveries helped refine how subsequent native gameplay observations were evaluated.

## Linked gameplay qualification

Successful character selection and arena loading represented only part of our objective.

Competitive gameplay also required original round timers, damage, victory conditions, game-over behavior and subsequent match initialization.

| Measurement | Result |
|---|---:|
| Native paired sessions | 4 |
| Runtime processes | 8 |
| Completed representative matches | 2 |
| Fresh rematch initializations | 2 |
| Combat-update snapshots | 60,105 |
| Focused qualification checks | 31 passed |

Recorded snapshots represent observations across independent cabinets. They do not establish simultaneous frame-by-frame capture.

## An unexpected collision test

During later LAN development, an automated comparison attempted to evaluate stationary ground collision using criteria shared with conventional arenas.

An obvious problem quickly became apparent.

Tangram Zero Orbit takes place in space.

There are no conventional ground boundaries, buildings or arena obstacles to compare.

Movement synchronization provided a considerably more useful measurement.

| LAN comparison | Result |
|---|---:|
| Sampled movement reversals | 8 |
| Matching reversals | 8 |
| Observed health discrepancies | 0 |

## What about Tangram Core?

Tangram Core retains an original encounter descriptor and remains an interesting research subject.

Ordinary linked battle compatibility has yet to be established from available evidence.

Stage 20 and Stage 21 retain separate identities and execution requirements.

Tangram Core remains outside RC2's playable secret arena selection.

### Access Tangram Zero Orbit

| Mode | Selection |
|---|---|
| CPU Training | Choose Tangram Zero Orbit |
| Local VS | Random + Right Turbo + Start |
| LAN VS | Random + Right Turbo + Start |

---

# 04. Space Carrier: Discovery and Resource Investigation

Space Carrier became one of our most interesting archaeological discoveries during PROJECT OT development.

References to Space Carrier appeared during comparative research into kitaaaaaa's Oratan-recomp project and reported investigations involving Xbox Oratorio Tangram.

Could evidence of this environment also exist within original NAOMI 5.66?

Independent investigation eventually established an answer.

**Space Carrier already had an identity within original NAOMI game data.**

| Property | Native information |
|---|---|
| Stage ID | 16 |
| Hexadecimal ID | `0x10` |
| Original label | `SPACE CARRIER` |
| Encounter ordinal | 19 |
| Encounter classification | 2 |

## Comparing stage identities

| Arena | NAOMI 5.66 | Xbox reference |
|---|---:|---:|
| Distorted Shrine | 10 | 10 |
| Space Carrier | 16 | 16 |
| Tangram | 20 | 21 |
| Tangram Core | 21 | 22 |

Comparative references provided useful direction for independent NAOMI research.

No external implementation code or foreign-version assets were incorporated.

## Surviving development information

Original GAME and NETVS modules contained matching Stage 16 encounter descriptors.

Both records measured 104 bytes and matched byte-for-byte.

Environmental information and player spawn configuration also survived.

However, several essential components appeared incomplete.

| Component | Finding |
|---|---|
| Original stage name | Present |
| Encounter descriptor | Present |
| Environmental configuration | Present |
| Spawn configuration | Present |
| Resource filename binding | Empty |
| Dedicated arena drawing branch | Absent |

An empty resource binding provided a possible explanation for unsuccessful loading attempts.

Available NAOMI evidence cannot independently establish why reported Xbox experiments failed.

## Searching original resources

Before attempting any environmental reconstruction, determining whether complete original Space Carrier resources survived became a priority.

Research involved systematically examining original game resources.

| Resource investigation | Result |
|---|---:|
| Directory records inspected | 368 |
| Files inventoried | 366 |
| Compressed resources decoded | 356 |
| Decompression errors | 0 |
| Stage and scene files | 60 |
| MRG containers | 39 |
| Model catalogs | 20 |

No authenticated, unique Space Carrier scene geometry, material or texture chain emerged from this inventory.

Unidentified resources may still exist.

An empty resource association alone cannot establish whether every intended asset disappeared during development.

## Relationship to Floating Carrier

![Floating Carrier and Space Carrier](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/12-arena-04.png)

Comparing Stage 16 against Floating Carrier revealed several important similarities.

| Property | Floating Carrier | Space Carrier |
|---|---:|---:|
| First environment dimension | 320 | 320 |
| Second dimension | 480 | 480 |
| Additional dimension values | 480 / 720 | 480 / 720 |
| Shared environment pointers | 3 | 3 |
| Raw count-related field | 36 | 37 |
| Stage descriptor | Present | Present |
| Resource filename binding | Present | Empty |

Three shared arrays retained recorded spans of 592, 416 and 216 bytes.

One differing raw field remained unresolved.

These relationships suggested possible reuse of existing Carrier resources during original development.

### Original spawn configuration

| Coordinate | Player A | Player B |
|---|---:|---:|
| X | 0 | 0 |
| Y | 0 | 0 |
| Z | −60 | +60 |

Stage 16 also contained a distinct 44-byte environment parameter record among 22 inspected entries.

Subsequent gameplay experiments established differences in lighting and fog behavior.

## Evaluating possible explanations

| Hypothesis | Finding |
|---|---|
| Space Carrier originated exclusively in later console versions | Rejected |
| Stage 16 represents an unnamed placeholder | Rejected |
| A complete original playable environment survived | Unconfirmed |
| Space Carrier shares original Carrier information | Verified |
| Stage 16 contains distinct environmental configuration | Verified |
| Unique complete Space Carrier artwork survives | Unknown |

Surviving evidence provided enough information to investigate a playable interpretation using compatible original resources.

It also established an important preservation boundary.

Finding an unfinished environment does not establish exactly how SEGA intended its completed appearance.

---

# 05. Space Carrier: Building an Orbital Environment

![Space Carrier in LAN VS](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/space-carrier-in-lan-vs-254.png)

With Stage 16 identity established, development turned toward creating a functional battle environment.

Shared Carrier information provided an opportunity to preserve original object placement and gameplay behavior while investigating Stage 16's surviving environmental parameters.

## Establishing a playable environment

Eight original Carrier object placements and corresponding world transforms were verified during experimental integration.

Initial results immediately revealed differences between Floating Carrier and Space Carrier.

| Property | Floating Carrier | Initial Space Carrier |
|---|---|---|
| Fog | White atmospheric fog | Native no-fog fallback |
| Lighting | Stage 8 profile | Distinct Stage 16 profile |
| Structure | Original | Shared original resources |
| Sky | Clouds and blue sky | Orbital interpretation required |

Loading familiar Carrier structures under Stage 16 environmental conditions produced a different visual atmosphere.

Several additional adjustments remained necessary before presenting a convincing orbital arena.

## Collision research

Environmental presentation needed to preserve meaningful interaction between players and existing structures.

| Contact investigation | Coverage |
|---|---|
| Original obstacles | 8 |
| Walking contact | 8/8 |
| Representative dash contact | Obstacles 1, 5 and 7 |
| Perimeter restriction indices | 4/4 |

Elevated support and sampled perimeter containment were observed during development.

Research covered representative interactions. Individual rooftop landings, unusual trajectories and extreme camera positions remain separate considerations.

Early experiments also encountered timing stalls. Their precise cause remained inconclusive.

Heavy diagnostic observers were excluded from subsequent playable integration.

## Creating an orbital setting

Space Carrier needed an environment appropriate for a vessel operating beyond Earth's atmosphere.

Available original game resources provided several possibilities.

Earth imagery associated with Space Station and starfield resources associated with Space Dock became important components of PROJECT OT's orbital interpretation.

Attention shifted toward composition, illumination and consistency with native environmental behavior.

### Positioning the sun

Initial experiments positioned sunlight near Earth's rear horizon.

Although visually interesting, placement introduced inconsistencies between Earth's illumination and surrounding directional shadows.

Moving sunlight toward Earth's illuminated side provided a more convincing relationship between environmental lighting and visible objects.

Sun scale also received a 25% increase during visual research.

### Starfield rendering

![Starfield routing and sun visibility](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/13-arena-05.png)

One particularly frustrating experiment involved starfield transparency.

A nearly opaque translucent background rendered after sunlight, producing an unexpected black obstruction.

Returning starfield rendering to an opaque path resolved sampled obstruction and restored intended visibility.

### Carrier materials and illumination

Several attempts to introduce additional visual variation produced unintended effects.

| Experiment | Outcome |
|---|---|
| Translucent starfield | Rejected due to visual obstruction |
| Deck illumination pulse | Rejected due to unexpected transparency |
| Amber material override | Deferred |
| Earth surface and atmospheric rim | Aligned during visual research |
| Side-positioned sun | Verified in sampled captures |
| Increased sun scale | Evaluated |
| Directional shadow alignment | Investigated and corrected |

Original deck materials and vertex transparency remained intact after unsuccessful lighting experiments.

### Conveying movement through space

Additional research considered how an orbital environment should communicate movement.

- Subtle starfield drift.
- Solar variation.
- Distant spacecraft movement.
- Propulsion effects appropriate for space.
- Removal or replacement of atmospheric wake.

Native game-frame progression provided a timing reference during experimentation.

These concepts represent visual research. Individual experiments should remain distinguishable from confirmed RC2 implementation.

## Preserving Floating Carrier

Introducing Space Carrier required maintaining independent stage identities.

| Environment | Stage ID |
|---|---:|
| Floating Carrier | 8 |
| Space Carrier | 16 |

Existing Floating Carrier gameplay remains available.

Original mission briefing presentation and stage identification also required separate consideration because different game systems manage environmental loading and presentation.

## Linked gameplay

Representative linked research completed two native matches and initialized two additional rematches.

Subsequent gameplay review approved Space Carrier's transition from experimental testing into a supported arena.

![LAN VS combat on Space Carrier](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/lan-vs-combat-on-space-carrier-334.jpg)

Automated LAN comparisons confirmed matching Stage 16 selection across both cabinets.

### Access Space Carrier

| Mode | Selection |
|---|---|
| CPU Training | Choose Space Carrier |
| Local VS | Floating Carrier + Left Turbo + Start |
| LAN VS | Floating Carrier + Left Turbo + Start |

**Space Carrier represents PROJECT OT's playable interpretation of surviving, incomplete development data.**

Its original identity belongs to SEGA. Environmental composition and integration reflect PROJECT OT research.

---

# 06. Training Grid: Attract Mode Discovery

![Training Grid combat](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/training-grid-combat-269.png)

Anyone familiar with original Virtual-On arcade presentation has probably seen this environment countless times.

Before inserting credits or selecting a Virtuaroid, Attract Mode demonstrates movement and Twin-Stick operation.

Behind those instructions sits a three-dimensional environment containing a floor, buildings and surrounding scenery.

An interesting question emerged during research.

**Could that environment support an actual battle?**

## Original Guidance resources

![Guidance and battle integration](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/14-arena-06.png)

| Property | Identification |
|---|---|
| PROJECT OT logical stage ID | 22 |
| Native battle stage | 8 |
| Original environment | Guidance |
| Original execution module | OPEN |

Unlike Distorted Shrine, Guidance contained no independently selectable native battle encounter.

Instead, research focused on separating environmental presentation from original tutorial behavior.

| Resource | Responsibility |
|---|---|
| `GUIDANCE.MRG` | Guidance scene resources |
| `GUIDANCE.TEX` | Associated textures |
| `OPEN` | Attract Mode scene execution |
| Stage 8 | Compatible native environment association |

## Investigating shared resources

Original Guidance and Carrier resource comparisons revealed an interesting relationship.

A decoded 153,600-byte resource matched across three locations.

| Resource | Comparison |
|---|---|
| GUIDANCE.MRG entry 0 | Identical |
| CARRIER.MRG entry 0 | Identical |
| CARRIER.BIN | Identical |

This discovery established shared resource identity while leaving material behavior and collision compatibility open for investigation.

A separate 468-byte environmental drawing sequence was also identified.

That sequence helped distinguish Guidance scenery, floor geometry, obstacles and background from Twin-Stick illustrations and tutorial prompts.

## Integrating Guidance into gameplay

PROJECT OT assigns Training Grid a separate logical stage identifier while retaining compatible native battle execution.

```mermaid
flowchart TD
    A["Stage Selection"] --> B["Floating Carrier<br/>Native ID 8"]
    A --> C["Training Grid<br/>Logical ID 22"]

    B --> D["Native Stage 8<br/>Battle Initialization"]
    C --> D

    D --> E["Original Carrier Environment"]
    D --> F["Guidance Environment"]

    F --> G["Training Grid Geometry"]
    F --> H["Corrected Collision"]
    F --> I["Adjusted Boundaries"]
```

Logical ID 22 provides independent selection within PROJECT OT.

Original NAOMI data establishes Guidance as an Attract Mode environment. PROJECT OT supplies its additional battle integration.

## Investigating original floor geometry

Early gameplay exposed an unexpected problem.

Virtuaroids could walk beyond visible floor geometry and continue moving across surrounding clouds.

Measurements revealed a significant difference between Guidance floor dimensions and inherited Carrier boundaries.

| Original Guidance rim | Recorded extent |
|---|---:|
| X minimum | −298.157 |
| X maximum | +301.843 |
| Z minimum | −303.4 |
| Z maximum | +303.4 |

Original Guidance floor measures approximately 600 × 606.8 native units.

Inherited Carrier restrictions cover approximately 640 × 960.

This difference explained why a successfully rendered environment could still produce incorrect gameplay behavior.

## Investigating original audio

Training Grid also introduced questions about appropriate background music.

Native sound bank and cue investigation included an uninterrupted 179-second recording with zero dropped PCM frames.

A suitable original cue was selected through listening and gameplay review.

Listening suggested *Transition 99*, although available embedded metadata provided insufficient information to authenticate that title conclusively.

Original audio processing, weapon effects, announcer behavior and volume handling remained in place.

## First playable results

Initial integration successfully demonstrated:

- Ordinary VR combat.
- Native camera operation.
- Weapon attacks.
- Original audio playback.
- Linked cabinet communication.
- Guidance environmental rendering.

However, seeing two Virtuaroids fighting within a familiar tutorial environment revealed another challenge.

Several buildings behaved differently depending on whether a player or projectile approached them.

---

# 07. Training Grid: Collision and Boundary Correction

Training Grid became our most challenging arena integration.

Rendering scenery successfully represented only one part of creating a functional competitive environment.

Initial gameplay exposed structures players could walk through, inconsistent projectile interaction and incorrect perimeter restrictions.

## Identifying collision discrepancies

| Original obstacle observation | VR collision | Projectile collision |
|---|---|---|
| First large building | Functional | Functional |
| Second large building | Missing | Missing |
| Small structure | Functional | Missing |

Correcting one building didn't automatically resolve another.

Likewise, preventing a Virtuaroid from walking through a building provided no guarantee a projectile would interact with it correctly.

## Three independent responsibilities

```mermaid
flowchart TD
    A["Training Grid Environment"] --> B["Visible Geometry"]
    A --> C["VR Collision"]
    A --> D["Projectile Collision"]

    B --> E["Building Presentation"]
    C --> F["Movement and Contact"]
    D --> G["Weapon Interaction"]

    E --> H["Consistent Battle Environment"]
    F --> H
    G --> H
```

Each structure required individual examination.

Native weapon behavior remained important throughout collision research. Different weapons can interact with obstacles differently depending on penetration, trajectory and attack characteristics.

Consistent environmental behavior required preserving those distinctions.

Subsequent gameplay review confirmed corrected interaction across previously problematic structures.

## The floor problem

![Two early floor experiments](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/15-arena-07.png)

Early development expanded floor geometry to accommodate inherited Floating Carrier restrictions.

Expanding visible geometry solved an immediate problem. Players could no longer walk onto clouds beyond a small platform.

However, expansion also changed familiar proportions of the original Guidance environment.

Eventually, another approach became considerably more appealing.

**Why change an arena to fit existing boundaries when boundaries could fit original arena geometry?**

## Restoring original proportions

![Scaled boundary comparison](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/05-boundaries.png)

Training Grid returned to its smaller floor dimensions.

Playable restrictions were adjusted to remain inside visible geometry while allowing appropriate collision margins.

| Parameter | Earlier Carrier boundary | Accepted Training Grid |
|---|---:|---:|
| X half-extent | 320 | 296 |
| Z half-extent | 480 | 300 |
| Nominal width | 640 | 592 |
| Nominal depth | 960 | 600 |
| Nominal rectangular area | 614,400 | 355,200 |

### Boundary comparison

| Measurement | Reduction |
|---|---:|
| Width | 7.5% |
| Depth | 37.5% |
| Nominal area | **42.2%** |

Actual navigable space also accounts for obstacle geometry and applicable collision margins.

These corrections restored a much closer relationship between original scenery and playable space.

## Final gameplay acceptance

Physical gameplay review confirmed:

- Corrected VR interaction with buildings.
- Corrected projectile interaction.
- Original floor proportions.
- Functional playable perimeter.
- Removal of movement beyond visible floor geometry.

Training Grid subsequently graduated from experimental development into a supported arena.

## Linked environment comparison

Automated LAN comparisons provided additional evidence that both cabinets initialized equivalent environments.

| Measurement | Master | Slave |
|---|---:|---:|
| Logical arena ID | 22 | 22 |
| Native battle stage | 8 | 8 |
| X half-extent | 296 | 296 |
| Z half-extent | 300 | 300 |
| Floor scale | Original | Original |
| Scene resource identity | Match | Match |

All 25 sampled stationary position comparisons matched.

### Access Training Grid

| Mode | Selection |
|---|---|
| CPU Training | Choose Training Grid |
| Local VS | Floating Carrier + Right Turbo + Start |
| LAN VS | Floating Carrier + Right Turbo + Start |

An environment originally intended to demonstrate Virtual-On controls now provides an additional place to practice, experiment and compete.

---

# 08. Secret Stage Selection and Linked Gameplay

Introducing four additional environments required a consistent approach to stage selection.

Preserving original arcade navigation remained important.

Adding permanent entries to existing stage selection could affect familiar layouts, navigation, Random behavior and linked cabinet expectations.

Secret button combinations provided a practical alternative while retaining an arcade-style discovery experience.

## RC2 arena identification

| Arena | Native ID | Logical ID | Classification |
|---|---:|---:|---|
| Distorted Shrine | 10 | 10 | Original encounter |
| Tangram Zero Orbit | 20 | 20 | Original boss-associated environment |
| Space Carrier | 16 | 16 | Incomplete native stage interpretation |
| Training Grid | 8 | 22 | Guidance environment integration |
| Tangram Core | 21 | 21 | Reserved research |

## How to access secret arenas

### Local VS and LAN VS

Highlight an existing selection, hold the corresponding Turbo button and press Start once.

| Arena | Highlight | Hold | Press |
|---|---|---|---|
| **Distorted Shrine** | Random | Left Turbo | Start |
| **Tangram Zero Orbit** | Random | Right Turbo | Start |
| **Space Carrier** | Floating Carrier | Left Turbo | Start |
| **Training Grid** | Floating Carrier | Right Turbo | Start |

### Training Mode

CPU Training provides direct arena selection by name.

Two-player Training retains in-game stage selection.

| Arena | CPU Training | 2P Training | Local VS | LAN VS |
|---|:---:|:---:|:---:|:---:|
| Distorted Shrine | ✓ | ✓ | ✓ | ✓ |
| Tangram Zero Orbit | ✓ | ✓ | ✓ | ✓ |
| Space Carrier | ✓ | ✓ | ✓ | ✓ |
| Training Grid | ✓ | ✓ | ✓ | ✓ |

[Training and secret arena guide](https://github.com/hyp36rmax/project-ot/blob/main/docs/training-and-arenas.md)

## Local arena resource preparation

Space Carrier and Training Grid introduced additional considerations during RC2 release preparation.

Both environments require specific resources derived from original game data.

RC2 prepares these resources locally during first launch using a compatible player-supplied game archive.

| Resource | Purpose | Prepared size |
|---|---|---:|
| Orbital environment | Space Carrier presentation | 230,948 bytes |
| Original Guidance environment | Training Grid presentation | 468 bytes |

Resource verification helps ensure both generated files match expected data before use.

```mermaid
flowchart TD
    A["Player-supplied Game Archive"] --> B["Local Resource Preparation"]
    B --> C["Space Carrier Environment"]
    B --> D["Guidance Environment"]
    C --> E["Resource Verification"]
    D --> E
    E --> F["Local Installation"]
    F --> G["Training"]
    F --> H["Local VS"]
    F --> I["LAN VS"]
```

Original game archives remain unchanged.

Each installation prepares and maintains its own required resources.

[Installation and first-launch preparation](https://github.com/hyp36rmax/project-ot/blob/main/docs/getting-started.md)

## Bringing secret arenas to LAN VS

Earlier secret arena development concentrated on Training and Local VS.

Extending support across independent LAN stations introduced another requirement.

Both cabinets needed to establish matching environment identity, compatible resources and corresponding gameplay behavior before combat.

This became particularly important for Space Carrier and Training Grid because their presentation required additional resource handling.

## Automated linked qualification

![Historical linked match perspectives](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/arenas/16-arena-08.png)

Two independent LAN cabinet processes operated on one PC during focused arena comparisons.

Both processes executed actual Runtime gameplay.

| Arena | Master | Slave | Arena-specific comparison |
|---|---:|---:|---|
| Distorted Shrine | 10 | 10 | Sampled collision matched |
| Tangram Zero Orbit | 20 | 20 | 8/8 movement reversals matched |
| Space Carrier | 16 | 16 | Sampled collision matched |
| Training Grid | 22 | 22 | 25/25 stationary positions matched |

### Recorded results

| Measurement | Result |
|---|---:|
| Secret arenas loaded successfully | **4/4** |
| Paired gameplay frames compared | **265** |
| Observed health discrepancies | **0** |
| Matching Tangram movement reversals | **8/8** |
| Matching Training Grid positions | **25/25** |
| Clean session completions | **4/4** |

Individual environments required appropriate comparison criteria.

Tangram Zero Orbit benefited from movement comparisons. Training Grid required additional geometry, boundary and resource verification.

Physical two-PC LAN gameplay subsequently received separate validation during RC2 development. The arena-specific measurements above represent recorded same-PC testing.

---

# Preserving Discoveries

Each of these environments tells a different story about Oratorio Tangram.

Distorted Shrine demonstrated how an existing encounter could become accessible to additional players.

Tangram Zero Orbit revealed an opportunity to experience ordinary VR combat under unusual environmental conditions.

Space Carrier provided insight into surviving development information and possibilities for interpreting incomplete resources.

Training Grid demonstrated how familiar Attract Mode scenery could support an entirely different gameplay application.

Throughout development, some of our most valuable discoveries came from unexpected behavior.

A missing resource association. A forgotten environment. A building with incomplete collision. A floor considerably smaller than inherited battle boundaries.

Each finding provided another opportunity to understand how SEGA constructed Virtual-On.

There's still considerably more to discover within original NAOMI game data.

For now, four additional environments provide players with new opportunities to experience a familiar game.

**Nearly three decades later, Oratorio Tangram still has something new to discover.**

**Preserve gameplay. Expand Runtime. Improve player experience.**

— HYP36RMAX

---

## Further reading

- [PROJECT OT](https://github.com/hyp36rmax/project-ot)
- [Development Journal](https://github.com/hyp36rmax/project-ot/blob/main/docs/development-history.md)
- [Training and Secret Arenas](https://github.com/hyp36rmax/project-ot/blob/main/docs/training-and-arenas.md)
- [Local VS](https://github.com/hyp36rmax/project-ot/blob/main/docs/local-vs.md)
- [LAN VS](https://github.com/hyp36rmax/project-ot/blob/main/docs/lan-vs.md)
- [Flycast Lean VOOT](https://github.com/hyp36rmax/flycast-lean-voot)

---

[Development Journal](development-history.md) · [Engineering & Technical Journal](technical-journal.md) · [Secret Arena Research](secret-arena-research.md)
