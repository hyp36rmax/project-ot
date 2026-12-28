# Controllers and display shortcuts

[Player guides](README.md) · [Player names](multiplayer.md#set-up-player-names)

Hold **Start** on your controller at Title. Release, then tap **Start** again when prompted. Claim each device separately for Local VS and 2P Training. P1 can also use a keyboard. P2 needs a separate physical controller.

Open **Settings → Controllers**. Select **Player 1** or **Player 2**, confirm assignment, then choose **Control Type** and **Controller Profile**. You can mix gamepads and Twin-Sticks or use two matching controllers.

## Choose a profile

| Setup | Menu choice | How to play |
|---|---|---|
| Modern gamepad | Gamepad → Arcade Gamepad | Use both analog sticks like arcade levers. |
| Traditional gamepad | Gamepad → Console Gamepad | For D-pad movement, bind ↑ ↓ ← → to Move Up, Down, Left and Right. Assign up to two inputs per action. |
| Arcade hardware | Twin Sticks → matching profile | Choose your stick or adapter. For a custom PCB, check right-lever directions before play. |
| Keyboard | Keyboard | Check P1 bindings. Enter supplies arcade Start. |

| Arcade Gamepad | Console Gamepad |
|---|---|
| ![Arcade Gamepad bindings for both analog sticks](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-arcade-pad.png) | ![Console Gamepad movement, turn and action bindings](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-console-pad.png) |

Use **Button Mapping** for editable inputs and **Analog Configuration** for calibration and dead zones. Xbox and compatible XInput pads support both gamepad layouts. Use a compatible XInput setup with PlayStation controllers.

## Traditional Gamepad

Choose **Game Pad (Traditional)** under **Settings → Controllers**. **YOUR CONTROLS** groups actions into Movement, Turn Action and Weapons. Select Primary or Alternate within each tile to edit that binding independently.

### Unassign Button Mappings

![Center Weapon Alternate shown as Unassigned](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/unassign.png)

| Input | Action |
|---|---|
| Gamepad X | Unassign |
| Delete / Backspace | Unassign |
| Mouse | Clear |

Select a Primary or Alternate binding, choose **Unassign**, then **Save Changes**.

If you prefer LB and RB for Left Weapon and Right Weapon, you can remove your dedicated LT + RT Center Weapon assignment. Pressing LB and RB simultaneously will continue to activate Center Weapon.

### Jump Suppression During Rotation

![Jump Suppression During Rotation enabled](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/rotation.png)

| Setting | Behavior |
|---|---|
| Off (Default) | Jump and rotation remain independent. |
| On | Jump is suppressed while rotating in either direction. |

Normal Jump behavior resumes once rotation ends. Configure independently for P1 and P2.

### Special Button Assignment

Assign Special through **YOUR CONTROLS → Weapons → Special**.

Cypher players can transform with a single button press. Availability depends on your selected Virtuaroid.

Special defaults to Unassigned.

![Traditional Gamepad dashboard with Special assigned to RB](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@941eb064f25ba61c7fab04c1f180bd2e7e8235d6/docs/releases/v0.8.2-rc.2/special.png)

## Twin-Sticks

| Profile | Special | Quick Message |
|---|---|---|
| HORI | Tap Back or Start | Hold A with the left lever during the intro |
| Tanita | Tap Square or Start | Hold Select with the left lever during the intro |

Choose **Custom / Brook / PCB Twin-Stick** for custom wiring. Some boards report right-lever directions as face buttons. Verify all four directions before mapping weapon inputs.

![Custom twin-stick profile showing both lever mappings](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-twin-stick.png)

### Reflex Adapt and Raphnet

| Original hardware | Reflex Adapt | Raphnet |
|---|---|---|
| Saturn Twin-Stick | Reflex Adapt Saturn Twin-Stick | Raphnet Saturn Twin-Stick |
| Dreamcast Twin-Stick | Reflex Adapt Dreamcast Twin-Stick | Raphnet Dreamcast Twin-Stick |
| Saturn Control Pad | Reflex Adapt Saturn Pad | Raphnet Saturn Gamepad / 3D Pad |
| Saturn 3D Control Pad | Reflex Adapt 3D Pad | Raphnet Saturn Gamepad / 3D Pad |
| Dreamcast Controller | Reflex Adapt Dreamcast | Raphnet Dreamcast |

Raphnet uses one profile for both Saturn pads. Reflex Adapt gives each pad its own layout. Use XInput mode for Reflex Adapt Twin-Sticks.

**Dreamcast pad tip:** Reflex Adapt uses D-pad movement and analog turning. Raphnet uses analog movement and D-pad left/right for turning.

## Test Controls

Open **Test Controls**. Move each lever separately, press both weapons together, then release everything. Check for neutral inputs. Repeat with P2 and confirm each controller affects only its own player. Choose **Stop Test** when finished.

![Test Controls with P1 at neutral and Stop Test highlighted](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-test-controls.png)

## Keyboard shortcuts

| Key | Function |
|---|---|
| Esc | Open the operator menu during play |
| F4 | Cycle Training overlay views through Off |
| F6 | Cycle aspect ratio in Solo, Training and LAN VS |
| F7 | Show or hide display information |
| F8 | Show or hide FPS |
| F9 | Cycle VMU overlay through Off, Compact and Enhanced |

F7 and F8 apply to both Local VS views. On LAN, each station controls its own display.

## Display setup

Choose [Local VS layouts](display.md#single-display-and-dual-display-vs) before starting a match. Use [Graphics](display.md#graphics) for Rendering Quality and VSync.
