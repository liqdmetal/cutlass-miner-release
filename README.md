<p align="center"><img src="branding/cutlass-miner-lockup-1024.png" alt="Cutlass Miner" width="512"></p>

# Cutlass Miner v1.9.0

Mine Pearl and Quantus on NVIDIA RTX 30, 40 and 50 series cards. NOID requires an RTX 50 card. Closed source with a fixed 2% developer fee.

| Platform | Download | Verify |
|---|---|---|
| Windows x64 | [cutlass-miner-v1.9.0-win-x64.zip](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.9.0/cutlass-miner-v1.9.0-win-x64.zip) | [SHA-256](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.9.0/cutlass-miner-v1.9.0-win-x64.zip.sha256) |
| Linux x86_64 | [cutlass-miner-v1.9.0-linux-x86_64.tar.gz](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.9.0/cutlass-miner-v1.9.0-linux-x86_64.tar.gz) | [SHA-256](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.9.0/cutlass-miner-v1.9.0-linux-x86_64.tar.gz.sha256) |
| HiveOS custom miner | [cutlassminer-1.9.0.tar.gz](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.9.0/cutlassminer-1.9.0.tar.gz) | [SHA-256](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.9.0/cutlassminer-1.9.0.tar.gz.sha256) |

## Getting started

Download the binary for your platform and the matching checksum. The automatic GitHub source archives contain documentation only. Verify the archive before extracting it into a fresh folder. Update scripts to use `cutlass-miner369.exe` on Windows or `cutlass-miner369` on Linux.

| Engine | Edit wallet, pool and worker | Windows | Linux |
|---|---|---|---|
| Pearl | `config.json` | `mine.cmd` or `mine-rtx50.cmd` on RTX 50 | `./mine.sh` |
| Quantus | `config-quantus.json` | `mine-quantus.cmd` | `./mine-quantus.sh` |
| NOID | `config-noid.json` | `mine-noid.cmd` | `./mine-noid.sh` |

Windows requires Windows 10 or 11 x64 and NVIDIA driver 580 or newer. The executable is unsigned. Use PowerShell `Get-FileHash -Algorithm SHA256 .\cutlass-miner-v1.9.0-win-x64.zip` and compare with the checksum file.

Linux and HiveOS require x86_64, glibc 2.39 or newer and a CUDA 13.4-compatible NVIDIA driver. Check `getconf GNU_LIBC_VERSION` first. Run `sha256sum -c cutlass-miner-v1.9.0-linux-x86_64.tar.gz.sha256` in the download folder. Keep the runtime directories beside the executable.

## What is new

- New RTX 50 kernels for all three coins: PairLoad for NOID, Left for Quantus and Direct395 for Pearl. In our RTX 5090 tests at 400 W, the new Quantus kernel did about 3% more work than the one in v1.8.1.
- The Linux and HiveOS packages now include NOID and the faster Pearl D5 kernel for RTX 50 cards.
- The program is now called `cutlass-miner369`.

## Tested and not tested

- The Linux package mined all three coins on an RTX 5090 against a local test pool, with no rejected shares.
- An earlier 1.9.0 Windows build passed the same test on an RTX 5080. The Windows build offered here uses the same GPU code but has not itself been run on a card.
- On Windows, the RTX 5080 uses the earlier SBN kernel for NOID instead of PairLoad.
- RTX 30 and 40 cards were not retested for this version.
- HiveOS is a preview and has not been tested on a physical rig. Pearl remains experimental.
- KawPow is not included.

[HiveOS flight sheets](https://github.com/liqdmetal/cutlass-miner-release/blob/main/HIVEOS.md) | [License](https://github.com/liqdmetal/cutlass-miner-release/blob/main/LICENSE-v1.9.0.txt) | [Website](https://cutlass.cc/)
