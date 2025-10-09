# EtheriumLib.Assets.AssetBundleExtensions

The `AssetBundleExtensions` class is a small extension for the unity AssetBundle class that sets and gets the name property of the AssetBundle.  

---

## Summary

| Method | Description |
|--------|--------------|
| [`SetName`]() | Sets the name of the AssetBundle. |
| [`GetName`]() | Gets the name of the AssetBundle. |

---

## Namespace
[EtheriumLib.Assets](./Assets)

---

## Methods

### `SetName(this AssetBundle bundle, string name)`
Sets the name of the AssetBundle.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `bundle` | `AssetBundle` | The bundle having its name set. |
| `name` | `string` | The name being given to the AssetBundle. |

#### Example
```csharp
using BepInEx;
using EtheriumLib.Assets;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void MyMethod(AssetBundle assetBundle)
	{
		// Set the name via the extension
		assetBundle.SetName(bundleName);
	}
}
```
### `GetName(this AssetBundle bundle)`
Gets the name of the AssetBundle.

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `bundle` | `AssetBundle` | The bundle to get the name of. |

#### Example
```csharp
using BepInEx;
using EtheriumLib.Assets;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void MyMethod(AssetBundle assetBundle)
	{
		Logger.LogInfo($"The name of the AssetBundle is: {assetBundle.GetName()}");
	}
}
```