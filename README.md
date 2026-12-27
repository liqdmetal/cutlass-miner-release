<p align="center">
  <img src="branding/cutlass-miner-lockup-1024.png" alt="Cutlass Miner" width="512">
</p>

# Cutlass Miner v1.8.1

NVIDIA RTX 30, 40 and 50 series ? Closed source ? 2% developer fee

| Platform | Download | Verify |
|---|---|---|
| Windows x64 | [cutlass-miner-v1.8.1-win-x64.zip](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlass-miner-v1.8.1-win-x64.zip) | [SHA-256](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlass-miner-v1.8.1-win-x64.zip.sha256) |
| Linux x86_64 | [cutlass-miner-v1.8.1-linux-x86_64.tar.gz](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlass-miner-v1.8.1-linux-x86_64.tar.gz) | [SHA-256](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlass-miner-v1.8.1-linux-x86_64.tar.gz.sha256) |
| HiveOS custom miner | [cutlassminer-1.8.1.tar.gz](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlassminer-1.8.1.tar.gz) | [SHA-256](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlassminer-1.8.1.tar.gz.sha256) |

**Linux and HiveOS require x86_64, glibc 2.39 or newer and a CUDA 13.4-compatible NVIDIA driver.** Check with `getconf GNU_LIBC_VERSION`. Older HiveOS images will need an OS upgrade. These are preview builds with Pearl d4 and Quantus. They passed packaging and CLI checks. Live Linux GPU mining and a physical HiveOS rig remain unverified.

[HiveOS flight sheet setup](https://github.com/liqdmetal/cutlass-miner-release/blob/main/HIVEOS.md) ? [All releases](https://github.com/liqdmetal/cutlass-miner-release/releases)

Choose the binary archive above. The automatic GitHub source archives contain only the public documentation and branding.

## Linux quick start

Download the Linux archive and its checksum to one directory. Run the following there.

```bash
sha256sum -c cutlass-miner-v1.8.1-linux-x86_64.tar.gz.sha256 &&
tar xzf cutlass-miner-v1.8.1-linux-x86_64.tar.gz &&
cd cutlass-miner-v1.8.1-linux-x86_64
```

For Pearl, replace the wallet placeholder in `config.json`, check the pool and worker, then run `./pearl-miner validate --config config.json` and `./mine.sh --seconds 60`. Use `./mine.sh` for continuous mining.

For Quantus, copy `config.json` to `config-quantus.json`. Set `engine` to `quantus` and enter your Quantus wallet and pool. Run `./pearl-miner validate --config config-quantus.json` before `./pearl-miner run --config config-quantus.json --experimental`. Use the bundled README for runtime settings. KawPow is excluded.

## Windows quick start

Extract the entire ZIP on Windows 10 or 11 x64 with NVIDIA driver 580 or newer. Replace the wallet placeholder and check your pool before launching. The executable is unsigned.

| Engine | Cards | Edit your wallet in | Run |
|---|---|---|---|
| Pearl | RTX 30, 40, 50 | `config.json` | `mine.cmd` or `mine-rtx50.cmd` on RTX 50 |
| Quantus | RTX 30, 40, 50 | `config-quantus.json` | `mine-quantus.cmd` |
| NOID | RTX 50 only | `config-noid.json` | `mine-noid.cmd` |

Verify the ZIP with `Get-FileHash .\cutlass-miner-v1.8.1-win-x64.zip -Algorithm SHA256` and compare with the linked checksum.

See [v1.8.1 license](LICENSE-v1.8.1.txt) and the bundled third-party notices. [Website](https://cutlass.cc/) ? [Archived setup guide](README-legacy.md)
