![Argentum Wallet stuck sync guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Stuck Sync: Network Stall or Local Fault

How to tell a quiet chain from a node that needs attention.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; check it before troubleshooting.

Compare your block height with another node. If other nodes show the same height and no new block arrives, the chain is between blocks and restarting changes nothing. If other nodes are ahead, the fault is local: check peers, client version and chain data in that order.

<!-- ARTICLE-BODY-BEGIN -->

## Compare before you reinstall

The status bar height stalls whenever new blocks stop arriving at your node. Two causes look identical: the whole network is between blocks, or your node is behind the network. Another node's height tells them apart.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains the status bar height and peer count.

## When the network is between blocks

Argentum targets a block every 45 seconds with six slots before difficulty retargets. When hashrate on the busiest algorithm drops, its difficulty stays high until the retarget and the chain waits; a stall can last hours.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md">six Argentum mining algorithms and 45-second target</a> explain why block arrival is uneven across the six slots.

During a stall every node shows the same height. Restarting, reinstalling or adding peers cannot create a network block.

## When the fault is local

If another node is ahead, your node is not receiving or validating blocks. The usual cause is peers that accept the connection and relay nothing. Add several peers in argentum.conf, then restart.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers connected but no blocks steps</a> cover adding peers and checking whether the new ones relay.

## When the client is on the wrong chain

A client older than the version 4 fork boundary syncs to the chain it knows and stays far below the network tip. It looks like a stall and is a version problem.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">old Argentum Wallet client fix</a> covers the upgrade path and the backup to take first.

The first fix is the current build, so install it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### Does a stalled Argentum chain mean it has halted for good?

No. Historical stalls cleared when difficulty retargeted. A stall means the next block is late, not that the chain stopped producing blocks.

### Should I reindex when the height stalls?

Only when another node is ahead and adding peers does not help. If every node shows the same height, reindexing the chain data gains nothing.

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
- [six Argentum mining algorithms](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md)
- [peers connected but no blocks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md)
- [old Argentum Wallet client fix](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
