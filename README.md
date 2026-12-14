# Larp Launcher

One place for all your games on Windows: Steam, Epic Games, other PC games, launchers like the Minecraft Launcher, and emulators.

- Finds installed Steam and Epic games automatically
- Add any PC game, launcher, or emulator and its games
- Finds cover art online, or use your own and move and resize it
- Drag games into your own order, pin favorites, and track playtime
- 57 themes, plus options to start with Windows and hide what you don't use

## Download

Get the latest version from the [Releases page](../../releases/latest):

- **Setup.exe** installs Larp Launcher with a Start menu shortcut and an uninstaller.
- **Portable.exe** runs without installing.

Windows may show "Windows protected your PC", because the app isn't code-signed. Click **More info**, then **Run anyway**.

For more cover art, add a free SteamGridDB API key in **Settings > Cover art**.

## Building it yourself

Install Rust from [rustup.rs](https://rustup.rs) with the Visual Studio C++ Build Tools option, then double-click `build.bat`. It makes `Larp Launcher.exe` in the same folder.

## Publishing a new version

On GitHub, open **Actions**, choose **Release**, click **Run workflow**, and type a version number higher than the last one (for example `1.0.1`). In about 10 to 15 minutes the new version appears on the Releases page.
