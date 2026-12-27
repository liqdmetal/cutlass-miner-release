# Cutlass Miner v1.8.1 on HiveOS

This custom miner package requires **Linux x86_64 with glibc 2.39 or newer**, Bash, Python 3, a CUDA 13.4-compatible driver and an NVIDIA RTX 30, 40 or 50 series GPU. Check `getconf GNU_LIBC_VERSION` on the rig first. Use a compatible OS image if it reports an older version. The 2% developer fee is built in.

## Flight sheet

1. Create a wallet for Pearl or Quantus and select it in a new flight sheet.
2. Choose **Configure in miner**, then **Custom** and open the miner configuration.
3. Paste this installation URL exactly. The miner name must be `cutlassminer`.

```text
https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlassminer-1.8.1.tar.gz
```

4. Use `pearl` or `quantus` as the algorithm. Set the wallet template to `%WAL%` alone. The worker name is handled separately.
5. Enter one pool URL such as `stratum+tcp://prl-us.kryptex.network:7048` for Pearl or `stratum+tcp://qtc.kryptex.network:7049` for Quantus. Replace these examples with the endpoint for your wallet and pool. Plain `host:port` is accepted. Leave password and extra arguments blank.
6. Save and apply to one compatible worker first. Check the miner log and your pool dashboard for accepted shares credited to your wallet.

## Checks and limits

[Package checksum](https://github.com/liqdmetal/cutlass-miner-release/releases/download/v1.8.1/cutlassminer-1.8.1.tar.gz.sha256). The installer extracts `cutlassminer/`. The default device is `cuda:0`. The Pearl launcher uses the multi-architecture d4 runtime. This package does not include KawPow or the optional d5 libraries.

The stats hook reports local share counts and uptime. It returns zero for hashrate because the miner does not supply a live rate to the hook. Use your pool dashboard for hashrate. Configuration, CLI launch and stats were tested on Linux, without a live HiveOS worker or GPU pool run. This is a preview build.
