# EtheriumModPreloader
EtheriumModPreloader is a preloader designed to compliment the main EtheriumLib plugin. It extracts .etheriummod files at runtime, allowing developers to compress their plugins down into one single .etheriummod file for people to use.

## Features

- Pre-chainloader execution: Runs before BepInEx initializes to prepare mods.
- Automatic mod extraction: Extracts .etheriummod files to a temporary folder for runtime use.
- Safe cleanup: Removes temporary files after the game exits.
- Developer-friendly: Integrates seamlessly with the EtheriumModPackager tool for packaging mods.

## Installation

1. Place the EtheriumLib DLL into the BepInEx/plugins directory
2. Place the EtheriumModPreloader DLL into the BepInEx/patchers directory.
3. Place any .etheriummod files into the BepInEx/plugins folder. The preloader will automatically extract and prepare them at game startup.

## Developer Integration

Developers creating mods for Etherium-powered games can follow these steps:
1. Prepare your mod files (DLLs, assets, etc.) in a folder.
2. Package your mod into a .etheriummod file using EtheriumModPackager:
[Download EtheriumModPackager](https://github.com/LostGameDev/EtheriumModPackager/releases)
3. Place the generated .etheriummod file in the BepInEx\plugins folder alongside EtheriumModPreloader.
4. The preloader will automatically extract your mod files to a temporary location at runtime, making them available to the game.

_Tip: Ensure your main DLL file has the correct version info if you want the .etheriummod filename to include the version._

## Notes

- The temporary mods folder is _TempEtheriumMods inside BepInEx/plugins, this folder is deleted when the game closes (Assuming the game shut down normally and was not forcibly closed/crashed) _or_ when the game first starts (To ensure old _TempEtheriumMods folders do not persist if they didn't get deleted).
- .etheriummod files include all folder contents at the root of the archive.
- **ONLY** normal plugins can be packaged into .etheriummod files, preloader plugins _cannot_ be packaged as .etheriummod files