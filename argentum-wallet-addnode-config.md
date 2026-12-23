![Argentum Wallet addnode guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet addnode: Add Peers in argentum.conf

The exact place and line format for adding peers by hand.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; confirm its version before you edit peers.

Add peers to Argentum Wallet with addnode lines in argentum.conf inside the data folder. Close the client, add one addnode line per reachable peer address, save the file as plain text with the exact name argentum.conf, reopen the client and check the peer count.

<!-- ARTICLE-BODY-BEGIN -->

## Where argentum.conf lives

The file sits in the data folder: %appdata%\Argentum on Windows and ~/.argentum/ on Linux. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">Argentum Wallet config file location</a> covers the exact path and the Windows extension check.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">Argentum Wallet data folder guide</a> shows how to open the folder on each system.

## Add one addnode line per peer

Each line names one peer address with the addnode option. Write addnode= followed by the peer address, then a space and the word add.

```text
addnode=PEER_ADDRESS add
```

1. Close Argentum Wallet fully.
2. Open argentum.conf in the data folder as plain text.
3. Add one line per reachable peer, with a space and add at the end.
4. Save the file under the exact name argentum.conf.
5. Reopen the client and watch the status bar for connections.

## When to add peers by hand

Add peers when the status bar shows zero connections; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md">Argentum Wallet zero peers fix</a> explains why seeds can return few addresses.

Do this on the current build. Get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page and confirm the client version first.

## After you restart

If connections appear but the height still lags, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md">Argentum Wallet not syncing checks</a> cover the next steps.

## FAQ

### Can I copy peer addresses from a chat message?

No. Take peer addresses from sources you trust and from the package instructions. Addresses in unsolicited messages, ads or videos are not a safe source.

### What if the peer I add is offline?

The client ignores a peer that does not answer and keeps the others. Add several lines so one offline address does not leave the node without peers.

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

- [Argentum Wallet config file location](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md)
- [fix Argentum Wallet zero peers](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md)
- [Argentum Wallet not syncing checks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md)
- [Argentum Wallet data folder guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
