# Welcome to the Backup
This is a backup of Simple64 by loganmc10, so that it may still be used as the original github has been removed. There are no modifications to the software and it's version "b49e10e" from January 12th 2024. Do NOT ask loganmc10 for help as this is 100% unsupported.

This emulator has been replaced by [Gopher64](https://github.com/gopher64/gopher64) in most cases as Logan started Simple64 to patch / improve mupen64plus. Eventually Logan decided they would prefer to start from scratch with Gopher64. However there are a few scenarios where Simple64 is a better pick.

1. It works better on some hardware with surprisingly similar results.
2. You won't be playing Game Boy Tower on it, but like Gopher it supports Transfer Pak otherwise.
3. Its great for "Hey You Pikachu" as it fully supports the VRU.
4. Like Gopher it fully supports the sav / srm save file type for transfer pak even if srm is unlisted.

# Linux Install
1. To install Simple64 on Linux you need the full **simple64.flatpak** file, head to releases and download it. On Bazzite double clicking the flatpak will open it in the Baazar to be installed.

2. Once installed open up another flatpak called "[Flatseal](https://flathub.org/en/apps/com.github.tchx84.Flatseal)" and toggle off "Network" access for Simple64 to prevent the program uninstalling itself. This happens because Gopher64 is it's offical replacement.

3. If you want to play VRU for games like "Hey You Pikachu", you also need to download a copy of included "**io.github.simple64.simple64.zip**" zip to place in the var directory. This will install the Voice recognition Unit pre-configured.

Directory<br>
/home/USERNAMEHERE/.var/app/io.github.simple64.simple64

# Windows Install
1. To install Simple64 on Windows you need the "**simple64-win64-b49e10e.zip**", head to releases and download it. Select "simple64-gui.exe" to run it.

2. If you want to play VRU for games like "Hey You Pikachu", you also need to download a copy of included "**vosk-model-small-en-us-0.15**" folder to place in the root of the correct windows directory. This will install the Voice recognition Unit pre-configured.

Directory<br>
C:\Users\USERNAMEHERE\AppData\Roaming\Mupen64Plus\

# Archival Content
The Original Github Archived:
https://web.archive.org/web/20260302084112/https://github.com/simple64/simple64

The Original flatpak Github:
https://github.com/flathub/io.github.simple64.simple64

The Flatpakref File Archived:
https://web.archive.org/web/20250418195543/https://flathub.org/apps/io.github.simple64.simple64

<br>**How the Full Flatpak was Made**<br>
The full simple64.flatpak was generated from "io.github.simple64.simple64.flatpakref" after I had installed it with the Bazzite Baazar.

Terminal
<br>flatpak build-bundle /var/lib/flatpak/repo simple64.flatpak io.github.simple64.simple64 stable

# Why Loganmc10 works on Gopher Now


