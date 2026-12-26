# LAN VS over Ethernet or Wi-Fi

**Wired Ethernet recommended for competitive play.** Wi-Fi supported. Connection quality depends on network hardware, adapter drivers and wireless conditions. Use matching RC2 builds and Runtime selections on both PCs.

## Before you connect

1. Connect both PCs to the same local network. Each needs its own [installation](getting-started.md).
2. Claim **Player 1** on each PC. Under **Settings → Network**, enter your **Player 1 Name** and a distinct **Station Name**.
3. Under **Settings → Gameplay**, assign your own **Player 1 VMU**. Each station keeps its local player and card when cabinet roles change. Enable [hidden VRs](gameplay.md#unlock-hidden-characters) on both PCs for matching access.
4. Open **Settings → Display** for **Player Name** and **Network Ping**. Both default to Off.

## Match Board

Choose **LAN VS** directly from Title. Discovery starts on entry.

![RC2 Match Board showing Station1 available and Station2 and Station3 in a match](https://fastly.jsdelivr.net/gh/hyp36rmax/project-ot@57674ee2ca26dbbbdfa4bc0434ea6afd2d74a44a/assets/rc2/lan-match-board-live.png)

Choose **Join** to receive invitations. Here, Station1 shows **Joined · Available**. Station2 and Station3 show **In Match**. Wait until an opponent becomes available before sending a challenge.

No stations listed? Check **Network Settings → Discovery Visibility** on each PC.

![Network Settings with Discovery Visibility turned on](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@e25d6970e1c4bb29c18d55d6292f501fe7c5af65/assets/rc2/guide-lan-vs.png)

1. Select an available opponent. Press **Enter** or controller Confirm to challenge. With a mouse, click once to highlight and double-click to challenge.
2. Your opponent chooses **Accept**. Both players choose **Ready**.
3. Follow arcade prompts. For a saved VR, choose [CUSTOM LOAD](multiplayer.md#load-a-custom-vr). For stage shortcuts, see [secret arena inputs](training-and-arenas.md#secret-arena-inputs).

![Match Board showing compatibility confirmed and Ready selected](https://fastly.jsdelivr.net/gh/hyp36rmax/project-ot@27e6f6b6a015308d8b8ef1650b1562f4d9cc7f90/assets/rc2/lan-ready.png)

Challenging an available opponent also joins the board. Busy or incompatible stations cannot accept challenges.

## Direct Connect

If discovery misses your opponent, open **Direct Connect** on both PCs.

![Direct Connect with Host, Join and IP options](https://cdn.jsdelivr.net/gh/hyp36rmax/project-ot@a8d39d8f79327238f5b8c491ab2225aaf5430a69/assets/rc2/setup-direct-connect.png)

| Host PC | Joining PC |
|---|---|
| Choose **Host**. Share your LAN address with your opponent and leave the waiting screen open. | Choose **IP**, enter the host's LAN address, choose **Save**, then **Join**. |

Host accepts the invitation. Both players choose **Ready**. Direct Connect still requires compatible installations and [Windows network access](network-access.md).

## During combat

Press **F6** to cycle aspect ratio on your own PC. Your opponent keeps their own view. **Network Ping** shows round-trip time in milliseconds when a valid measurement exists. [Player names and ping](multiplayer.md#player-name-and-network-ping) · [LAN combat example](../README.md#lan-vs-local-network-multiplayer)

## Finish a session

Linked gameplay can continue while a menu stays open. Coordinate with your opponent. Choose **Return to Menu → Return to Title** to end play. After cleanup, use **Back** on Match Board to leave LAN VS.

[Connection troubleshooting](troubleshooting.md#lan-stations-cannot-connect) · [Compatibility](known-issues.md#lan-vs) · [RC1 validation history](validation-history.md)
