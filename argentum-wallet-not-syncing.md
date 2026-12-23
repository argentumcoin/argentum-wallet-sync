![Argentum Wallet not syncing guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Not Syncing: Fix Peers, Height and Version

Diagnose zero peers, non-relaying connections and a client on the wrong chain.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, published on 17 December 2026.

Check three things in order: the peer count, the client version and your block height against another node. Zero peers means adding peers in argentum.conf, connected peers with no blocks means adding more peers, and a client older than version 4 cannot transact on the current chain whatever its height shows.

<!-- ARTICLE-BODY-BEGIN -->

## The first fix is the current release

A client older than the version 4 fork boundary syncs to the chain it knows and cannot send or receive on the current chain. Before you change any setting, get the current build from the official <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a>.

## Which state are you in

| What you see | What it means | First step |
| --- | --- | --- |
| Zero connections in the status bar | No peer was reached; seeds gave little or a firewall dropped the attempt | Add peers in argentum.conf |
| Peers connected, height not moving | The connected peer accepts the connection but serves no blocks | Add more peers |
| Height below the network tip | Node not caught up; check connectivity, version and chain data | Check peers, version and height |
| Height far below and an old install | Client on a chain left behind at the fork | Install the current release |

If the count is zero, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md">Argentum Wallet zero peers fix</a> walks through peer discovery and addnode lines.

When connections exist but no blocks arrive, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers connected but no blocks steps</a> explain what to change.

## Add reachable peers by hand

The client discovers peers through three DNS seeds compiled into it. When those seeds return few addresses, or a firewall drops the outbound attempt, the client reports no error and waits at zero. Outbound connections are enough to sync; a closed inbound port does not stop you receiving blocks.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md">Argentum Wallet addnode settings</a> show the lines to place in argentum.conf.

## Tell a chain stall from a local fault

Argentum targets a block every 45 seconds with six slots before difficulty retargets. When hashrate drops, difficulty stays high until the next retarget and blocks stop for hours; during a stall every node shows the same height.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">Argentum Wallet stuck sync checks</a> show how to compare your height with another node.

If the install is from 2018, read the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">old Argentum Wallet client fix</a> before you reindex anything.

## FAQ

### Why do Argentum Wallet peers disconnect?

Usually a peer completes the handshake and then stops relaying, or a connection times out mid-handshake. Adding several peers at once means one dropping does not empty the list.

### Does a reinstall of the same version help?

No. Reinstalling the same build changes no setting and no chain rule. Change the peers, the client version or the chain data, based on which state above matches what the client shows.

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

- [fix Argentum Wallet zero peers](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md)
- [peers connected but no blocks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md)
- [add peers in argentum.conf](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md)
- [Argentum Wallet stuck sync checks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md)
- [old Argentum Wallet client fix](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
