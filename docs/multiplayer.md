# Multiplayer and custom VR saves

[Overview](../README.md) · [Controls](controllers.md) · [Arena inputs](training-and-arenas.md)

## Set up player names

Open **Settings → Network → Player Identity**. Player 1 Name uses your saved name when available. The defaults are Player 1 and Player 2. Station Name identifies the machine in the network setup. Changing controllers leaves player names assigned to their player slots.

| Setup | Name shown | VMU to assign |
|---|---|---|
| Local VS, first view | Player 1 Name | Player 1 |
| Local VS, second view | Player 2 Name | Player 2 |
| LAN VS, either cabinet | That PC’s Player 1 Name | That PC’s Player 1 |

![Network settings with separate Player 1 Name, Player 2 Name and Station Name fields](https://fastly.jsdelivr.net/gh/hyp36rmax/project-ot@27e6f6b6a015308d8b8ef1650b1562f4d9cc7f90/assets/rc2/player-identity.png)

## Local VS

Check both controllers and [choose a layout](display.md#single-display-and-dual-display-vs) before selecting **Local VS** at Title. Assign a different card to each player if both want to load custom VRs.

## LAN VS

1. Put both PCs on the same local network. Use matching builds and game revisions. Each PC needs its own installation and game files.
2. On each PC, set a distinct Station Name, enter Player 1 Name and assign the local card to Player 1.
3. Choose **LAN VS** at Title. On [Match Board](lan-vs.md#match-board), choose **Join** to receive challenges. Select an available opponent and confirm to send a challenge.
4. If discovery is unavailable, use **Direct Connect**. On one station choose **Host**. On the other enter the host address, save it and choose **Join**.
5. Accept the invitation and select **Ready** on both stations. Follow the arcade prompts. Each PC controls its own display during play.

When the stations exchange roles, keep the same local Player 1 assignment. VMU files stay on their own machines. A station playing as the second cabinet still uses its local Player 1 card.

## Load a custom VR

1. Back up your save. Choose **Settings → Gameplay → Open Save Folder**. Copy your BIN or VMU card image into `VMU Saves`. For individual saves, place matching VMI and VMS files together in `VMU Saves`.
2. Open **Settings → Gameplay** and choose **Refresh VMU Library**. Assign the card to **Player 1 VMU** or **Player 2 VMU** before starting a new session.
3. At arcade character select, highlight **CUSTOM LOAD** and confirm. In **Customize Data Select**, wait for the record names and choose the intended VR.
4. Check the custom colors, name and emblem during combat. Press F9 to change the overlay size or hide it.
5. When a returning challenger reaches character select, use **CUSTOM LOAD** again. The saved card assignment persists. The game can still ask you to choose a record.

A card can contain several VR records. A save icon alone does not confirm which record is active. If the VR is missing, check for a complete customization record, verify the player assignment and start a fresh session. Leave the library in place until the game closes and any pending save is resolved.

![2P Training with separate P1 and P2 VMU emblems in stacked views](https://fastly.jsdelivr.net/gh/hyp36rmax/project-ot@27e6f6b6a015308d8b8ef1650b1562f4d9cc7f90/assets/rc2/vmu-emblems.png)

## Player Name and Network Ping

Both switches default to Off under **Display**. Player Name sits at the upper left of the player’s view and moves below Display or FPS when either diagnostic is visible. Network Ping sits at the upper right in LAN VS and reports round-trip time in milliseconds. It stays hidden without a valid measurement.

Both widgets are hidden in Solo, Training and menus. Local VS never shows a network ping.

## If a match stalls

Check that both installations use the same Runtime selection. On a PC with both Ethernet and Wi-Fi, confirm the address belongs to the interface connected to the other station. Cancel the session on both sides before retrying. Use Direct Connect to distinguish discovery trouble from a failure after both players are ready.
