# EtheriumLib.Debug.CallerUtils

The `CallerUtils` class provides debug methods used to get information about a plugin.  
This is useful for logging which plugins called what methods, and is used in EtheriumLib itself.

---

## Summary

| Method | Description |
|--------|--------------|
| [`GetPluginGUID`](#getpluginguidbaseunityplugin-plugin) | Gets the ID of the plugin. |
| [`GetPluginName`](#getpluginnamebaseunityplugin-plugin) | Gets the Name of the plugin. |
| [`GetPluginVersion`](#getpluginversionbaseunityplugin-plugin) | Gets the Version of the plugin as a string. |

---

## Namespace
[EtheriumLib.Debug](./Debug)

---

## Methods

### `GetPluginGUID(BaseUnityPlugin plugin)`
Gets the ID of the plugin.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `plugin` | `BaseUnityPlugin` | The plugin to get the GUID of. |

#### Returns
`plugin.Info.Metadata.GUID` — The GUID string of `plugin`.

#### Example
```csharp
using BepInEx;
using EtheriumLib.Debug;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void static MyMethod(BaseUnityPlugin callerPlugin)
	{
		string modId = CallerUtils.GetPluginGUID(callerPlugin);
		Logger.LogInfo($"Method called by: {modId}");
	}
}
```
### `GetPluginName(BaseUnityPlugin plugin)`
Gets the name of the plugin.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `plugin` | `BaseUnityPlugin` | The plugin to get the name of. |

#### Returns
`plugin.Info.Metadata.Name` — The name string of `plugin`.

#### Example
```csharp
using BepInEx;
using EtheriumLib.Debug;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void static MyMethod(BaseUnityPlugin callerPlugin)
	{
		string modName = CallerUtils.GetPluginName(callerPlugin);
		Logger.LogInfo($"Method called by: {modName}");
	}
}
```
### `GetPluginVersion(BaseUnityPlugin plugin)`
Gets the version of the plugin as a string.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `plugin` | `BaseUnityPlugin` | The plugin to get the version of. |

#### Returns
`plugin.Info.Metadata.Version.ToString()` — The version number of `plugin` as a string .

#### Example
```csharp
using BepInEx;
using EtheriumLib.Debug;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void static MyMethod(BaseUnityPlugin callerPlugin)
	{
		string modName = CallerUtils.GetPluginName(callerPlugin);
		string modVersion = CallerUtils.GetPluginVersion(callerPlugin);

		Logger.LogInfo($"Method called by: {modName}, Version: {modVersion}");
	}
}
```