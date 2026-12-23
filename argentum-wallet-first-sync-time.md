![Argentum Wallet first sync guide](assets/argentum-wallet-guide-article-banner.png)

# How Long Does the First Argentum Wallet Sync Take?

Hours of local validation from genesis, and why a restart resumes.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; start the first sync from it.

The first sync takes hours, not minutes, because the client validates every block from genesis. No snapshot or bootstrap skips ahead. Keep the computer awake and online; progress is written to disk, so a restart continues from where it stopped.

<!-- ARTICLE-BODY-BEGIN -->

## Why the first sync is measured in hours

The client downloads the chain and checks each block against consensus rules before it shows a balance. The chain has produced blocks since June 2013, and validation starts at the genesis block whenever the chain data is new.

Get the current build from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page and leave the first sync to run.

## Progress is saved, so a restart resumes

During validation the client writes progress to the chain data folder. A restart, a sleep or a dropped connection costs time rather than the whole download; the client continues from the height it reached.

## No snapshot or bootstrap route

Chain data from an unknown source can leave the node below the network tip. No bootstrap file is offered, and the documented route is normal validation from the network.

## Using the wallet before the tip

The wallet opens at any point and shows addresses. Receiving is safe because the address exists in wallet.dat. The balance covers only the chain validated so far, so treat the number as final only after the node reaches the tip.

To see how far validation has reached, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains the status bar numbers.

If the height stops moving for hours, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">Argentum Wallet stuck sync checks</a> show how to tell a network stall from a local fault.

## When connections do not deliver blocks

Validation cannot progress past a lagging height if peers relay nothing; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers connected but no blocks steps</a> cover that case.

## After the sync completes

When the height reaches the tip, run the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md">post-install Argentum Wallet setup checklist</a> before funding an address.

## FAQ

### Does the machine need to stay on during the first sync?

The client must stay awake and online to make progress. If the computer sleeps, validation pauses; on the next start it resumes from the stored height.

### How do I know the first sync finished?

The status bar height matches another node and the peer count is above zero. Treat the balance as final only after that point.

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
- [peers connected but no blocks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md)
- [post-install Argentum Wallet setup checklist](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
