# Package verification and native source

[Overview](../README.md) · [Installation](getting-started.md)

**Version** v0.8.1-rc.2  
**Candidate** `RC-v0.8.1-rc.2-35C21073260B86F6`

For play, download [ProjectOT-v0.8.1-rc.2-Windows-x64.zip](https://github.com/hyp36rmax/project-ot/releases/tag/v0.8.1-rc.2). Developers can also download [matching native Runtime source](https://github.com/hyp36rmax/flycast-lean-voot/releases/tag/source-v0.8.1-rc.2). GitHub’s automatic source archives contain repository snapshots. Choose the named Windows ZIP to play.

Use the hashes below only with this exact archive pair. If either file changes, use the checksums issued with the replacement pair.

```text
EC23E5C63D24FDBA05C1F63684DA0C96B6F0A84FEACD95A5059BE49EE1E06EF2  ProjectOT-v0.8.1-rc.2-Windows-x64.zip
5743822A95B79E217274D0AFC5F8B7D1AFF037CA45F61285E874E0D95FF1E9DC  Flycast-Lean-VOOT-v0.8.1-rc.2-Source.zip
```

In PowerShell, open the directory containing the downloaded archives and run the command for each file you have.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ProjectOT-v0.8.1-rc.2-Windows-x64.zip'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Flycast-Lean-VOOT-v0.8.1-rc.2-Source.zip'
```

Compare all 64 characters with the corresponding entry. If a digest differs, check the filename and obtain the matching archive before using it.

## Playing and building

Players need `ProjectOT-v0.8.1-rc.2-Windows-x64.zip` and their own compatible game and BIOS archives. Keep `assets`, `data`, `licenses`, `runtime`, `themes` and the manifest alongside the launcher.

Developers can extract the native source archive separately. Start with `BUILD.txt`. The Solo-Local and LAN receipts identify the two packaged native executables. The archive includes native build inputs and excludes the managed launcher source.

Use `RELINK.txt` for alternate builds. The launcher checks the supplied digest when you opt into a local Runtime. Both LAN stations should use the same Runtime and selection. Launch normally to use the packaged Runtime again. See `THIRD-PARTY-NOTICES.txt` and `licenses` in the distribution for component notices.
