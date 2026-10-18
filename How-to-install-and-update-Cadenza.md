Cadenza runs on **Linux and Windows**. Choose the installer for your system, open the app, and save a small presentation before starting a longer project.

## Choose a download

Open the project's [Releases page](https://github.com/rodolfo-viana/cadenza/releases) and expand **Assets** for the version you want. The table below uses `VERSION` in place of the release number; download the actual filename shown there.

| System | File to download | How to install |
| --- | --- | --- |
| Windows 10 or 11, 64-bit | `Cadenza_VERSION_x64-setup.exe` or the `.msi` installer | Open the installer and follow its prompts. Choose one format. |
| Debian or Ubuntu, 64-bit | `Cadenza_VERSION_amd64.deb` | Install with your package manager, or the command below. |
| Fedora or openSUSE, 64-bit | `Cadenza-VERSION-1.x86_64.rpm` | Install with `dnf` or `zypper`. |
| Other Linux distributions, 64-bit | `Cadenza_VERSION_amd64.AppImage` | Make the file executable, then run it. |

The `.sig` files and `latest.json` support automatic updates; they are not installers. **Source code** archives are for building the app yourself. Current releases do not include macOS builds.

## Install on Windows

Run the downloaded `.exe` or `.msi`. The installer can install Microsoft WebView2 if it is missing. Finish the installation, then open **Cadenza** from the Start menu.

The installers are currently unsigned. If SmartScreen shows an unrecognized-app prompt, first check that you downloaded the file from this project's GitHub release. **More info > Run anyway** continues with that installer.

## Install on Linux

Open a terminal in the folder containing the download. Replace `VERSION` below with the number in your filename. Run only the command for your distribution:

```bash
# Debian / Ubuntu
sudo apt install ./Cadenza_VERSION_amd64.deb

# Fedora
sudo dnf install ./Cadenza-VERSION-1.x86_64.rpm

# openSUSE
sudo zypper install ./Cadenza-VERSION-1.x86_64.rpm
```

The `.deb` and `.rpm` packages require WebKitGTK 4.1. For an AppImage, no package-manager installation is needed:

```bash
chmod +x ./Cadenza_VERSION_amd64.AppImage
./Cadenza_VERSION_amd64.AppImage
```

Keep the AppImage in a folder where you have write permission so it can update itself. For distribution requirements and building from source, see the project's [README](https://github.com/rodolfo-viana/cadenza#download).

## First launch

The welcome screen lets you make a presentation from a theme or open an existing `.cadenza` file.

![Cadenza's welcome screen, with the theme choices and open command marked](images/first-1-welcome.png)

1. Choose a theme to create a presentation.
2. Change the title, then press **Ctrl+S** to save it.
3. Press **F5** to try the show and **Esc** to return to editing.
4. Use **Menu > Settings… > Language** if you want another interface language.

Continue with [[How to make your first presentation]]. The screenshots in this wiki use the English interface.

## Keep Cadenza up to date

Automatic updating is available in installed packages from **0.3.3 onward**. Builds run directly from the source tree do not offer the updater. See the [0.3.3 release notes](https://github.com/rodolfo-viana/cadenza/releases/tag/v0.3.3) for its introduction.

1. Save your presentations.
2. Choose **Menu > Check for Updates…**, or **Menu > Settings… > Updates > Check Now**.
3. If an update is available, download it and follow the installation prompt. Linux `.deb` and `.rpm` updates ask for your system password; Windows may request permission to install.
4. Cadenza restarts and reopens the presentations that were open. Check the version under **Menu > About Cadenza**.

**Check for updates when Cadenza starts** controls the automatic check in Settings. Turning it off still leaves manual checking available. If updating fails, or you have version 0.3.2 or earlier, download and install a newer package from Releases yourself.

For startup, media and recovery problems, see [[Troubleshooting]].
