# Package verification and native source

[Overview](../README.md) · [Installation](getting-started.md)

**Version** v0.8.2-rc.2  
**Candidate** `RC-v0.8.2-rc.2-49D4C74DE0AEE674`

For play, download [ProjectOT-v0.8.2-rc.2-Windows-x64.zip](https://github.com/hyp36rmax/project-ot/releases/tag/v0.8.2-rc.2). Developers can also download [matching native Runtime source](https://github.com/hyp36rmax/flycast-lean-voot/releases/tag/source-v0.8.2-rc.2). GitHub’s automatic source archives contain repository snapshots. Choose the named Windows ZIP to play.

Use the hashes below only with this exact archive pair. If either file changes, use the checksums issued with the replacement pair.

```text
9D6ED2EFBB47C7FA328FC12B620D91C0B2D872652EF6C44AAC997DC3440A88A5  ProjectOT-v0.8.2-rc.2-Windows-x64.zip
45CAF316422C449B1B6B29F08A1114ED3F122F50974AAF784571ECD9C542B4C6  Flycast-Lean-VOOT-v0.8.2-rc.2-Source.zip
```

In PowerShell, open the directory containing the downloaded archives and run the command for each file you have.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ProjectOT-v0.8.2-rc.2-Windows-x64.zip'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Flycast-Lean-VOOT-v0.8.2-rc.2-Source.zip'
```

Compare all 64 characters with the corresponding entry. If a digest differs, check the filename and obtain the matching archive before using it.

## Playing and building

Players need `ProjectOT-v0.8.2-rc.2-Windows-x64.zip` and their own compatible game and BIOS archives. Keep `assets`, `data`, `licenses`, `runtime`, `themes` and the manifest alongside the launcher.

Developers can extract the native source archive separately. Start with `BUILD.txt`. The Solo-Local and LAN receipts identify the two packaged native executables. The archive includes native build inputs and excludes the managed launcher source.

Use `RELINK.txt` for alternate builds. The launcher checks the supplied digest when you opt into a local Runtime. Both LAN stations should use the same Runtime and selection. Launch normally to use the packaged Runtime again. See `THIRD-PARTY-NOTICES.txt` and `licenses` in the distribution for component notices.
