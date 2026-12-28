# Behind PROJECT OT
### Preserving Virtual-On: Oratorio Tangram 5.66

**Development Journal V1.4**

[Development Journal](development-history.md) · [Engineering & Technical Journal](technical-journal.md) · [Secret Arena Research](secret-arena-research.md)

### Journal Contents

| November 2026: Original Development | December 2026: Release Candidate 2 |
|---|---|
| [Why I Started PROJECT OT](#why-i-started-project-ot) | [December 2026: From Widescreen to Competitive Play](#december-2026-from-widescreen-to-competitive-play) |
| [Starting With the Original Game](#starting-with-the-original-game) | [Every Frame Matters](#every-frame-matters) |
| [Bringing Twin-Sticks to Modern Hardware](#bringing-twin-sticks-to-modern-hardware) | [Learning Virtual-On Through Training](#learning-virtual-on-through-training) |
| [Getting Two NAOMI Cabinets Running Together](#getting-two-naomi-cabinets-running-together) | [Understanding Virtual-On](#understanding-virtual-on) |
| [Preserving the Arcade Cabinet Experience](#preserving-the-arcade-cabinet-experience) | [Rediscovering Arenas](#rediscovering-arenas) |
| [Going Beyond 4:3](#going-beyond-43) | [AJIM and Prototype Virtuaroids](#ajim-and-prototype-virtuaroids) |
| [Making the Runtime More Efficient](#making-the-runtime-more-efficient) | [From One Cabinet to Two PCs](#from-one-cabinet-to-two-pcs) |
| [Bringing Multiplayer Across the Network](#bringing-multiplayer-across-the-network) | [Less Configuration, More Virtual-On](#less-configuration-more-virtual-on) |
| [Building the Experience Around the Game](#building-the-experience-around-the-game) | [Bringing Your VR With You](#bringing-your-vr-with-you) |
| [What We've Learned](#what-weve-learned) | [More Than Two Screens](#more-than-two-screens) |
| [Where PROJECT OT Is Heading](#where-project-ot-is-heading) | [Christmas 2026: Release Candidate 2](#christmas-2026-release-candidate-2) |
|  | [Moving Forward](#moving-forward) |

---

## Why I Started PROJECT OT

*Virtual-On: Oratorio Tangram* has always been one of those arcade games that deserves to be experienced properly.

The speed, precision, Twin-Stick controls and competition between linked cabinets made it something special. Every part of the original arcade experience worked together.

Over the years, SEGA brought *Oratorio Tangram* to different platforms, giving players more ways to experience the game. Each release has its place, but I kept coming back to the original NAOMI 5.66 version.

I wanted to see how far that original arcade release could go on modern PC hardware.

Not by rebuilding the game, changing its mechanics or combining features from different versions. The idea was to preserve the original experience while improving the technology surrounding it.

That's where PROJECT OT began.

## Starting With the Original Game

The first priority was establishing a reliable reference.

The original SEGA NAOMI M.S.B.S. Ver. 5.66 release became the foundation. Its gameplay, movement, weapons, timing and cabinet behavior would remain the standard against which improvements were measured.

The dedicated runtime builds upon existing NAOMI emulation technology, allowing the original software to execute without translating the entire game into a new Windows program.

That distinction is important.

The goal has never been to recreate *Oratorio Tangram*. The aim was to retain what SEGA originally developed and make the surrounding experience work naturally on modern hardware.

Early work focused on establishing repeatable builds, removing unnecessary runtime features and getting the original game running consistently.

Once that foundation was working, attention could turn to the parts of the experience that needed more attention.

## Bringing Twin-Sticks to Modern Hardware

Controllers were one of the first areas I wanted to get right.

The original arcade Twin-Sticks are central to how Virtual-On feels. Movement, dashing, jumping and weapon combinations all depend on how the two levers work together.

Modern dual analog gamepads provide another way to enjoy those controls, but I also wanted players with actual Twin-Stick hardware to be able to use it.

That led to support for Xbox and compatible PlayStation gamepads alongside HORI, Tanita, custom Brook-based Twin-Sticks and supported Raphnet adapters.

Different devices report their inputs differently. Some behave like gamepads, while others expose individual buttons, directional inputs or axes.

Working through those differences allowed PROJECT OT to translate compatible hardware into the original arcade controls without changing the game's underlying behavior.

Independent controller ownership was equally important. Two players should be able to connect different devices, assign them and play together without fighting over controller order.

Seeing modern gamepads and original-style Twin-Sticks working together in a linked match was one of the more satisfying milestones.

## Getting Two NAOMI Cabinets Running Together

Local VS became one of the project's biggest challenges.

The original arcade game was designed around linked cabinets. Running two copies of the game on one PC wasn't enough. Both had to communicate correctly, recognize their cabinet roles and enter the same match.

Early investigations established communication between the two running environments, but actual linked gameplay required more work.

One important breakthrough came from understanding how the original NAOMI cabinet configuration was stored and applied. Correcting the cabinet roles through the game's Test Mode and preserving those settings allowed the two environments to establish linked gameplay.

From there, the focus shifted to making the entire experience reliable.

PROJECT OT needed to start both cabinets, manage their displays and controllers, recognize when a session ended and close everything cleanly.

The result was a proper Local VS experience managed through one application.

Players can share a single display or use two independent monitors, bringing the original competitive cabinet arrangement into a modern PC setup.

## Preserving the Arcade Cabinet Experience

Standard Local VS was only part of the original arcade experience.

Dedicated arcade setups have different needs. Two cabinets may need to remain available beyond a single match, retaining their individual presentation and controls.

That led to Arcade Cabinet Mode.

Rather than treating both sides as temporary game windows, PROJECT OT supports persistent NAOMI cabinet environments designed for dedicated installations.

This gives enthusiasts another way to recreate the original linked arcade experience while keeping standard Local VS straightforward for players using a regular PC.

Both approaches share the same preservation goal, but they're designed for different ways of enjoying the game.

## Going Beyond 4:3

Modern display support became one of the project's most interesting engineering investigations.

The original NAOMI game was built around a 4:3 display. Increasing the output resolution was relatively straightforward, but achieving genuine widescreen gameplay was another matter.

Stretching the picture distorts the original presentation. Cropping the top and bottom sacrifices part of the original camera view.

The goal was to preserve the vertical framing while expanding what players could see horizontally.

That meant looking deeper into how the game and the dedicated runtime handled rendering.

The research covered PowerVR geometry, camera projection, clipping and the original game's visibility behavior.

One important discovery was that correcting the renderer alone wasn't enough.

At wider aspect ratios, some objects could fall within the expanded view but still disappear because the original game had already decided they were outside its visible area.

Those objects weren't simply being cropped by the renderer. Their geometry wasn't reaching PowerVR in the first place.

The investigation eventually identified the horizontal visibility restriction responsible for one of those cases and led to a guarded correction within our dedicated runtime.

In a controlled comparison, a previously missing group of stage geometry went from zero to 576 submitted polygons.

More importantly, the difference could be demonstrated through actual gameplay captures, with the original visibility restriction and corrected behavior running under matching rendering conditions.

That investigation helped establish the foundation for genuine 16:9, 21:9 and 32:9 horizontal expansion while preserving the original game mechanics.

It was a good reminder that widescreen compatibility involves more than changing a resolution setting.

## Making the Runtime More Efficient

Display expansion also made performance an important part of our research.

Rendering more of the game world can introduce additional work. The investigation focused on where that work occurred and whether the runtime could handle it more efficiently.

Investigations covered graphics processing, texture handling, SH-4 execution and NAOMI communication.

Some changes produced measurable improvements in specific operations. Others exposed tradeoffs, showed little benefit or were eventually rejected.

Changes that demonstrated useful results were kept, and the ones that didn't were documented.

The purpose wasn't to chase impressive benchmark numbers. It was to improve the runtime without compromising gameplay timing, rendering accuracy or the original arcade behavior.

A faster individual operation doesn't always translate into better overall gameplay. Understanding that difference has been an important part of the project.

## Bringing Multiplayer Across the Network

Once same-PC Local VS was established, the next challenge was extending linked gameplay to separate computers.

The original game depends on timely communication between its cabinets. Moving that interaction across a physical network introduced new considerations involving packet delivery, connection handling and synchronization.

The work involved investigating the existing communication behavior, developing dedicated LAN handling and testing actual linked gameplay between separate PROJECT OT stations.

Both Ethernet and wireless connections have been part of our testing.

Wired Ethernet remains our recommended setup, particularly for dedicated installations. Wi-Fi also works, although automatic discovery can depend on Windows, wireless adapter capabilities and router configuration.

The Match Board brings the multiplayer experience together by allowing players to discover available stations, challenge opponents and prepare for a match.

Direct Connect provides another option when automatic discovery isn't available.

For me, the important achievement is being able to bring the original linked competition beyond a single computer while keeping the experience accessible.

## Building the Experience Around the Game

As the runtime and multiplayer capabilities developed, another challenge became clear.

Players shouldn't have to manage separate Runtime windows, manually assign cabinet roles or navigate complicated technical settings every time they want to play.

PROJECT OT needed its own identity and a straightforward way to bring everything together.

That led to the Title Menu, controller configuration, display settings, audio options and multiplayer management.

Each part serves the same purpose: make the original arcade software easier to enjoy without changing the game itself.

The interface also needed to work with gamepads and Twin-Sticks, not just a keyboard and mouse.

A dedicated arcade setup should feel natural from the moment it launches.

## What We've Learned

PROJECT OT has involved plenty of experimentation.

Some ideas worked almost immediately. Others took several attempts before we understood the actual problem. A few turned out to be more complicated than the benefit justified.

One lesson has been knowing when to stop investigating, preserve the findings and move forward.

Another has been the importance of keeping the original game as the reference.

It's easy to assume that a newer behavior is automatically better. But when you're working with arcade preservation, changes need to be understood before they're accepted.

That applies to controllers, rendering, audio, performance and multiplayer.

Keeping the work organized has also mattered. Runtime improvements, the player experience and engineering research each have their own responsibilities, making it easier to preserve working behavior while developing new capabilities.

## Where PROJECT OT Is Heading

PROJECT OT has grown from an experiment in running the original NAOMI game into a complete Windows arcade experience.

Modern gamepads and Twin-Sticks, expanded displays, Local VS, Arcade Cabinet Mode and LAN multiplayer have all become important parts of that work.

The focus now is on bringing those pieces together into a reliable release, with clear installation instructions, authentic demonstrations and the documentation players actually need.

The original goal hasn't changed.

I wanted *Virtual-On: Oratorio Tangram 5.66* to feel like the arcade game I remembered, without making modern hardware another obstacle to enjoying it.

Everything we've built around the game comes back to that.

**Preserve the game. Improve the experience.**

---

# December 2026: From Widescreen to Competitive Play

Getting VOOT running properly across modern displays was a big milestone. Hor+ opened up more of each arena without stretching original arcade presentation.

Solving missing geometry also demonstrated how much could be accomplished by understanding interactions between NAOMI game logic and modern PC rendering.

RC1 gave us a foundation to build on.

**RC2 became about gameplay.**

Virtual-On is a game where small things matter. A missed cancel, late weapon input or inconsistent frame delivery can change an entire exchange.

Beautiful graphics mean very little if movement and execution don't feel right.

My goal was never simply making VOOT look better on a PC. Competitive play deserves equal attention.

## Every Frame Matters

Local VS became our primary development environment for responsiveness.

Two arcade cabinets. Two independent players. One PC.

Running both sides simultaneously exposed synchronization and performance issues less apparent during Solo gameplay.

Controller polling, native input sampling, rendering and frame presentation all needed individual attention. Increasing polling frequency alone wasn't enough. Inputs still needed to reach game logic consistently, especially during simultaneous actions from both players.

### Discovering Delayed Frames

One particularly interesting discovery involved delayed frame presentation.

A game can appear to run perfectly at 60 FPS while individual frames wait longer than necessary before reaching a display.

For a game like Virtual-On, where movement and weapon execution happen within incredibly small timing windows, those delays matter.

Investigating how frames moved through our Runtime opened opportunities to improve responsiveness without changing original gameplay speed.

Controller acquisition received similar attention. Moving toward 1000 Hz polling reduced unnecessary waiting between input samples while preserving native arcade input behavior.

Several promising optimizations introduced additional overhead elsewhere. Some required further refinement. Others were completely reverted.

Knowing when to abandon an approach became just as important as discovering one.

### Comparing Flycast 2.7 and Flycast Lean VOOT

Short Local VS combat comparisons provided an opportunity to measure development progress against our original Runtime foundation.

![PROJECT OT Local VS performance comparison](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/project-ot-local-vs-performance-comparison-320.png)

| Local VS measurement | Flycast 2.7 | Flycast Lean VOOT | Improvement |
|---|---:|---:|---:|
| Average median software input time | 10.59 ms | 8.39 ms | **21%** |
| Inputs exceeding one 60 Hz frame | 23.0% | 11.8% | **49%** |
| P95 frame interval | 28.55 ms | 19.20 ms | **33%** |

Results come from short development studies during active combat. Software input timing and renderer frame intervals were measured separately. Physical controller-to-display latency requires additional hardware measurements.

[Performance measurements and test conditions](https://github.com/hyp36rmax/project-ot/blob/main/RELEASE-NOTES.md#what-changed-during-combat)

Competitive Virtual-On demands precision. Movement, advanced cancels and tight execution windows should depend on player skill.

**NAOMI-accurate responsiveness remains a core design principle of PROJECT OT.**

Direct comparisons against original NAOMI hardware remain one of my personal goals.

---

## Learning Virtual-On Through Training

Training Mode started with a simple idea.

Give players room to learn Virtual-On without match pressure.

A frozen timer and adjustable armor provide a useful foundation, but Virtual-On has incredible depth. Advanced movement, directional attacks, weapon transitions, character-specific techniques and cancellation windows deserve considerably more attention.

Building Training Mode quickly became one of our most ambitious research and development efforts.

![Training: player overlays](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/training-player-overlays-274.png)

### Understanding What's Happening

Anyone familiar with modern fighting games has probably spent time in Training Mode studying frame data, practicing execution or figuring out why a particular attack failed.

I wanted something similar for Virtual-On.

| Training tool | Purpose |
|---|---|
| Input History | Review directional inputs, button presses and releases |
| Frame Meter | Visualize Startup, Active and Recovery |
| Frame Data | Understand individual attack timing |
| Cancel Meter | Identify opportunities to transition between actions |
| Input Rhythm | Practice execution and timing |

Virtual-On presented several unique challenges.

A standing attack can behave differently while walking, crouching, dashing or moving through air. Direction, distance, weapon availability and individual VR characteristics introduce additional complexity.

Even identifying when an attack begins and ends requires more consideration than simply observing a projectile.

### Researching Every Virtuaroid

Existing community research provided an invaluable starting point.

Porcupine's frame data helped establish timing references across individual Virtuaroids. Mizuumi provided additional reference material for move descriptions, techniques and character-specific information.

Native gameplay observations helped reconcile existing research with actual Runtime behavior.

One particularly important discovery involved distinguishing projectile creation from active attack timing.

Knowing when a projectile appears tells part of a story. Understanding when an attack becomes effective, when another action becomes available and when a player can cancel requires considerably more information.

Applying individual corrections across every attack would quickly become difficult to maintain.

Developing a shared framework capable of recognizing common gameplay behavior allowed research to expand across our entire roster while retaining VR-specific exceptions.

Training Mode continues to provide opportunities to understand mechanics even experienced players may have taken for granted.

### Practice Together

Two-player Training was especially important to me.

Practicing against a CPU is useful, but having another experienced player alongside you opens up an entirely different learning experience.

Exploring matchups, testing weapon interactions, practicing advanced cancels and understanding defensive options becomes a collaborative effort.

Building upon our Local VS foundation, both players have access to independent training tools.

![Two-player Training](https://github.com/hyp36rmax/project-ot/raw/main/assets/journals/development/two-player-training-278.png)

Independent armor settings, adjustable weapon gauges, frozen timers and removal of low-energy audio warnings create a more comfortable environment for extended training sessions.

### Recording and Playback

Another feature borrowed from modern fighting games was recording and playback.

Imagine having difficulty responding to a particular dash attack or weapon transition.

Record an opponent performing that sequence, replay it and practice different responses.

RC2 supports six shared recording slots with independent player selection.

| Playback | Application |
|---|---|
| Once | Study a specific interaction |
| Loop | Repeat a situation until execution becomes comfortable |
| Random | Practice reacting to different recorded sequences |

In two-player Training, either player's actions can be recorded while both players retain independent gameplay information.

Preserving input timing became particularly important during linked gameplay. Directional changes, simultaneous weapon inputs and releases all contribute to recreating an interaction accurately.

Training Mode isn't exclusively for competitive players.

Newcomers can learn basic movement. Experienced players can refine execution. Dedicated Virtual-On enthusiasts can explore mechanics in greater detail.

Virtual-On has always benefited from players sharing discoveries and knowledge.

**Learn together. Experiment together. Get better together.**

---

## Understanding Virtual-On

Twin-Sticks alone introduce an unfamiliar control scheme for many newcomers.

Add directional attacks, turbo modifiers, jump cancels, close combat, transformations and VR-specific techniques, and suddenly there's quite a bit to learn.

Community resources have preserved decades of knowledge surrounding Oratorio Tangram.

Bringing some of that knowledge directly into PROJECT OT felt like a natural extension of Training Mode.

### Building a Command Guide

Early development involved organizing individual weapon attacks and techniques across every Virtuaroid.

It quickly became apparent how overwhelming a complete list could become.

Repeating common weapon inputs for every VR added considerable information without necessarily helping players understand what makes each character unique.

Command Guide eventually developed around four categories.

| Category | Content |
|---|---|
| Basic Moves | Movement, jumping, dashing and fundamental attacks |
| VR Moves | Unique mechanics, special attacks and VR-specific cancels |
| Advanced Techniques | Shared movement, attack and cancellation techniques |
| Glossary | Weapon notation, directional inputs, terminology and frame data |

![Command Guide](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/command-guide-286.png)

![Command Guide](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/command-guide-282.png)

![Command Guide](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/command-guide-347.png)

Directional arrows replaced numeric movement notation. Familiar weapon abbreviations remained consistent with Virtual-On community terminology.

Understanding a move also involves more than memorizing an input sequence.

When should you perform it? What conditions need to be met? What can you cancel into?

Having access to move instructions alongside live Input History and Frame Data gives players an opportunity to answer those questions through actual gameplay.

---

## Rediscovering Arenas

### Beyond Familiar Battlegrounds

One of my favorite aspects of PROJECT OT has been discovering how much Oratorio Tangram 5.66 still has to offer.

Exploring hidden stage data revealed environments beyond standard arcade progression.

Some were already functional. Others contained incomplete elements requiring considerably more investigation.

Simply gaining access wasn't enough.

Each arena needed to feel like a natural part of Virtual-On.

### Distorted Shrine

Distorted Shrine offered an opportunity to expand access to a hidden environment.

Beyond successful loading, stage selection needed to behave consistently across different gameplay modes.

Bringing additional arenas into linked gameplay introduced another requirement. Both cabinets needed to agree on stage selection and maintain consistent gameplay.

Secret button combinations provided a way to access additional environments while preserving familiar stage selection behavior.

![Distorted Shrine](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/distorted-shrine-298.png)

### Tangram Zero Orbit

Tangram Zero Orbit introduced an entirely different combat environment.

Free-floating movement changes how players approach positioning, distance and combat.

Qualification also required a different perspective from conventional ground-based arenas.

Interestingly, during automated LAN testing, our initial stationary collision comparison proved inappropriate.

Tangram Zero Orbit takes place in space. No conventional floor, walls or arena obstacles.

Movement synchronization became a more meaningful measurement. Both cabinets successfully reproduced eight sampled movement reversals without observed health discrepancies.

Understanding individual arena characteristics proved just as important as gaining access.

![Tangram Zero Orbit](https://github.com/hyp36rmax/project-ot/raw/d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/tangram-zero-orbit-313.png)

### Space Carrier: From an Unfinished Environment to an Orbital Arena

Space Carrier became one of our more creative development efforts.

An orbital environment presented a compelling alternative to Floating Carrier, but several visual elements needed refinement to establish a convincing sense of space.

Development involved exploring several possibilities.

- Sun placement relative to Earth's illumination.
- Starfield movement to convey carrier motion.
- Spacecraft propulsion in place of atmospheric wake.
- Environmental consistency with an orbital setting.
- Space Carrier naming and stage identification across gameplay modes.

Even something seemingly straightforward, such as changing a stage name, introduced questions about shared resources and behavior across different game modes.

Preserving existing functionality remained a priority throughout development.

Space Carrier represents an interpretation of incomplete stage data. Its development shouldn't be mistaken for recovering an officially finished SEGA arena.

![Space Carrier](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/space-carrier-307.png)

### Training Grid: More Than a Visual Restoration

Training Grid became our biggest arena gameplay challenge.

Initial exploration revealed an environment suitable for practicing movement, weapon interactions and obstacle-based combat.

Unfortunately, several buildings lacked functional collision.

VRs could walk directly through structures. Projectiles could travel through obstacles even when those same structures already prevented player movement.

Correcting one building didn't automatically resolve another.

Visual geometry, VR collision and projectile collision required individual attention.

Another challenge involved arena proportions.

Early development expanded floor geometry because VRs could walk beyond visible boundaries and onto clouds. Although functional, an expanded floor moved away from original stage proportions.

Eventually, I reconsidered our approach.

**Instead of extending an arena to fit existing boundaries, why not correct boundaries to fit original arena geometry?**

Returning Training Grid to smaller floor proportions, correcting world boundaries and resolving building collision brought everything together.

Successful gameplay validation became one of our most satisfying arena milestones.

![Training Grid](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/training-grid-316.png)

### Bringing Everything Together

| Arena | Primary development focus |
|---|---|
| Distorted Shrine | Hidden stage accessibility |
| Tangram Zero Orbit | Free-floating gameplay and linked synchronization |
| Space Carrier | Orbital environment and aesthetic refinement |
| Training Grid | Floor proportions, boundaries and collision |

All four secret arenas successfully loaded across both cabinets during automated LAN gameplay comparisons.

RC2 makes these environments accessible in Training, Local VS and LAN VS.

Working on hidden arenas has been about more than adding content. Discovering unfinished environments, understanding individual behavior and exploring new possibilities has given me an even greater appreciation for Virtual-On.

**Nearly three decades later, Oratorio Tangram still has something new to discover.**

[Secret arena selection and gameplay guide](https://github.com/hyp36rmax/project-ot/blob/main/docs/training-and-arenas.md#secret-arena-inputs)

*Companion journal placement: Secret Arena Research V1.1.*

---

## AJIM and Prototype Virtuaroids

Secret characters have always been part of what makes arcade games interesting.

Discovering an unusual selection method, sharing it with friends and seeing something unexpected appear on screen becomes part of playing a game together.

Oratorio Tangram has its own collection of discoveries.

AJIM, Prototype Temjin and Prototype Raiden each deserved consideration when expanding character accessibility.

AJIM presented a particularly interesting case because original arcade availability included calendar-dependent behavior.

For a dedicated home or arcade installation, having control over character availability makes considerably more sense.

RC2 provides optional hidden character access while retaining secret selection commands.

| Virtuaroid | Character selection |
|---|---|
| AJIM | Highlight Random, hold both Turbos and press Left Weapon |
| Prototype Temjin | Highlight Temjin, hold both Turbos and press a weapon button |
| Prototype Raiden | Highlight Raiden, hold both Turbos and press a weapon button |

![Hidden Virtuaroids](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/hidden-virtuaroids-302.png)

![Hidden Virtuaroids](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/hidden-virtuaroids-304.png)

![Hidden Virtuaroids](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/hidden-virtuaroids-309.png)

Availability also needed to remain consistent across linked gameplay.

Players enabling hidden characters should have access to those characters when challenging someone across a local network.

Training provides another opportunity to explore their individual characteristics without waiting for a particular arcade encounter.

---

## From One Cabinet to Two PCs

Linked cabinet battles have always been central to Oratorio Tangram.

Recreating that experience on modern PC hardware became one of our most important milestones.

### Bringing Back Local Competition

Local VS started with a question.

Could one PC deliver an authentic two-cabinet arcade experience?

Running two independent game instances introduced challenges far beyond simply displaying two gameplay windows.

Both players needed independent controls, display configurations, VMU assignments and synchronized gameplay.

Development eventually expanded to accommodate several configurations.

| Configuration | Application |
|---|---|
| Side by Side | Two players sharing a widescreen display |
| Stacked | Two players sharing vertically arranged views |
| Dual Display | Independent gameplay displays |
| Ultrawide | Expanded gameplay presentation |
| Super Ultrawide | Two widescreen views sharing one display |
| Arcade Cabinet Mode | Dedicated arcade installations |

![Local VS layouts](https://github.com/hyp36rmax/project-ot/raw/d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-layouts-232.png)

![Local VS layouts](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-layouts-225.png)

![Local VS layouts](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-layouts-322.png)

![Local VS layouts](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-layouts-323.png)

Flexibility became important.

Someone playing on a laptop should have access to Local VS just as someone with two dedicated arcade cabinets.

### Connecting Independent Stations

LAN VS presented an entirely different set of challenges.

Independent computers needed to discover each other, establish communication and maintain synchronized gameplay.

Match Board, station discovery, invitations, readiness confirmation and Direct Connect developed around a simple goal.

Connect and play.

Getting there wasn't always straightforward.

Network initialization errors, synchronization stalls, inconsistent wired and wireless behavior, controller interruptions and display configuration issues all required investigation.

One particularly frustrating experience involved establishing successful communication between two PCs, only to discover gameplay controls or display behavior no longer matched Local VS.

Another involved differences between network adapters and connection configurations.

Having several physical PCs available for development made a considerable difference. Reproducing these situations across actual hardware provided information difficult to obtain through automated sessions alone.

![Match Board](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/match-board-331.png)

Successfully connecting two computers was only part of our challenge.

Both stations needed to remain responsive throughout active combat.

By RC2 GOLD, physical LAN gameplay had been validated across separate PCs, alongside automated linked cabinet comparisons.

### Independent Stations, Independent Preferences

Two players connecting over LAN may have entirely different setups.

One might prefer original 4:3 presentation. Another might play on an ultrawide monitor.

One might use Dreamcast Twin-Sticks. Another might use a modern gamepad.

Each station should retain individual display settings, controller configuration, player identity and VMU assignment.

Being able to change aspect ratio during gameplay without requiring another player to make corresponding adjustments became an important part of that experience.

### Building Toward Competitive Play

Local VS and LAN VS development also helped uncover opportunities to improve Runtime efficiency, input delivery and frame pacing.

Every improvement to linked gameplay brings PROJECT OT closer to supporting community gatherings, arcade setups and competitive events.

Arcade Cabinet Mode takes things further by reducing unnecessary menu interactions and preventing accidental interruptions during matches.

My vision for PROJECT OT extends beyond playing Virtual-On at home.

Imagine a community event with multiple Twin-Stick stations, independent displays and players experiencing Oratorio Tangram together again.

Modern hardware. Original gameplay. Arcade competition.

**Bring your Twin-Sticks. Connect. Challenge someone.**

---

## Less Configuration, More Virtual-On

A major part of PROJECT OT has been improving everything surrounding original gameplay.

Performance and accuracy matter, but so does accessibility.

Players shouldn't need to understand Runtime configuration, edit configuration files or troubleshoot controller assignments before enjoying Virtual-On.

### Building an Experience

From early development, my intention was to create a cohesive arcade experience.

RC2 continues refining our Experience layer through dedicated Gameplay, Controllers, Display, Graphics, Audio and Network settings.

Every menu serves a purpose.

Settings should be approachable, navigation should feel consistent and common adjustments should remain accessible without leaving gameplay unnecessarily.

Even small details, such as instant keyboard pause response, contextual setting descriptions and consistent overlay positioning, contribute to a more polished experience.

![Title and options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/title-and-options-388.png)

![Title and options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/title-and-options-327.png)

![Title and options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/title-and-options-326.png)

![Title and options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/title-and-options-348.png)

![Title and options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/title-and-options-325.png)

### Twin-Sticks Come First

Twin-Sticks define Virtual-On for me.

Expanding controller compatibility became an important part of development, spanning original console hardware, modern Twin-Sticks, USB adapters and custom arcade builds.

Supporting different hardware configurations introduced challenges involving independent player ownership, device recognition, input mapping and simultaneous use of identical controllers.

### Bringing Original SEGA Hardware Back

One area particularly important to me was supporting hardware many Virtual-On enthusiasts already own.

Original Saturn and Dreamcast Twin-Sticks remain excellent ways to experience Virtual-On.

Modern USB adapters provide an opportunity to bring those controllers into a Windows environment without requiring permanent hardware modifications.

RC2 expanded dedicated support for Reflex Adapt alongside existing Raphnet configurations.

| Original SEGA hardware | Reflex Adapt | Raphnet |
|---|:---:|:---:|
| Saturn Twin-Stick | ✓ | ✓ |
| Dreamcast Twin-Stick | ✓ | ✓ |
| Saturn Control Pad | ✓ | ✓ |
| Saturn 3D Control Pad | ✓ | ✓ |
| Dreamcast Controller | ✓ | ✓ |

Supporting original hardware also meant understanding differences between adapters.

Two adapters accepting an identical controller can expose entirely different button assignments and directional inputs to Windows.

Even traditional Dreamcast gamepad configurations required individual consideration.

Dedicated profiles help remove much of that complexity.

### HORI, TANITA and Custom Twin-Sticks

Modern Twin-Sticks introduced their own considerations.

Physical button placement varies across hardware generations. A button positioned conveniently for one player may require another player to remove a hand from a lever.

For HORI Twin Stick EX users, Back provides an additional Special input. TANITA owners can use their center Square button.

Custom arcade controllers introduced another consideration. Many builds use conventional gamepad face buttons to represent right-lever directions.

Assigning universal shortcuts without considering those configurations could interfere with movement.

Small differences in hardware can have a considerable impact on actual gameplay.

![Controller configuration](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/controller-configuration-380.png)

![Controller configuration](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/controller-configuration-356.png)

![Controller configuration](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/controller-configuration-353.png)

Traditional D-pad controls, modern gamepads and keyboards also provide accessible alternatives for newcomers without dedicated hardware.

Our goal remains straightforward.

**Connect your controller, hold Start to claim a player and begin playing.**

[Explore supported controllers](https://github.com/hyp36rmax/project-ot/blob/main/docs/controllers.md)

### Modern Displays, Original Presentation

Display flexibility extends far beyond widescreen support.

Players can choose original 4:3 presentation, expanded Hor+ views, Vert+ configurations, ultrawide displays or independent monitors for each cabinet.

Separating Graphics from Display settings allows rendering quality to remain independent of physical display arrangements.

Whether prioritizing original arcade visuals, higher resolutions or performance on modest hardware, players have greater control over individual preferences.

Original widescreen research also continues to benefit other areas of PROJECT OT.

Supporting two independent gameplay views on a single display would have been considerably more difficult without earlier work understanding aspect ratios, projection and rendering behavior.

---

## Bringing Your VR With You

VMU integration adds another personal element to PROJECT OT.

Anyone who spent time customizing Virtuaroids understands how personal those colors and emblems become.

Bringing an existing Dreamcast save into PROJECT OT and seeing a familiar customized VR appear during gameplay remains one of my favorite experiences developing RC2.

### Preserving Existing Saves

Supporting VMUs involved more than opening a save file.

Players needed a straightforward way to import existing data, manage cards, identify custom emblems and assign individual saves.

Preserving original save data remained a priority. Automatic backups provide room to experiment without unnecessarily risking years of personal Virtual-On history.

RC2 supports complete VMU card images alongside individual VMI and VMS save imports.

### Two Players, Two VMUs

Local VS introduced independent VMU assignments for both players.

Two-player Training expanded those requirements further. Each player needed access to individual customization while retaining independent training information.

Seeing two custom emblems appear simultaneously across linked gameplay views brought another familiar part of Virtual-On back to life.

![Independent VMU emblems during two-player Training](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/independent-vmu-emblems-during-two-player-training-378.png)

### Taking Customization Across a Network

LAN VS presented another challenge.

Each player should be able to bring a personal VMU to another station, connect and play regardless of cabinet assignment.

Native VMU support needed to operate alongside existing cabinet communication without interfering with synchronization.

RC2 extends VMU support across every gameplay mode.

| Mode | VMU assignment |
|---|---|
| Solo | Player 1 |
| Training | Player 1 |
| Two-player Training | Independent P1 and P2 |
| Local VS | Independent P1 and P2 |
| LAN VS | Each station's local Player 1 VMU |

Custom colors, personal emblems and familiar Virtuaroids can follow players across gameplay modes.

[VMU setup and customization](https://github.com/hyp36rmax/project-ot/blob/main/docs/multiplayer.md)

---

## More Than Two Screens

Competitive Virtual-On has always had a strong connection to community gatherings and arcade events.

Supporting two players on one PC was an important milestone. Supporting independent displays, dedicated Twin-Stick stations and recognizable player handles brings PROJECT OT closer to recreating those gatherings.

### Player Identity

Station names serve a practical purpose when connecting computers across a network.

Player names serve an entirely different purpose.

Someone watching a match should immediately recognize who's playing.

Local VS supports independent player handles regardless of physical controller assignments. LAN VS uses each station's configured player identity.

![Local VS player names](https://github.com/hyp36rmax/project-ot/raw/d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/local-vs-player-names-236.png)

### Competitive Presentation

Network latency provides useful information during LAN competition.

Player names make recorded matches easier to follow. Independent display configurations allow each station to accommodate different hardware and personal preferences.

Developing these overlays introduced considerations involving readability, viewport dimensions, original game information and positioning across multiple display configurations.

An overlay looking great on a single widescreen monitor might interfere with gameplay when displayed across two smaller views.

Everything needed to remain optional.

Players wanting original arcade presentation can leave additional information disabled. Tournament organizers, streamers and players recording matches can enable individual elements as needed.

![LAN VS name and latency](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/lan-vs-name-and-latency-253.png)

Small details become particularly important when someone else picks up a controller.

---

## Christmas 2026: Release Candidate 2

PROJECT OT RC2 arrived on Christmas Day.

Looking back at RC1, our biggest milestones involved establishing a dedicated Runtime, proper widescreen presentation, Twin-Stick compatibility and linked arcade gameplay.

RC2 has taken us considerably further.

What started as an effort to experience Oratorio Tangram 5.66 on modern hardware has evolved into a platform for competitive play, training, experimentation and arcade preservation.

Each discovery opened another opportunity.

- Expanded field of view led to deeper rendering research.
- Linked cabinet development exposed opportunities for latency optimization.
- Training Mode led to extensive research into character mechanics and frame data.
- Hidden stage discovery led to environmental refinements and collision research.
- Controller development expanded accessibility across generations of Twin-Stick hardware.
- VMU integration brought personal customization across linked gameplay.
- Physical multiplayer testing uncovered challenges difficult to reproduce through software alone.

Much of PROJECT OT's direction has been shaped by actually playing Virtual-On.

Experiencing problems firsthand, investigating unexpected behavior and developing solutions based on real player needs.

![RC2 release](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/rc2-release-383.png)

![RC2 release](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@d22646013426a1c8b514e02aed14b3f4003bebfc/assets/journals/development/rc2-release-227.png)

### A Personal Milestone

There's something incredibly satisfying about connecting two sets of Twin-Sticks, loading customized Virtuaroids and playing Oratorio Tangram across two displays.

Especially considering where this project started.

Many hours went into understanding why something didn't work, why an improvement introduced another problem or why original arcade hardware behaved differently than expected.

Sometimes several days of research resulted in a remarkably small change.

Other times an unexpected discovery opened an entirely new area of development.

Through all of it, playing Virtual-On remained my favorite part.

Hopefully PROJECT OT gives longtime players another reason to bring out their Twin-Sticks and introduces a new generation of players to Oratorio Tangram.

**Merry Christmas, Virtual-On fans.**

[PROJECT OT RC2: December 25, 2026](https://github.com/hyp36rmax/project-ot/releases/tag/v0.8.0-rc.2)

---

## December 28, 2026: Community Feedback & Controller Refinements

Within days of releasing RC2 over Christmas, members of our VOOT community were already sharing controller configurations and identifying areas where we could improve.

ChexGuy brought up something straightforward. Why should someone have to assign an unwanted action to a button they don't use?

Zaarock suggested an optional way to prevent accidental jumps while rotating with a gamepad.

Both made sense.

We expanded Traditional Gamepad customization, reorganized YOUR CONTROLS and introduced dedicated Special assignment for supported Virtuaroids.

Alongside these changes, we continued investigating performance during Local VS and 2P Training, identifying opportunities to reduce unnecessary processing and improve communication between gameplay instances and our Training tools.

Much of this work came directly from people playing VOOT.

---

## Moving Forward

### Beyond RC2

Future development will continue focusing on:

- Competitive responsiveness and consistent frame delivery.
- Performance headroom across lower-end hardware.
- Expanded Training Mode and frame data knowledge.
- Broader controller and arcade hardware compatibility.
- Continued exploration of original game data.
- Asset and model research tools.
- Direct gameplay and latency comparisons against original NAOMI hardware.

There is still plenty to discover.

My ambition remains to provide a dependable Virtual-On experience suitable for casual play, dedicated enthusiasts, community gatherings and competitive tournaments.

PROJECT OT will always be a passion project.

Appreciating what SEGA accomplished with Oratorio Tangram and exploring how far such an incredible arcade game can go on modern hardware continues to drive development.

**Built for Virtual-On fans, by a Virtual-On fan.**

**Preserve gameplay. Expand Runtime. Improve player experience.**

— HYP36RMAX

---

[Development Journal](development-history.md) · [Engineering & Technical Journal](technical-journal.md) · [Secret Arena Research](secret-arena-research.md)
