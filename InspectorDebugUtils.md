# EtheriumLib.Debug.InspectorDebugUtils

The `InspectorDebugUtils` class provides debug methods used to get information about GameObjects in a specific scene.  
This is useful for figuring out what GameObjects a scene has, and how those GameObjects are configured.

---

## Summary

| Method | Description |
|--------|--------------|
| [`PrintHierarchy`](#printhierarchygameobject-parent--null) | Prints the object hierarchy of a scene, or the hierarchy of a specific GameObject. |
| [`PrintComponents`](#printcomponentsgameobject-gameobject) | Lists all the components of a specific GameObject. |
| [`PrintComponentInfo`](#printcomponentinfocomponent-component-string-indent---) | Prints all the information about a specific component from a specific GameObject. |

---

## Namespace
[EtheriumLib.Debug](./Debug)

---

## Methods

### `PrintHierarchy(GameObject parent = null)`
Prints the object hierarchy of a scene, or the hierarchy of a specific GameObject

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `parent` | `GameObject` | The GameObject to print the hierarchy of, if parent is null the function will instead print the entire scene hierarchy. |

#### Example
```csharp
using BepInEx;
using EtheriumLib.Debug;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void Start()
	{
		//Print every GameObject in the scene
		InspectorDebugUtils.PrintHierarchy();
	}
}
```
### `PrintComponents(GameObject gameObject)`
Gets all the components of a specific GameObject

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `gameObject` | `GameObject` | The GameObject to list the components of. |

#### Example
```csharp
using BepInEx;
using EtheriumLib.Debug;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void static MyMethod(GameObject MyGameObject)
	{
		PrintComponents(MyGameObject);
	}
}
```
### `PrintComponentInfo(Component component, string indent = "-")`
Gets all the information about a specific component from a specific GameObject

#### Parameters
| Name | Type | Description |
|------|------|--------------|
| `component` | `Component` | The component to list the information of. |
| `indent` | `string` | The string to use for the indent of each value, defaults to "-". |

#### Example
```csharp
using BepInEx;
using EtheriumLib.Debug;
using UnityEngine;

public class ExamplePlugin : BaseUnityPlugin
{
	public void static MyMethod(Component MyComponent)
	{
		PrintComponentInfo(MyComponent);
	}
}
```