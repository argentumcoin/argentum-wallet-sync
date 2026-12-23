![Argentum network mining guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Network Mining: Six Algorithms and 45-Second Blocks

How multi-algorithm proof-of-work sets block timing and difficulty.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; the desktop client validates the chain miners work on.

Argentum is a proof-of-work chain launched in June 2013 with a 45-second block target and difficulty retargeted across six slots. Six algorithms can find the next block: Scrypt, SHA-256d, Lyra2REv2, Myriad-Groestl, Argon2d and Yescrypt. Each carries its own difficulty, and any of them is accepted at the same target.

<!-- ARTICLE-BODY-BEGIN -->

## Six algorithms, one chain

- Scrypt
- SHA-256d
- Lyra2REv2
- Myriad-Groestl
- Argon2d
- Yescrypt

Miners point any of the six algorithms at the chain, so the network does not depend on one hardware type staying profitable. Each algorithm carries its own difficulty, and any of them can find the next block.

## Block target and six-slot retarget

The chain targets one block every 45 seconds and allows six blocks in a row before difficulty retargets. A miner on one algorithm competes against the other five for those same slots, not against its own algorithm alone.

Your node's status bar reports the height it validated; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains the figure.

## Why arrival is uneven

When the hashrate on the busiest algorithm drops, its difficulty stays high until the retarget and the chain waits. Blocks can land close together, then the gap stretches to hours; a four to five hour stall in 2016 came from the per-algorithm limit working as written.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">Argentum Wallet stuck sync checks</a> show how to tell such a stall from a local fault.

## Can I mine with one of the six algorithms?

Yes. Each algorithm is accepted at the same target, so the choice depends on your hardware and on what the other five are doing at the time. The chain has produced blocks continuously since launch.

## A node to submit to

A full node validates from genesis; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains the initial wait.

There is no project explorer; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md">Argentum Wallet block explorer alternatives</a> explain how to read height from a node.

The desktop wallet validates the chain locally, and the current build comes from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### When did Argentum launch?

June 2013. The chain has produced blocks continuously since launch, including the years with no client release.

### Is the block target a fixed time between blocks?

No. The 45-second target is an average that difficulty adjusts toward. Individual gaps vary, and a drop in hashrate can stretch a gap to hours.

<!-- ARTICLE-BODY-END -->

## How to install Argentum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe">argentum-wallet-v4.14.6-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d9102148316e881b74f51bffc10fc3a6be7825185a17a62660403f7123acdf3a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg">argentum-wallet-v4.14.6-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `e35d25a1eec5e599436e41afa9bff2479179ce994f6ddb28e3b937606770a67a`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip && unzip -o app.zip && chmod +x Argentum-Qt && ./Argentum-Qt
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip">argentum-wallet-v4.14.6-linux.zip</a>.
2. Extract the archive.
3. Run `Argentum-Qt`.

Check the download: run the command below and compare the result with `844c307a507f38ce7495ca4d00ac888294a07997d86a7ce6de19088e0c03a60f`.

```bash
sha256sum app.zip
```


## Related guides

- [Argentum Wallet block height guide](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md)
- [Argentum Wallet stuck sync checks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
- [Argentum Wallet block explorer alternatives](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
