# Audio output, volume and speaker tests

Open **Settings → Audio** and choose Solo or Local VS. Start at a comfortable listening level before testing speakers.

## Choose an output and level

**System Default** follows the Windows default output for configuration and tests. A named output selects that device for the test path. Use **Master Volume** and **Mute** for the selected session's preferences; these do not change Windows system master volume.

With a controller, Confirm enters volume editing, Up/Down adjusts the level, and Confirm or Back finishes editing. Mouse and keyboard adjustment are also available.

A fresh package starts at **100% Master Volume, Mute Off**. Explicit saved preferences remain respected. Volume and mute use the existing game-session audio policy, without extra amplification.

**Current endpoint-routing limit:** named endpoint and Separate Audio configuration do not establish independent live-cabinet output routing. Local VS retains its qualified shared-output path. Speaker/channel routing and audible RC acceptance still need physical checks.

## Speaker Test

Choose an enabled left or right test and listen for the expected physical speaker. The chime is separate from gameplay sound and can run without a game. A test-only mute bypass does not unmute the game or Windows. Report test silence separately from gameplay silence.

## Local VS and saved settings

**Shared Audio** has common output/volume preferences. **Separate Audio** offers player-specific preferences where enabled, subject to the routing limit above. There are no independent music, announcer or weapon-effect controls.

Valid changes save automatically for each mode; wait for the saved status. An unavailable saved output falls back to System Default. Recheck it after reconnecting devices. Use Restore Defaults for the current Audio settings when offered. Keep any load/save error message rather than deleting the configuration directory.

See [Troubleshooting](troubleshooting.md) for silent output.

![Solo audio with Master Volume at 100%, Mute Off and left and right speaker tests](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@e25d6970e1c4bb29c18d55d6292f501fe7c5af65/assets/rc2/guide-audio.png)

**Solo: Speaker Test** lets you check left and right channels separately. This example uses System Default with Master Volume at 100% and Mute Off.
