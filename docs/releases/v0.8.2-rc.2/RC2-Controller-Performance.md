# PROJECT OT: VO EXPERIENCE | v0.8.2-rc.2

**RC2 Controller & Performance Update · Windows x64**

## Traditional Gamepad

- **Unassign:** Clear individual Primary or Alternate bindings with Gamepad X, Delete, Backspace or Clear. LW + RW still activates Center Weapon.
- **Jump Suppression During Rotation:** Prevent accidental jumps while turning. Off by default. Configurable independently for P1 and P2.
- **Special:** Assign a dedicated button to transform Cypher with one press. Unassigned by default.
- **YOUR CONTROLS:** Reorganized into Movement, Turn Action and Weapons. Primary and Alternate bindings now share each action tile.

### Unassign Button Mappings

![Center Weapon Alternate shown as Unassigned](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/unassign.png)

### Jump Suppression During Rotation

![Jump Suppression During Rotation enabled](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/rotation.png)

### YOUR CONTROLS & Special Button Assignment

![Traditional Gamepad YOUR CONTROLS with Special assigned to RB](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/special.png)

Original Twin-Stick, Arcade Gamepad and keyboard behavior remain unchanged.

## Local VS and 2P Training

- One taskbar icon and one Alt+Tab entry, even on dual displays.
- Improved communication between Flycast Lean VOOT and PROJECT OT Experience through shared memory.
- Fixed intermittent Training telemetry write failures.
- Removed redundant display layout requests during gameplay.

### Performance Improvements

| Measurement | Previous | Updated | Reduction |
|---|---:|---:|---:|
| Local VS Experience host CPU time | 1,109 ms | 578 ms | **48%** |
| 2P Training Experience host CPU time | 922 ms | 563 ms | **39%** |

*Measured during matched 20-second development tests at 1080p Borderless. Results represent Experience host CPU time, independent of total system CPU usage, gameplay FPS and input latency.*

## All Modes

- Reduced delays associated with shutting down Title screen video when transitioning into gameplay across Solo, Local VS, LAN VS and Training.

## Installation

1. Back up your VMU saves and extract `ProjectOT-v0.8.2-rc.2-Windows-x64.zip` into a new writable folder.
2. Place your compatible `vonot.zip` and `naomi.zip` in `data/`. Leave both compressed.
3. Launch `ProjectOT.exe`. Hold Start and follow on-screen controller prompts.
4. Refresh your VMU library under **Settings > Gameplay** and assign your cards.

**LAN VS:** Use matching v0.8.2-rc.2 builds on both PCs. Wired Ethernet recommended for competitive play.

## Community Acknowledgments

Special thanks to our VOOT Discord community for testing and providing feedback.

- **ChexGuy:** Button mapping and Unassign functionality.
- **Zaarock:** Jump Suppression During Rotation.

**Built for Virtual-On fans, by a Virtual-On fan.**
