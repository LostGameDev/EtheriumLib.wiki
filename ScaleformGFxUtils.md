# EtheriumLib.UI.ScaleformGFxUtils

The `ScaleformGFxUtils` class provides helper methods for altering ScaleformGFx files.  

---

## Summary

| Method | Description |
|--------|--------------|
| [`RegisterOverride`]() | Registers an SWF file override to replace a vanilla SWF file with a custom one. |
| [`TryGetOverride`]() | Gets the override path of a registered SWF file override. |

---

## Namespace
[EtheriumLib.UI](./UI)

---

## Methods

### `RegisterOverride(BaseUnityPlugin callerPlugin, string swfName, string swfReplacementPath)`
Registers an SWF file override to replace a vanilla SWF file with a custom one.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `callerPlugin` | `BaseUnityPlugin` | The plugin calling this method — used to fetch its GUID for logging. |
| `swfName` | `string` | The filename of the SWF file being replaced. |
| `swfReplacementPath` | `string` | The full path to the new SWF file. |

#### Example
```csharp
using BepInEx;
using EtheriumLib.UI;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	// Assets Folder
	public static string AssetsFolderPath = Path.Combine(Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location), "Assets");
	// SWF Filepath
	public static string CustomMainMenuSWF = Path.Combine(AssetsFolderPath, "CustomMainMenu.swf");

	private void Start()
	{
		ScaleformGFxUtils.RegisterOverride(this, "MainMenu.swf", CustomMainMenuSWF);
	}
}
```
### `TryGetOverride(string swfName, out string overridePath)`
Gets the override path of a registered SWF file override

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `swfName` | `string` | The name of the SWF file that is being replaced. |
| `overridePath` | `string` | The full path of the custom SWF file. |

#### Example
```csharp
using BepInEx;
using EtheriumLib.UI;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void MyMethod(string originalSWFName)
	{
		if (ScaleformGFxUtils.TryGetOverride(originalSWFName, out var overridePath))
		{
			Plugin.Logger.LogInfo($"Original SWF file: {originalSWFName} is being overridden by: {overridePath}");
		}
	}
}
```