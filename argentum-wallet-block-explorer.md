![Argentum Wallet block explorer guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Block Explorer: Verify Height Without a Website

Why the project runs no explorer and how to check height from your node.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; it reports height from your own node.

The Argentum project does not operate a block explorer. Your own node is the authoritative view: the Argentum Wallet status bar shows the height it has validated and the peer count, and the command-line client reports the same height. To cross-check, compare with another node running the same chain.

<!-- ARTICLE-BODY-BEGIN -->

## The project does not run an explorer

Explorers for this chain have been run by individuals, not by the project, and each depended on one server staying online. Argentum Wallet reports the height of the chain it validates in its status bar.

## Read height and peers from the status bar

The status bar shows the validated height and the peer count; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains both numbers.

Do you need an explorer to verify a balance? No. The balance comes from your own copy of the chain, validated block by block; no third party reports it.

## Cross-check with another node

Compare your height with a second machine running a node, or with a third-party explorer you trust if one is reachable. Agreement across two independent nodes is the check that matters.

## Block timing moves the tip

Argentum targets a block every 45 seconds and allows six blocks in a row before difficulty retargets. Each of the six proof-of-work algorithms carries its own difficulty, and any of them can find the next block.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md">Argentum network mining algorithms</a> explain how the six algorithms affect block timing.

## A stall is not a broken explorer

When independent nodes report the same height and no new block arrives, the network is between blocks; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">Argentum Wallet stuck sync checks</a> show the comparison.

## From genesis to the tip

Your node reaches the tip by validating every block from genesis; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains the hours required.

The desktop build answers the height question from your own disk, so get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### Does an explorer show my balance?

No. A balance belongs to the keys in wallet.dat. An explorer or a node shows the chain and the height it has seen, not your wallet file.

### What does a height mismatch between tools mean?

Each tool reports the last block it has seen. A node that is still syncing, or a service polling a lagging node, shows a lower number without anything wrong with the chain.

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
- [six Argentum mining algorithms](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
