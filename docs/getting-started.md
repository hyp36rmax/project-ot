# Install and play

[Overview](../README.md) · [Multiplayer setup](multiplayer.md)

## Microsoft prerequisites

| Component | Requirement |
|---|---|
| Operating system | Windows x64 with current graphics and media components |
| Graphics | DirectX 11 compatible GPU and driver |
| [.NET Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) | Microsoft.NETCore.App 10.0.15 or a later compatible 10.0 servicing patch |
| [Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe) | v14, minimum 14.51.36247.0 |

PROJECT OT uses your installed .NET Runtime. No SDK required.

## Set up a clean installation

1. Compare the archive hash with [the package checksums](packages.md).
2. Extract `ProjectOT-v0.8.2-rc.2-Windows-x64.zip` to a folder you can write to. Keep the folder structure intact.
3. Place your compatible game and BIOS archives beside the existing configuration folder as shown below.
4. Start `ProjectOT.exe`. The launcher prepares local resources from the game archive. Keep the generated files on that installation.
5. Hold Start to claim your controller, release it and follow the confirmation prompt. Check the controller profile before playing. [Controller guide](controllers.md)
6. Choose **Solo**, **Local VS**, **LAN VS** or **Training** from Title. For Local VS, [set up both views](display.md#single-display-and-dual-display-vs) first.

```text
ProjectOT.exe
build-manifest.json
data/
    config/
    vonot.zip
    naomi.zip
runtime/
    LAN/
    Solo-Local/
```

This is a partial folder listing. Keep the other extracted files too.

## Update notifications

When connected to the internet, PROJECT OT checks GitHub once at startup. If a newer public release is available, select **Update Available** below **Settings** and **Exit** on the Title screen.

The banner shows your current version, the new version and the release type. Select **Open GitHub Releases** to [view the available builds](https://github.com/hyp36rmax/project-ot/releases). PROJECT OT never downloads or installs updates automatically.

[View the expanded banner](releases/v0.8.1-rc.2/RC2-Hotfix.md#update-notifications)

## Moving from another build

Close the game on both stations. Back up your settings, cabinet saves and `VMU Saves` before moving anything. Use a fresh extraction. Avoid mixing older executables, configuration manifests or Runtime DLLs with RC2. To transfer just a card, import a copy of its current image in the new installation and assign it to a player.

## Troubleshooting

| Symptom | Next step |
|---|---|
| Missing Runtime message | Check the x64 Runtime versions above. Run `dotnet --list-runtimes` to check installed .NET Runtimes. |
| Missing game or firmware | Check the ZIP names and make sure the files are directly inside `data`. |
| Arena preparation fails | Verify the game archive and folder permissions. Back up and move only the reported conflicting files from `data/research` or `data/private`, then retry. |
| Runtime identity mismatch | Extract the matching package into an empty folder and keep its Runtime and manifest together. |
| Unrecognized cabinet EEPROM | Preserve the file and back up the profile. Try a clean installation before restoring any cabinet state. |

To prepare the local arena files without opening the menu, run this in PowerShell from the installation folder.

```powershell
$p = Start-Process -FilePath .\ProjectOT.exe -ArgumentList '--prepare-local-data' -Wait -PassThru
$p.ExitCode
```

Exit code 0 indicates success.
