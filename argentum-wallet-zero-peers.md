![Argentum Wallet zero peers guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Zero Peers: Causes and Manual Peer Fix

Why a fresh install shows no connections and how addnode lines fix it.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; check the peer count on it first.

Zero peers means the client reached no usable peer: the DNS seeds returned few addresses or outbound traffic is blocked. Add reachable peer addresses with addnode lines in argentum.conf, restart the client and watch the status bar for connections.

<!-- ARTICLE-BODY-BEGIN -->

## Why a fresh install shows zero peers

The client discovers peers through three DNS seeds compiled into it. When the seeds answer with a few addresses or none, a new node has nothing else to try, reports no error, shows zero and waits. A firewall that drops outbound traffic produces the same picture.

Get the current build from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page before you edit peers; the current client is the first fix.

## Add peers in argentum.conf

Open the data folder and find argentum.conf as described in <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">where the Argentum Wallet config file lives</a>.

1. Close Argentum Wallet fully.
2. Open argentum.conf in the data folder with a plain text editor.
3. Add an addnode line for each reachable peer address.
4. Save the file and confirm the name is exactly argentum.conf.
5. Reopen the client and watch the status bar for the peer count.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md">format for argentum.conf addnode lines</a> shows the line structure and the Windows extension check.

## Check outbound connections before you blame the seeds

Outbound connections are enough to sync. A closed inbound port does not stop you receiving blocks; opening the default port only lets other nodes reach you as well, which helps the network.

## What to check when connections arrive

Connected peers can still serve nothing. A peer can accept the connection and not relay blocks, so the peer count alone does not prove blocks are arriving.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers connected without blocks guide</a> covers that next state and what to change first.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md">wider Argentum Wallet not syncing checks</a> cover height, client version and chain data in order.

## FAQ

### How many peers should the client have?

Any count above zero means a peer accepted the connection. Several peers are better than one, because a single peer can stop relaying without disconnecting.

### Do I need to forward a port?

No. Outbound connections are enough to sync. Forwarding the default port lets other nodes reach you too, which helps the network, but it does not fix zero peers on its own.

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

- [add peers in argentum.conf](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md)
- [Argentum Wallet config file location](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md)
- [Argentum Wallet not syncing checks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md)
- [peers connected but no blocks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
