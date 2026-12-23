![Argentum Wallet block height guide](assets/argentum-wallet-guide-article-banner.png)

# How to Check Argentum Wallet Block Height and Network Tip

Read validated height and peer count from the status bar.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; height is reported by the client you run.

The status bar of Argentum Wallet shows the block height the node has validated and the number of peers it is connected to. Compare that height with another node to see whether your client is at the network tip; a height below other nodes means the node is still catching up.

<!-- ARTICLE-BODY-BEGIN -->

## Read the numbers in the status bar

The status bar shows two figures: the height the node has validated and how many peers it is connected to. A height below the network means the node has not caught up; zero peers means it has not reached a peer yet.

## Compare with another node

A tool that reports a height reports the last block it has seen, not the tip of the network. A node still syncing, or a service polling a lagging node, shows a lower number without anything wrong with the chain.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md">Argentum Wallet block explorer alternatives</a> explain how to cross-check height without a project explorer.

## Check your height from the command line

A command-line node uses the same data folder; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">Argentum Wallet config file location</a> shows where its settings are.

If the height is climbing slowly, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains the pace from genesis.

## When the height stops moving

If the height stays still for hours, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">Argentum Wallet stuck sync checks</a> show how to tell a network stall from a local fault.

The height comes from the client you run, so get the current build from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page first.

## FAQ

### What does a height below another node mean?

Your node has not yet validated the blocks the other node has. It is still catching up or waiting for a peer that relays blocks.

### Does the status bar height include unconfirmed blocks?

No. The height is the last block the node validated against consensus rules. Transactions waiting for the next block are not part of it yet.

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

- [Argentum Wallet block explorer alternatives](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
- [Argentum Wallet stuck sync checks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md)
- [Argentum Wallet config file location](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
