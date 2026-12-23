![Argentum Wallet config file guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Config File: Where argentum.conf Lives

Find, create and name argentum.conf on Windows, macOS and Linux.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; it reads the same argentum.conf path.

argentum.conf sits in the Argentum Wallet data folder: %appdata%\Argentum on Windows and ~/.argentum/ on Linux. On macOS it sits in the client's configured data directory. The file holds node settings such as addnode lines; create it as plain text if it is absent.

<!-- ARTICLE-BODY-BEGIN -->

## Locate the data folder first

The file lives inside the data folder. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">Argentum Wallet data folder on each system</a> shows how to reach it.

| System | Data folder | Settings file |
| --- | --- | --- |
| Windows | %appdata%\Argentum | argentum.conf |
| Linux | ~/.argentum/ | argentum.conf |
| macOS | configured data directory | argentum.conf |

## Create the file as plain text

If argentum.conf is absent, create it as a plain text file with that exact name. The client ignores a misnamed file, so check the name before you restart.

## Check the Windows file extension

On Windows, File Explorer hides known extensions by default. A file saved as argentum.conf can become argentum.conf.txt without any warning. Turn on file name extensions in Explorer and confirm the name ends in .conf.

## Node settings kept in the file

The common entry is addnode; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-addnode-config.md">format for argentum.conf addnode lines</a> shows how to add peers.

A daemon built from the source tree reads the same file; the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md">Argentum Wallet command line tools</a> cover headless use.

The current release, v4.14.6, reads the same settings path: get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### What does argentum.conf contain?

Node settings, including any addnode lines you added. It does not hold keys; those live in wallet.dat in the same folder.

### Can I delete argentum.conf?

You can, but you lose your node settings, including addnode lines. Losing the file costs reconfiguration, not funds.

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
- [Argentum Wallet data folder on each system](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md)
- [Argentum Wallet command line tools](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
