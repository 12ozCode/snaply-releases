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
- Crop, zoom, annotate, redact, or extract text in **Quick Edit**, or open the
  capture in an external editor.
- Copy text from a capture using offline OCR, with optional language models
  managed from Settings. Snaply does not upload screenshots or collect
  telemetry.

| Quick Edit | Settings |
| --- | --- |
| ![Quick Edit with crop presets, redaction, annotation, and OCR tools](assets/editor.png) | ![Snaply Settings with capture format, storage, editor, and offline OCR options](assets/settings-window.png) |
| Crop, annotate, redact, or extract text without leaving Snaply. | Choose your output format, save folder, editor, OCR languages, and integration options. |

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
- **Text:** right-click the tray icon and choose **Copy Text from Screen**, or
  use the OCR region shortcut. Install or remove language models under
  **Settings → General → OCR / Text Recognition → Manage Languages**.
- **Settings:** Snaply starts in the tray by default. Open **Settings** from
  the tray or launch with `--settings`; enable **Open Settings on launch**
  under **Settings → Integration & Automation** if you prefer it to open
  automatically.
- **Start at login:** keep the AppImage in a fixed location, then enable
  **Launch Snaply at Login** under **Settings → Integration & Automation**.

## Gearlever and updates

Add the AppImage to **Gearlever** to integrate it with your desktop. The
`.zsync` sidecar supports Gearlever and AppImageUpdate; you don't need it for
a manual download.

Snaply detects whether its AppImage is standalone or managed by Gear Lever
and offers the matching action in **Settings → About & Updates** and in the
Quick Edit update notice:

- **Standalone AppImage — Update & Restart:** downloads the release, verifies
  the AppImage SHA-256, replaces it atomically and keeps the previous file for
  **Restore previous version**.
- **Gear Lever-managed AppImage — Update via Gear Lever:** closes Quick Edit
  windows (prompting to save unsaved work) and asks Gear Lever to update that
  specific Snaply file. Snaply verifies the new version and metadata before
  reopening prepared editor sessions. If delegation is unavailable, **Open
  Gear Lever** is offered instead; Snaply does not replace a managed file
  itself.
- **Other installations** show **View Release** so you can download the package
  manually. The portable tarball does not self-update.
- Update notices can be dismissed with **Later** in Quick Edit. Unapplied
  Settings changes prompt **Apply**, **Discard**, or **Cancel** before an
  update restarts Snaply.
- You can still update manually in Gear Lever, but quit Snaply and close
  remaining Quick Edit windows first: Gear Lever writes the file in place and
  can report **Text file busy** while Snaply is running. If Gear Lever still
  shows the old version after an in-app update, select **Reload metadata**
  there.

Use one update method at a time.

## License

Snaply is proprietary, closed-source software distributed free of charge.
Third-party notices are included in each download.
