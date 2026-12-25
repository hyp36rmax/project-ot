# Package verification and native source

[Overview](../README.md) · [Installation](getting-started.md)

**Version** v0.8.0-rc.2  
**Candidate** `RC-v0.8.0-rc.2-GOLD03-AJIM01-C7F22D1B595EB561`

Use the hashes below only with this exact archive pair. If either file changes, use the checksums issued with the replacement pair.

```text
953D68C571D1C1B427F91DF2FF225D4315A4950FCC206382050FF06A653B82D3  ProjectOT-v0.8.0-rc.2-Windows-x64.zip
C93B520A4D69E66108C932CA7F49A7035FA31BB4C1B00035277B024D0A5184D5  Flycast-Lean-VOOT-v0.8.0-rc.2-Source.zip
```

In PowerShell, open the directory containing the downloaded archives and run the command for each file you have.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ProjectOT-v0.8.0-rc.2-Windows-x64.zip'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Flycast-Lean-VOOT-v0.8.0-rc.2-Source.zip'
```

Compare all 64 characters with the corresponding entry. If a digest differs, check the filename and obtain the matching archive before using it.

## Playing and building

Players need `ProjectOT-v0.8.0-rc.2-Windows-x64.zip` and their own compatible game and BIOS archives. Keep `assets`, `data`, `licenses`, `runtime`, `themes` and the manifest alongside the launcher.

Developers can extract the native source archive separately. Start with `BUILD.txt`. The Solo-Local and LAN receipts identify the two packaged native executables. The archive includes native build inputs and excludes the managed launcher source.

Use `RELINK.txt` for alternate builds. The launcher checks the supplied digest when you opt into a local runtime. Both LAN stations should use the same runtime and selection. Launch normally to use the packaged runtime again. See `THIRD-PARTY-NOTICES.txt` and `licenses` in the distribution for component notices.
