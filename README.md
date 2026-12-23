![Argentum Wallet sync guides](assets/argentum-wallet-guides-how-to-hub-banner.png)

# Argentum Wallet sync and network guides

Eleven guides for peers, argentum.conf, block height and the 45-second proof-of-work chain.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


> A client that will not sync starts with the current v4.14.6 release and the peer checks in these guides.

## What these sync guides solve

Argentum Wallet validates every block from genesis, so the node has to find peers, download the chain and keep moving with the network tip. When one of those steps stops, the window shows the result but not the reason. This hub holds one guide per failure: zero peers, connected peers that serve no blocks, a sync that stalls, an old client on its own chain, and the height checks that tell them apart.

The guides explain where argentum.conf lives on each desktop, how addnode lines add reachable peers, how long the first sync takes, and how the status bar reports the validated block height and the peer count. Two pages cover the network itself: how the six proof-of-work algorithms and the 45-second block target move the tip, and how to verify height without a hosted block explorer, because the project does not run one.

Each guide starts with the current release as the first fix, then gives the settings and checks in order. The pages are short and practical, with each command or file path named exactly as the client uses it. Where the chain itself is healthy and the network is simply between blocks, the guides say so, so you do not spend time repairing a node that is waiting for the next block.

## Every sync guide, grouped by task

### Fix a client that will not sync

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md">not syncing fix</a> checks peer count, block height and client version in that order. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-zero-peers.md">zero peers guide</a> explains the no-connection state and adds reachable peers by hand. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers but no blocks steps</a> handle connections that do not deliver blocks. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-stuck-sync.md">stuck sync guide</a> separates a network stall from a local fault.

### Settings and peers

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md">addnode configuration guide</a> shows the lines to add in argentum.conf and where to put them. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">argentum.conf guide</a> gives the config file location on Windows, macOS and Linux. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">old version page</a> explains why a pre-version-4 client stops at the wrong chain and cannot send.

### Height, time and the network

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time guide</a> explains how long validation from genesis takes and what moves the clock. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">block height guide</a> shows how to read the validated height and the network tip. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md">block explorer explainer</a> covers height checks without a hosted explorer. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-network-mining.md">network mining page</a> explains the six algorithms, the 45-second target and the six-slot difficulty retarget.

## Common problems and quick fixes

| Symptom | Fix |
| --- | --- |
| Zero peers at launch | Install the current v4.14.6 release, then add peers with addnode lines and restart the client. |
| Connected peers with a frozen height | Compare the client version with the release list, then check whether another node is moving. |
| Height stuck for hours | Read the network mining page, then restart the client and watch the peer count. |
| Old client that syncs to its own chain | Install the current release and let the node validate the current chain. |
| Config file edits do nothing | Confirm the file name and folder with the argentum.conf guide before a restart. |

## Questions people ask

### Where is argentum.conf?

In the data folder: %appdata%\Argentum on Windows and ~/.argentum/ on Linux, with the configured directory on macOS. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">config file guide</a> lists each path.

### How many peers should the client have?

Enough to receive new blocks; a healthy node usually holds several connections. The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-peers-no-blocks.md">peers but no blocks guide</a> explains what to do when the count is high and the height stays still.

### Is there a block explorer for Argentum?

The project does not operate one. The wallet status bar reports the validated block height from your own node, as the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-explorer.md">block explorer explainer</a> describes.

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


## About and license

These guides cover the network side of Argentum Wallet, the official desktop client for the Argentum (ARG) proof-of-work chain. Release packages come from the argentumcoin release page, and every download has a published SHA-256 checksum to compare. The guides and the client are released under the MIT license.
