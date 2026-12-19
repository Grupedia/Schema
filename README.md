# Grupedia Schema

Draw and simulate motor power and control circuits on your desktop. Switch between French and English with the language button and choose light or dark mode with the moon or sun. Projects are stored locally as `.schema` files.

[Quick start](docs/guide.md) · [Guide en français](docs/guide-fr.md) · [Report a bug](https://github.com/Grupedia/Schema/issues/new/choose)

## Download Community 0.3.20

| Platform | Download | Installation |
| --- | --- | --- |
| macOS · Apple Silicon | [Disk image](https://github.com/Grupedia/Schema/releases/download/v0.3.20/Grupedia-Schema-Community-0.3.20-macOS-arm64.dmg) | Open the DMG and drag the app to Applications. |
| Windows · x64 | [Installer ZIP](https://github.com/Grupedia/Schema/releases/download/v0.3.20/Grupedia-Schema-Community-0.3.20-Windows-x64.zip) | Extract the ZIP and run Setup.exe. Requires [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). |

These preview builds lack verified publisher signatures. macOS may block the app because it is ad hoc signed and has no Apple notarization. The Windows executable is unsigned. Follow your device’s security policy.

[SHA-256 checksums](https://github.com/Grupedia/Schema/releases/download/v0.3.20/SHA256SUMS.txt) · [All releases](https://github.com/Grupedia/Schema/releases)

GitHub’s automatic source archives contain the public guides and issue forms only. For the app, choose the DMG or ZIP above.

![Star-delta motor starter in the French simulation view](docs/star-delta.png)

## Automatic updates

If you have 0.3.11, open **Aide** to update. Older versions require a manual installation. Check the installed version in **Aide**. The app checks at startup and every 12 hours. Choose **Mettre à jour** to install a signed update or **Plus tard** to defer. Save any changes first. For a manual check, open **Aide**.

Pro activation sends a signed license and a random device identifier to Grupedia’s Supabase service. The server records the license ID, edition, expiry, seat limit, hashed device ID and activation timestamps. Project files stay on your computer. Reconnect at least every 30 days. Use **Désactiver sur cet appareil** online to release a seat.

## Upgrading to Pro

Save your projects and install the latest Community version. Choose **Upgrade to Pro** (**Passer à Pro**) on the home screen or in the editor. A valid paid license changes the window title to Grupedia Schema Pro. Install the private Pro package to use paid tools. Six-month keys require version 0.3.20 or later. Never post a license or a delivery ZIP in an issue.

[Upgrade instructions](docs/guide.md#upgrade-to-pro) · [Passer à Pro](docs/guide-fr.md#passer-à-pro)

## Feedback

Search [existing issues](https://github.com/Grupedia/Schema/issues) before submitting a report. Reports are public. Remove personal data, license keys and confidential drawings from any attachments.

Schema models ideal circuit logic for learning. It cannot establish whether a physical installation is safe.
