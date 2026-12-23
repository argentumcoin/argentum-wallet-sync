![Argentum Wallet old version guide](assets/argentum-wallet-guide-article-banner.png)

# Old Argentum Wallet Client: Why It Syncs but Cannot Send

What a 2018 install can still do and the upgrade path.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, published on 17 December 2026.

A client older than the version 4 fork boundary syncs to the chain it knows and cannot send or receive on the current chain. Reinstalling the same build changes nothing. Copy wallet.dat, install the current v4.14.6 release and let it validate the current chain.

<!-- ARTICLE-BODY-BEGIN -->

## Why the 2018 client cannot transact

The network moved on at the version 4 fork boundary. A pre-4.x client follows the old chain, shows a height that never matches the network tip and never sees current blocks. It looks like a sync problem and is a version problem.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md">dated Argentum Wallet release history</a> shows how old the install is by listing every dated release.

## Back up the wallet file first

The upgrade changes the software, not the keys. Copy wallet.dat from the data folder to two separate locations before you install anything.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet wallet.dat backup steps</a> cover the copy and the two-location rule in full.

## Install the current v4.14.6 release

Download the package for your desktop, close the old client and install v4.14.6. The new client reads the existing data folder and validates the current chain from the blocks it has stored.

Get the file for your desktop from the official <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page and run it.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md">Argentum Wallet update steps</a> cover upgrading an existing installation without losing the wallet file.

## What happens to the old wallet file

A wallet file from a 4.x install generally opens unchanged, because the file format matters and not the chain height. Keep the original file until the new client shows the expected addresses and balance.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md">old Argentum Wallet file checks</a> cover files kept from older builds and what to expect.

## FAQ

### My Argentum Wallet install is from 2018. Does it still work?

It still opens and syncs to the old chain, so it is not usable for transfers on the current network. Back up wallet.dat and move to the current release.

### Do I need to sync again after upgrading from 2018?

The new client validates the current chain on the same data folder. Expect a sync that takes hours before the balance is current.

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

- [update Argentum Wallet to the current release](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md)
- [back up Argentum Wallet wallet.dat](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md)
- [Argentum Wallet release history](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md)
- [open an old Argentum Wallet file](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
