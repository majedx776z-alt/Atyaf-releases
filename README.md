# ORVIA downloads

ORVIA is a self-hosted media library for movies, series, and anime. Run it on one computer, then watch from a browser or the Android app on other devices in your home.

**[Open the latest release](https://github.com/majedx776z-alt/ORVIA-releases/releases/latest)** to download the file for your device.

## Which file should I choose?

| Device | File in the release | What it does |
| --- | --- | --- |
| Windows PC hosting your library | `ORVIA-Server-<version>-windows-x64-setup.exe` | Runs in the background; use a browser on this or other devices. |
| Windows PC with a desktop window | `ORVIA-Desktop-<version>-windows-x64-setup.exe` | Runs the server and interface in one app. |
| Android phone or tablet | `ORVIA-<version>-android.apk` | Client app; needs an ORVIA server. |
| Android TV / Google TV | `ORVIA-TV-<version>-android.apk` | TV client with remote control navigation; needs an ORVIA server. |

**Server** hosts your library. **Desktop** includes the server and opens its own window. `x64`, `x86_64`, and `amd64` all mean 64-bit Intel/AMD devices.

Set up the server on one device, then open `http://<server-address>:3000` from other devices on the same network. For a Windows server without an installer, choose `orvia-server-<version>-windows-x86_64.zip` under release assets.

The installed app can update from **Settings → Updates**. Each release includes `SHA256SUMS` for verifying downloads.
