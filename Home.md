# Welcome to the EtheriumLib wiki!
EtheriumLib is a library mod for Etherium that adds useful methods and features for mod developers making mods for Etherium

---

## Namespaces

- [EtheriumLib.Assets](./Assets)
  - [AssetBundleUtils](./Assets/AssetBundleUtils)
- [EtheriumLib.Debug](./Debug)
  - [CallerUtils](./Debug/CallerUtils)
  - [InspectorDebugUtils](./Debug/InspectorDebugUtils)
- [EtheriumLib.UI](./UI)
  - [ScaleformGFxUtils](./UI/ScaleformGFxUtils)

## Misc Features

- [Misc](./Misc)
  - [EtheriumModPreloader](./Misc/EtheriumModPreloader)
  - [AssetBundleExtensions](./Misc/AssetBundleExtensions)
---

## Requirements
- **BepInEx**
- **Etherium**

---

## Usage
Add a reference to `EtheriumLib.dll` in your project and copy it to your BepInEx `plugins/` folder.

```csharp
using EtheriumLib.Assets;
using EtheriumLib.Debug;
using EtheriumLib.UI;