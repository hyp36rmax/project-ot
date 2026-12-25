PROJECT OT — VO EXPERIENCE
Release Candidate 2 | v0.8.0-rc.2 | Windows x64

QUICK START

1. Extract everything into a new writable folder. Keep the supplied files together. Do not mix files from different builds.
2. Install Microsoft.NETCore.App x64 10.0.15 or a later compatible .NET 10 patch and the Microsoft Visual C++ v14 x64 runtime 14.51.36247.0 or later. Use a DirectX 11 compatible graphics driver.
3. Put your own compatible vonot.zip and naomi.zip directly inside data. Keep them zipped. Do not replace data/config.
4. Run ProjectOT.exe. First launch prepares two arena resources locally from your game archive.
5. Hold Start on your controller and follow the on-screen confirmation. Choose Solo, Local VS, LAN VS or Training.

SETTINGS

Controllers assigns devices. Network stores player names and the station name. Display controls Player Name and Network Ping. Both default to Off.

In Settings > Gameplay, refresh the VMU library and assign a card before starting a session. Back up VMU Saves before changing installations. Local VS uses Player 1 and Player 2. Each LAN station uses its own Player 1 card. Choose CUSTOM LOAD at character select and confirm the desired record.

F4 cycles Training views. F7 shows display information. F8 toggles FPS. F9 cycles the VMU overlay. Esc opens the operator menu during gameplay.

IF SETUP STOPS

Check folder permissions, both ZIP names and runtime versions. Back up any reported conflicting arena files before moving them aside. ProjectOT.exe --prepare-local-data prepares arena resources without starting the menu. Keep personal saves and generated game files local.

Launch ProjectOT.exe normally to use the included runtimes. Use matching builds for LAN. See RELINK.txt for local runtime selection. Keep THIRD-PARTY-NOTICES.txt and licenses with the installation.

INSTALLATION NOTES

ProjectOT.exe bundles the launcher and its UI libraries. Windows extracts native UI files into the per-user .NET bundle cache. Keep that cache writable. Leave the native game executables in runtime and avoid adding older DLLs beside ProjectOT.exe.

See docs/getting-started.md in the accompanying documentation for troubleshooting. The native source archive contains BUILD.txt and both runtime receipts.
