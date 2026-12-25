# Display settings and Hor+ widescreen

Open **Settings → Display** at Title. Choose the session, arrangement, monitors, aspect ratio and rendering quality before starting play.

## Aspect ratio and quality

Use original **4:3**, primary modern **16:9**, or supported **21:9** and **32:9** presentation. Hor+ preserves the original vertical framing while showing more world horizontally, rather than stretching the picture.

Rendering Quality offers **Original 480p**, **Performance 720p**, **High 1080p**, **Ultra 1440p** and **4K 2160p**. High is the default. Internal rendering quality is separate from Windows desktop resolution; choose a setting that runs consistently on your PC.

## Single Display and Dual Display VS

**Single Display** is the default for Solo and Local VS. Local VS gives both players independent views on one monitor. This candidate resolves Automatic and explicit selections through the same effective-aspect layout policy without rewriting Automatic in saved settings.

| Effective shared-output aspect | Player arrangement |
| --- | --- |
| 4:3 | P1 top, P2 bottom |
| 16:9 | P1 top, P2 bottom |
| 21:9 | P1 top, P2 bottom |
| 32:9 | P1 left, P2 right |

This describes the qualified borderless planner; the existing windowed fallback retains its fitted presentation. Development Single Display and Dual Display testing is established, while selected first-frame and recovery checks on the exact corrected RC remain open. See [Known Issues](known-issues.md#display).

**Dual Display VS** gives each Local VS player a separate physical monitor. Assign both displays, use **Identify** to locate them and **Swap Screens** where offered to exchange player placement. Windows display duplication does not provide independent player views.

## Validation History

Original 4:3 and Hor+ 16:9 presentation were physically accepted during development. Single Display and Dual Display VS, independent player views and monitor placement were physically tested. Borderless/fullscreen behavior and Alt+Tab recovery were tested within the accepted configurations.

DISPLAY-REG01 recorded **173 automated PASS** checks for explicit and Automatic layout equivalence. HITFX native replay recorded **295 checks PASS across 20 aspect/render-height combinations**; **68 native visual comparisons remained unchanged** in RC qualification. Replay and configuration checks do not certify live first-frame output or every physical hardware combination.

The final corrected RC did not repeat the complete physical cycle. Selected saved-aspect first-frame checks, monitor/DPI/disconnect recovery and higher-resolution live HITFX coverage remain open. Physical display resolution, internal render height and selected aspect ratio are separate values; the replay matrix is not a claim that every combination is exposed by the product. See [validation history](validation-history.md).

## Save and recover

Solo and Local VS keep separate preferences. Edits save automatically; changes needing confirmation show **Keep/Revert** for 15 seconds. Keep saves the plan; Revert or timeout restores the previous plan. Start a new session to use saved launch changes—confirmation does not move a running game.

Check the fallback arrangement if a saved monitor is missing. Return to Title before changing cables or desktop topology. If recovery fails, retain the message and use [Troubleshooting](troubleshooting.md); do not delete all preferences.

![Display Settings showing Solo, 16:9 and Ultra 1440p](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@765f9192abbd1eb33eac36ebbe25d03b9c1e1537/assets/screenshots/display-settings.png)

Solo Display Settings with 16:9, Ultra 1440p and Borderless Windowed selected. The configuration view does not establish the runtime presentation or physical acceptance.
