# Grupedia Schema

Draw and simulate motor power and control circuits on your desktop. Switch between French and English with the language button and choose light or dark mode with the moon or sun. Projects are stored locally as `.schema` files.

[Quick start](docs/guide.md) · [Guide en français](docs/guide-fr.md) · [Report a bug](https://github.com/Grupedia/Schema/issues/new/choose)

## Download Community

Choose your computer below. These links always download the [latest stable Community release](https://github.com/Grupedia/Schema/releases/latest).

| Platform | Download | Installation |
| --- | --- | --- |
| macOS · Apple Silicon | [Disk image](https://github.com/Grupedia/Schema/releases/latest/download/Grupedia-Schema-Community-macOS-arm64.dmg) | Open the DMG and drag the app to Applications. |
| Windows · x64 | [Installer ZIP](https://github.com/Grupedia/Schema/releases/latest/download/Grupedia-Schema-Community-Windows-x64.zip) | Extract the ZIP and run Setup.exe. Requires [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). |

These preview builds lack verified publisher signatures. macOS may block the app because it is ad hoc signed and has no Apple notarization. The Windows executable is unsigned. Follow your device’s security policy.

[SHA-256 checksums](https://github.com/Grupedia/Schema/releases/latest/download/SHA256SUMS-latest.txt) · [All releases](https://github.com/Grupedia/Schema/releases)

GitHub’s automatic source archives contain the public guides and issue forms only. For the app, choose the DMG or ZIP above.

## Workspace

Use **Home** to leave the editor and resume an open project. Filter components by category and select a symbol to see its controls in the **Inspector**. The gear opens settings for language, appearance, licensing and updates.

![Star-delta motor starter in the French simulation view](docs/star-delta.png)

## Automatic updates

If you have 0.3.11, open **Aide** to update. Older versions require a manual installation. In the current release, the gear opens **Settings** and shows the installed version. The app checks at startup and every 12 hours. Choose **Mettre à jour** to install a signed update or **Plus tard** to defer. Save any changes first. For a manual check, open the gear and choose **Rechercher des mises à jour**. In earlier versions, use **Aide**.

Paste the key from your Gumroad receipt or your existing Schema key. Grupedia checks Gumroad keys with Gumroad and returns the corresponding signed license. Pro activation sends a signed license and a random device identifier to Grupedia’s Supabase service. The server records the license ID, edition, expiry, seat limit, hashed device ID and activation timestamps. Project files stay on your computer. Reconnect at least every 30 days. Use **Désactiver sur cet appareil** online to release a seat.

## Upgrading to Pro

Update to **0.3.26 or later** before activating a new key. Each trial or paid term starts at the first successful online activation of that key. Existing keys remain valid. In Community, choose **Upgrade to Pro → I already have a key**. Activation downloads, verifies, installs and opens Pro automatically. Save your projects before switching. If you already activated, choose **Manage license → Install and open Pro**. Keep your key private. A copied installer grants no paid access on its own.

[Upgrade instructions](docs/guide.md#upgrade-to-pro) · [Passer à Pro](docs/guide-fr.md#passer-à-pro)

## Feedback

Search [existing issues](https://github.com/Grupedia/Schema/issues) before submitting a report. Reports are public. Remove personal data, license keys and confidential drawings from any attachments.

Schema models ideal circuit logic for learning. It cannot establish whether a physical installation is safe.
