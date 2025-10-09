# Welcome to the EtheriumLib wiki!
EtheriumLib is a library mod for Etherium that adds useful methods and features for mod developers making mods for Etherium

---

## Namespaces

- [EtheriumLib.Assets](./Assets)
  - [AssetBundleUtils](./AssetBundleUtils)
  - [AssetBundleExtensions](./AssetBundleExtensions)
- [EtheriumLib.Debug](./Debug)
  - [CallerUtils](./CallerUtils)
  - [InspectorDebugUtils](./InspectorDebugUtils)
- [EtheriumLib.UI](./UI)
  - [ScaleformGFxUtils](./ScaleformGFxUtils)

## Misc Features
 - [EtheriumModPreloader](./EtheriumModPreloader)
---

## Requirements
- **BepInEx**
- **Etherium**

---

## Usage
Add a reference to `EtheriumLib.dll` in your project's dependencies

```csharp
using EtheriumLib.Assets;
using EtheriumLib.Debug;
using EtheriumLib.UI;
```

And add the attribute `[BepInDependency("EtheriumLib")]` underneath the attribute `[BepInProcess("Etherium.exe")]` in your Plugin.cs file

---

## Installation
1. Download EtheriumLib
2. Place the EtheriumLib DLL into the BepInEx/plugins directory
3. Place the EtheriumModPreloader DLL into the BepInEx/patchers directory.