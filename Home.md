# Welcome to the EtheriumLib wiki!
EtheriumLib is a library mod for Etherium that adds useful methods and features for mod developers making mods for Etherium

---

## Namespaces

- [EtheriumLib.Assets](./Assets)
  - [AssetBundleUtils](./AssetBundleUtils)
- [EtheriumLib.Debug](./Debug)
  - [CallerUtils](./CallerUtils)
  - [InspectorDebugUtils](./InspectorDebugUtils)
- [EtheriumLib.UI](./UI)
  - [ScaleformGFxUtils](./ScaleformGFxUtils)

## Misc Features

- [Misc](./Misc)
  - [EtheriumModPreloader](./EtheriumModPreloader)
  - [AssetBundleExtensions](./AssetBundleExtensions)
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
```