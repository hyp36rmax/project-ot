# Troubleshooting PROJECT OT

Check the package version and [Known Issues](known-issues.md), then try the relevant steps below.

## The application does not start

Use the complete package and its [Microsoft prerequisites](getting-started.md#microsoft-prerequisites). Keep the exact error message. Do not mix files from older installations or copy unrelated system DLLs.

## The game will not start

Check the required game/firmware revision and placement against the package instructions. Missing files, incompatible data and integrity errors need different fixes. Do not post game archives in issues.

## Controller inputs are missing or cross players

Open **Settings → Controllers**, confirm the player/profile, release inputs and reclaim a reconnected ambiguous device. Use Test Controls for both players. One physical device cannot belong to both. See [Controller Setup](controllers.md).

## Traditional Gamepad shortcuts

| Symptom | What to check |
|---|---|
| An unwanted shortcut activates Center Weapon | [Unassign](controllers.md#unassign-button-mappings) only that binding and save. Left Weapon + Right Weapon still activates Center Weapon. |
| Jump activates while turning | Enable [Jump Suppression During Rotation](controllers.md#jump-suppression-during-rotation) for that player. |
| Cypher does not transform with a dedicated button | [Assign Special](controllers.md#special-button-assignment) under **YOUR CONTROLS → Weapons**, then save. Special starts unassigned. |

## Display or audio looks wrong

| Symptom | Try this |
|---|---|
| Local VS Layout missing | Set **Session → Local VS**, **Display Mode → Single Display**, then choose 16:9 or 21:9 with Borderless Windowed or Desktop Fullscreen. [Layout examples](display.md#one-monitor) |
| Wrong player on each monitor | Extend your Windows desktop. Use **Identify Displays**, then **Swap Displays**. Choose **Revert** if placement looks wrong. |
| Picture looks squeezed or cropped | Check Aspect Ratio under **Display**. Check **Rendering Quality** under **Graphics** separately. Restart for launch-only changes. |
| Speaker test works but gameplay stays silent | Check Master Volume, Mute and Windows output. Local VS uses one shared gameplay output. [Audio setup](audio.md) |

## VMU or custom VR missing

Open **Settings → Gameplay → Open Save Folder**. Check your card file or matching VMI/VMS pair. Choose **Refresh VMU Library** and assign your card before launching. Each LAN station uses **Player 1 VMU**. Choose [CUSTOM LOAD](multiplayer.md#load-a-custom-vr) again at character select.

## Training overlay missing

Resume combat first. Overlays stay hidden during setup and pause. Press **F4** to cycle back to Compact. In 2P Training, check your own side. Perform an attack to populate [frame data](training-and-arenas.md#read-your-inputs-and-frames).

## LAN stations cannot connect

1. Confirm matching packages/data and the intended local network.
2. Check **Network Settings → Discovery Visibility**. With multiple adapters, use the address on your shared LAN. Check USB Ethernet drivers if wired and wireless results differ.
3. Confirm devices may communicate. Guest networks or wireless client/AP isolation can prevent it; router controls vary.
4. Review permissions for this installed application while keeping Windows security enabled.
5. Try [Direct Connect](lan-vs.md#direct-connect), or Ethernet on both PCs if Wi-Fi is inconsistent.

If Network Check stalls or shows `0xB002`, cancel on both PCs and check [LAN compatibility](known-issues.md#lan-vs) before retrying.

## Reporting a problem

Press **F12** for [Feedback & Diagnostics](feedback.md). Use the matching issue form with version, Windows version, mode, hardware, steps, expected/actual result and a short redacted error. Remove personal paths, station names, addresses and credentials. Never attach ROMs, BIOS, saves or complete private diagnostics/configuration folders. If cleanup stalls, retain the message before launching another copy.
