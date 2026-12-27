# Display settings and Hor+ widescreen

From Title, open **Settings → Display**. Set **Session** to **Local VS** for two players on one PC. Choose **Solo** for a single gameplay view.

## Single Display and Dual Display VS

### One monitor

1. Choose **Display Mode → Single Display** and select your monitor.
2. Set **Presentation Mode** to **Borderless**.
3. Under **Arrangement & Fit**, choose **Aspect Ratio**. This sets the shape of the whole shared picture. With automatic sizing, PROJECT OT uses your monitor’s aspect ratio.
4. At **16:9** or **21:9**, select **Local VS Layout**. Choose **Stacked Hor+** or **Side by Side Vert+**. You can also use the two split icons above **Aspect Ratio**.
5. Choose **Keep** when prompted. Check both player areas in the preview before starting Local VS.

| Shared aspect ratio | Stacked | Side by side | Layout choice |
|---|---|---|---|
| 4:3 | P1 above P2 | — | Fixed |
| 16:9 | Hor+ | Vert+ | Both |
| 21:9 | Hor+ | Vert+ | Both |
| 32:9 | — | P1 left, P2 right | Fixed, two 16:9 views |

**Stacked Hor+** gives each player a wider horizontal field of view. **Side by Side Vert+** keeps the players next to each other and shows more above and below each VR. P1 takes the top or left view. P2 takes the bottom or right view.

| 16:9: Stacked Hor+ | 16:9: Side by Side Vert+ |
|---|---|
| ![16:9 Stacked Hor+ preview with P1 above P2](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-stacked.png) | ![16:9 Side by Side Vert+ preview with P1 left and P2 right](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-side-by-side.png) |
| **21:9: Stacked Hor+** | **21:9: Side by Side Vert+** |
| ![21:9 Stacked Hor+ selected under Local VS Layout](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-wide-layout.png) | ![21:9 Side by Side Vert+ preview](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-wide-side.png) |

These previews use a 16:9 Samsung display. Selecting 21:9 fits a wider picture inside that screen. On a 21:9 monitor, choose 21:9 to fill it.

**Missing Local VS Layout?** Check Session, Display Mode and Aspect Ratio. At 4:3 and 32:9 the arrangement stays fixed. **Windowed** fits the picture to a window and skips the layout selector.

![Local VS on one 32:9 display with P1 and P2 side by side](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@e25d6970e1c4bb29c18d55d6292f501fe7c5af65/assets/rc2/guide-display.png)

**32:9:** Two 16:9 player areas share one super ultrawide monitor.

### Two monitors

1. In Windows, extend your desktop across both monitors. Duplicate mode mirrors one picture.
2. Under **Settings → Display**, set **Session** to **Local VS** and **Display Mode** to **Dual Display VS**.
3. Use **Identify Displays** to match screen numbers. Assign **Player 1 Display** and **Player 2 Display** to different monitors.
4. Set **Player 1 Aspect Ratio** and **Player 2 Aspect Ratio** independently. Use **Swap Displays** to trade sides.
5. Choose **Borderless**. Check both assignments and choose **Keep**.

![Dual Display VS with independent P1 and P2 monitor and aspect assignments](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-dual-display.png)

**Dual Display VS:** This setup assigns P1 to a 2560 × 1440 display and P2 to a 5120 × 1440 display. Both player views use 16:9 here. Set each aspect independently to suit your monitors. [See both player views during combat](local-vs.md#dual-display-vs-in-combat)

## Aspect ratio and quality

Original **4:3** keeps arcade framing. **Hor+** expands horizontal coverage without stretching the picture. A shared screen's aspect ratio, each player's view and internal rendering resolution describe different things.

## Graphics

Pause the match and open **Settings → Graphics**. Adjust **Rendering Quality**, **VSync**, **Texture Filtering** or **Anisotropic Filtering**. Select **Resume** to apply changes without restarting the match.

For **Rendering Quality**, choose Original 480p, Performance 720p, High 1080p, Ultra 1440p or 4K 2160p. Fresh installs use High 1080p and **Use Cabinet Settings** for VSync and both filtering options. If two views slow down play, try a lower rendering quality first.

![Graphics settings with High 1080p selected, VSync and filtering options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-graphics.png)

## During a match

| Shortcut | Action |
|---|---|
| F6 | Cycle aspect ratio in Solo, Training or LAN VS. Each LAN station controls its own view. Choose Local VS layouts before starting. |
| F7 | Toggle display information. |
| F8 | Toggle FPS. |

F7 and F8 cover both Local VS views. Under **Settings → Display → OSD**, toggle **Player Name** and **Network Ping** independently. Both default to Off. Names appear in Local VS and LAN VS. Ping appears only in LAN VS with a valid measurement. [Set player names](multiplayer.md#set-up-player-names)

## Save and recover

Solo and Local VS save preferences separately. When prompted, choose **Keep** within 15 seconds. **Revert** or timeout restores your previous plan. Restart your session for launch-only changes.

If a saved display disappears, return to Title, check Windows display settings and select an available monitor. Keep your preferences and note any error before [troubleshooting](troubleshooting.md#display-or-audio-looks-wrong).

[Player guides](README.md) · [Local VS](local-vs.md) · [RC1 validation history](validation-history.md)
