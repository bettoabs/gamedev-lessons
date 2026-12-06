# Unity: scene-builder script saves empty references (NewScene unloads assets loaded before it)

**Context:** an editor script builds a scene from code: it loads some assets with
`AssetDatabase.LoadAssetAtPath`, calls `EditorSceneManager.NewScene(..., NewSceneMode.Single)`, adds a component and
assigns the assets to its fields with `SerializedObject` / `objectReferenceValue`. No error, but the saved scene has
`{fileID: 0}` in those fields and the game fails at Play time ("no asset assigned").

**The insight:** opening a new scene in Single mode unloads assets that nothing references yet. The C# variables still
look non-null (`GetType()` works), but the Unity objects behind them are gone: `EditorUtility.IsPersistent(asset)`
is false and `MonoScript.FromScriptableObject` returns null. Unity then **silently** rejects the assignment:
`objectReferenceValue` stays null and `ApplyModifiedProperties()` returns `false`. It doesn't always bite
(a builder that loaded only TextAssets this way worked fine), which makes it confusing.

**Fix / pattern:**
1. Create the new scene **first**, then load the assets you'll assign.
2. After `ApplyModifiedPropertiesWithoutUndo()`, check its return value and read each reference back from a fresh
   `SerializedObject`; throw if any is null. Then the builder fails loudly instead of the game failing later.

```csharp
var scene = EditorSceneManager.NewScene(NewSceneSetup.EmptyScene, NewSceneMode.Single); // first
var data = AssetDatabase.LoadAssetAtPath<MyData>(path);                                  // then load
// ... add component, set objectReferenceValue ...
if (!so.ApplyModifiedPropertiesWithoutUndo()) throw new InvalidOperationException("references didn't stick");
```

**Common mistake:** assuming the asset path or field name is wrong and changing those. Check
`EditorUtility.IsPersistent(asset)` at the moment of assignment first: if it's false, it's the load order.
