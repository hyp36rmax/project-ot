# PROJECT OT: VO EXPERIENCE | RC2 Hotfix

**v0.8.1-rc.2 · Windows x64**

Playing VOOT on a 4K display at 150% Windows scaling could put Frame Data on another monitor. Lower resolutions with higher scaling could trigger it too. This hotfix keeps Training overlays with each player and separates Rendering Quality from Windows scaling.

## Display and Training

- Frame Data, Frame Meter, Input History, Input Rhythm and VMU follow each player’s view in Solo and 2P Training. This covers side by side, stacked and dual displays.
- Move a Windowed session between monitors or resize it while keeping your selected aspect ratio. Pause menus follow along when you drag, resize, maximize or restore.
- Borderless fills your assigned display. Fresh installs start on your primary display.
- To switch between Borderless and Windowed during a match, open **Settings > Display**, choose a mode and select **Resume**.

## Rendering

- Fixed a black bar along the bottom of character select.
- Corrected filtering artifacts around targeting reticles, HUD elements, text and 2D artwork. Linear filtering remains available for 3D gameplay.

## Quality of Life

### Live Graphics Settings

Pause a match and open **Settings > Graphics**. Adjust Rendering Quality, VSync, Texture Filtering or Anisotropic Filtering. Select **Resume** to apply changes without restarting your match.

![Graphics settings showing High 1080p and Use Cabinet Settings for VSync, Texture Filtering and Anisotropic Filtering](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@e030f549b9423707acd5fbeba634196c9d53c8af/docs/releases/v0.8.1-rc.2/live-graphics.png)

*Fresh installs use High (1080p). VSync, Texture Filtering and Anisotropic Filtering default to Use Cabinet Settings.*

### Update Notifications

When a newer public release is available, select **Update Available** below Settings and Exit on the Title screen. Check your current version, available version and release type. Select **Open GitHub Releases** to visit the release page.

![Expanded Update Available banner with current version, new release, release type and GitHub Releases link](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@e030f549b9423707acd5fbeba634196c9d53c8af/docs/releases/v0.8.1-rc.2/update-available.png)

*Example notification showing an upgrade from v0.8.0-rc.2 to v0.8.1-rc.2.*

PROJECT OT checks GitHub once at startup when connected to the internet. No background polling or automatic downloads.

## Installation

1. Back up your VMU saves and extract `ProjectOT-v0.8.1-rc.2-Windows-x64.zip` into a new writable folder.
2. Place your compatible `vonot.zip` and `naomi.zip` in `data/`. Leave both compressed.
3. Launch `ProjectOT.exe`. Hold Start and follow the controller prompts.
4. Refresh your VMU library under **Settings > Gameplay** and assign your cards.

**LAN VS:** Use matching v0.8.1-rc.2 builds on both PCs. Wired Ethernet recommended for competitive play.

## Community Acknowledgments

Special thanks to **SDK.05** for reporting the scaling and Training overlay issues. Photos and display settings helped reproduce both problems.

Thanks to everyone testing RC2 and sharing feedback.

**Built for Virtual-On fans, by a Virtual-On fan.**
