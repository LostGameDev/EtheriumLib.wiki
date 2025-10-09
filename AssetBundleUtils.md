# EtheriumLib.Assets.AssetBundleUtils

The `AssetBundleUtils` class provides helper methods for loading and retrieving assets from Unity AssetBundles in Etherium mods.  
It integrates with BepInEx for logging and automatically includes the calling mod’s GUID in log entries.

---

## Summary

| Method | Description |
|--------|--------------|
| [`LoadAssetBundle`](#loadassetbundlebaseunityplugin-callerplugin-string-bundlename-string-assetspath) | Loads an AssetBundle file and assigns it a name. |
| [`LoadPrefabFromAssetBundle`](#loadprefabfromassetbundlebaseunityplugin-callerplugin-assetbundle-assetbundle-string-prefabname) | Loads a prefab from a given AssetBundle. |

---

## Namespace
[EtheriumLib.Assets](./Assets)

---

## Methods

### `LoadAssetBundle(BaseUnityPlugin callerPlugin, string bundleName, string assetsPath)`
Loads an AssetBundle file from disk.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `callerPlugin` | `BaseUnityPlugin` | The plugin calling this method — used to fetch its GUID for logging. |
| `bundleName` | `string` | The filename of the AssetBundle. |
| `assetsPath` | `string` | The full directory path where the AssetBundle is located. |

#### Returns
`AssetBundle` — The loaded AssetBundle, or `null` if the file failed to load.

#### Logging
When debug logging is enabled (`Plugin.configDebugLogging.Value`), the method logs detailed load information.

#### Example
```csharp
using BepInEx;
using EtheriumLib.Assets;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	void Start()
	{
		string assetsDir = Path.Combine(Paths.PluginPath, "MyMod/Assets");
		var bundle = AssetBundleUtils.LoadAssetBundle(this, "models", assetsDir);

		if (bundle != null)
		{
			Logger.LogInfo("Bundle successfully loaded!");
		}
	}
}
```
### `LoadPrefabFromAssetBundle(BaseUnityPlugin callerPlugin, AssetBundle assetBundle, string prefabName)`
Loads a prefab `GameObject` from a previously loaded AssetBundle.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `callerPlugin` | `BaseUnityPlugin` | The calling plugin — used for identifying logs. |
| `assetBundle` | `AssetBundle` | The loaded AssetBundle instance. |
| `prefabName` | `string` | The name of the prefab inside the bundle. |

#### Returns
`GameObject` — The loaded prefab object, or `null` if it failed to load.

#### Logging
Logs detailed messages when debug logging is enabled.

#### Example
```csharp
using BepInEx;
using EtheriumLib.Assets;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	void Start()
	{
		string assetsDir = Path.Combine(Paths.PluginPath, "MyMod/Assets");
		var bundle = AssetBundleUtils.LoadAssetBundle(this, "models", assetsDir);

		var prefab = AssetBundleUtils.LoadPrefabFromAssetBundle(this, bundle, "Spaceship");

		if (prefab != null)
		{
			GameObject.Instantiate(prefab, Vector3.zero, Quaternion.identity);
		}
	}
}

