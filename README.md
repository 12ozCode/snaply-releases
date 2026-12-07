<p align="center">
  <img src="assets/snaply-banner.png" alt="Snaply — window-aware screenshots for KDE Plasma on Wayland" width="100%">
</p>

Snaply captures windows, KDE panels, and regions on **Linux x86_64 with KDE
Plasma 6 on Wayland**. It includes a quick image editor and offline text
recognition. X11 and other desktop environments are not supported.

**[Download the latest release](https://github.com/12ozCode/snaply-releases/releases/latest)** ·
[Release notes and older versions](https://github.com/12ozCode/snaply-releases/releases)

<p align="center">
  <img src="assets/selection.gif" alt="Snaply highlighting a window before capture" width="860">
</p>

## What you can do

- Select a window, panel, or region; copy it to the clipboard or save as PNG,
  JPEG, or WebP.
- Crop, annotate, and redact in **Quick Edit**, or open the capture in an
  external editor.
- Copy text from a capture using offline OCR. Snaply does not upload
  screenshots or collect telemetry.

| Quick Edit | Settings |
| --- | --- |
| ![Quick Edit with crop, redaction, and annotation tools](assets/editor.png) | ![Settings for capture format, storage, and offline OCR](assets/settings-window.png) |
| Crop, annotate, and redact without leaving Snaply. | Choose your output format, save folder, editor, and OCR languages. |

## Install

Download your chosen package and `SHA256SUMS` from the same release. In the
download directory, verify the package before running or extracting it:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

Check that your package's exact filename is listed with `OK`.

### AppImage

Make the `.AppImage` executable and run it. For example, replacing `vX.Y.Z`
with the version you downloaded:

```bash
chmod +x Snaply-vX.Y.Z-x86_64.AppImage
./Snaply-vX.Y.Z-x86_64.AppImage
```

The host needs `wl-clipboard` for copying and `kdialog` or `zenity` for
dialogs. If FUSE is unavailable, run with `APPIMAGE_EXTRACT_AND_RUN=1`.
If KWin denies screenshot access, Snaply can fall back to **Spectacle 6.8+**;
use the portable installer if you need the native KWin permission entry.

To uninstall, quit Snaply and delete the AppImage. If you integrated it with
Gearlever, remove it there instead. Your settings are kept.

### Portable tarball

Extract the `.tar.gz` and run `./install.sh` inside the extracted folder.
It installs into `~/.local` and adds the KDE launcher and capture permission
entry without root. To remove it, quit Snaply and run `./uninstall.sh` from
the same folder. Settings and added OCR models are kept.

## Get started

- **Capture:** press **Print** if the default shortcut is available, or choose
  **Take Screenshot** from the tray. Rebind shortcuts in **Settings → Shortcuts**.
- **Text:** choose **Copy Text** after selecting a region. Starting with
  v0.1.2, **Copy Text from Screen** is also in the tray menu.
- **Settings:** open it from the tray or launch with `--settings`. v0.1.1
  opens Settings on normal launch; v0.1.2 starts in the tray by default.
  Enable **Open Settings on launch** if you prefer the window.
- **Start at login:** keep the AppImage in a fixed location, then enable
  **Launch Snaply at Login** under **Settings → Integration & Automation**.

## Gearlever and updates

Add the AppImage to **Gearlever** to integrate it with your desktop. The
`.zsync` sidecar supports Gearlever and AppImageUpdate; you don't need it for
a manual download.

- **Gearlever:** quit Snaply and close remaining Quick Edit windows before
  updating. Gearlever can report **Text file busy** if Snaply is still running.
- **In Snaply:** go to **Settings → About & Updates → Download and install**.
  Snaply verifies the AppImage's SHA-256 and keeps the previous file for
  **Restore previous version**. If Gearlever still shows the old version,
  select **Reload metadata** there.

Use one update method at a time. The portable tarball does not self-update.

## License

Snaply is proprietary, closed-source software distributed free of charge.
Third-party notices are included in each download.
