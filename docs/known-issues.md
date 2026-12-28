# PROJECT OT: Compatibility & Troubleshooting

**Controller & Performance Update · v0.8.2-rc.2** · [Current release notes](releases/v0.8.2-rc.2/RC2-Controller-Performance.md)

**RC2 · v0.8.0-rc.2** · [Player guides](README.md) · [Troubleshooting](troubleshooting.md) · [RC1 archive](known-issues-v0.5.0-rc.1.md)

## Controllers

If a controller works in menus but stops responding in combat, return focus to PROJECT OT. Open **Settings → Controllers** and check player assignments. After reconnecting a device, reclaim it if ownership looks wrong.

In **Test Controls**, check both lever directions, simultaneous inputs and button releases for each player. Hardware revisions, USB adapters and custom PCB wiring can change input mappings. See [controller setup](controllers.md).

## Display

For Local VS on one display, choose **16:9** or **21:9** with Borderless Windowed or Desktop Fullscreen to switch between **Stacked Hor+** and **Side by Side Vert+**. At 4:3, players stack vertically. At 32:9, players sit side by side. [Compare layouts](display.md#single-display-and-dual-display-vs)

After changing monitors, check both player views before choosing **Keep**. Choose **Revert** if placement looks wrong. Restart your session for launch-only changes. In LAN VS, press **F6** to change aspect ratio independently on each PC. See [display settings](display.md).

## Audio

Fresh installs start at 100% Master Volume with Mute off. Check volume before testing. After reconnecting speakers or a headset, review Windows output settings and run **Test Left** and **Test Right** speaker tests under [Audio](audio.md).

Local VS shares one gameplay output. **Separate Saved Tests** lets you check speaker channels for each player independently.

## LAN VS

**Wired Ethernet recommended for competitive play.** Wi-Fi supported. Connection quality depends on network hardware, adapter drivers and wireless conditions. Use matching RC2 builds and Runtime selections on both PCs.

- **Station missing?** Try [Direct Connect](lan-vs.md#direct-connect). Check Windows permissions on both PCs.
- **Network Check stalls or shows `0xB002`?** Cancel on both PCs. If Ethernet and Wi-Fi are both active, confirm each station uses an address on your shared network. Check [session setup](multiplayer.md#if-a-match-stalls) before retrying.

## Windows network authorization

On a trusted private network, verify application name and executable path before allowing access. Keep Windows Firewall enabled. Avoid broad exceptions. See [Windows network access](network-access.md).

## Menus, recovery and exit

Linked play can continue while a menu stays open. Coordinate pauses and exits with your opponent. **Global Exit** can close other PROJECT OT copies in your Windows session. End each session normally before confirming Exit at Title.

## Unsupported features

RC2 does not offer Internet Netplay, rollback, spectator mode or gameplay-triggered rumble.

## Reporting issues

Press **F12** for [Feedback & Diagnostics](feedback.md). Include play mode, controller profiles, player assignments, display layout and steps to reproduce. For audio issues, note whether silence affects speaker tests, gameplay or both.

## Release history

[v0.8.2-rc.2 Controller & Performance Update](releases/v0.8.2-rc.2/RC2-Controller-Performance.md) · [v0.8.1-rc.2 Hotfix](releases/v0.8.1-rc.2/RC2-Hotfix.md)

[RC2 release notes](../RELEASE-NOTES.md) · [Local VS input timing and frame pacing](../README.md#local-vs-input-timing-and-frame-pacing)

[RC1 release notes](../RELEASE-NOTES-v0.5.0-rc.1.md) · [RC1 known issues](known-issues-v0.5.0-rc.1.md) · [RC1 validation history](validation-history.md)
