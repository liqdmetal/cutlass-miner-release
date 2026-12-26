<p align="center">
  <img src="branding/cutlass-miner-lockup-1024.png" alt="Cutlass Miner" width="512">
</p>

# Cutlass Miner 1.8.0

**Windows x64 | NVIDIA RTX | closed source | fixed 2% developer fee**

[Download the Windows ZIP](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.0/cutlass-miner-v1.8.0-win-x64.zip) | [SHA-256 file](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.0/cutlass-miner-v1.8.0-win-x64.zip.sha256)

Use the ZIP named `cutlass-miner-v1.8.0-win-x64.zip`. GitHub's automatic source archives contain documentation and branding only.

| Engine | Cards | Edit your wallet in | Run |
|---|---|---|---|
| Pearl | RTX 30, 40, 50 | `config.json` | `mine.cmd` or `mine-rtx50.cmd` on RTX 50 |
| Quantus | RTX 30, 40, 50 | `config-quantus.json` | `mine-quantus.cmd` |
| NOID | RTX 50 only | `config-noid.json` | `mine-noid.cmd` |

Requires Windows 10 or 11 x64 and NVIDIA driver 580 or newer. Extract the entire ZIP and read the bundled README, including the GPU sharing instructions. Pearl qualification is ongoing. Its launchers supply the required `--experimental` flag. The Windows executable is unsigned.

This release adds automatic Pearl grid selection, Quantus recovery for dense scans, and optional pool overlap. Windows loopback checks covered Pearl and Quantus on an RTX 5080. Long-run pool performance remains unverified. No double-digit speedup is claimed.

KawPow is no longer bundled. For Linux or Ravencoin, see [the older 1.4.5 release](https://github.com/liqdmetal/cutlass-miner-release/releases/tag/v1.4.5).

Verify the ZIP in PowerShell with `Get-FileHash .\cutlass-miner-v1.8.0-win-x64.zip -Algorithm SHA256`. The expected SHA-256 is

```text
46adaa8900f7f3414fbe00cb2ba1b292415afce395900153922eba303dc8fca4
```

See [LICENSE.txt](https://github.com/liqdmetal/cutlass-miner-release/blob/main/LICENSE-v1.8.0.txt) and THIRD-PARTY-NOTICES.txt in the package for redistribution terms.

[Website](https://cutlass.cc/) | [Archived setup guide](README-legacy.md) | [Mining OS guide](HIVEOS.md)
