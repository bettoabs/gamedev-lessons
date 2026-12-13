# Changing an AssetPostprocessor's import rule may not reimport existing assets

**Context:** you add or change a setting in a Unity `AssetPostprocessor` (e.g. `importer.isReadable = true` in
`OnPreprocessTexture`) and raise `GetVersion()` so every asset it handles is imported again.

**The insight:** the version bump is supposed to trigger a reimport, but it can silently not happen, e.g. when the
script compiles while the Editor is busy or closing. Nothing errors: the `.meta` files keep the old value
(`isReadable: 0`), and the problem only shows when code relies on the new setting at runtime ("texture isn't
readable"). Logs show no import of the assets at all.

**Fix / pattern:**
- Add a menu command that forces the reimport, usable headless too:
  ```csharp
  [MenuItem("Tools/Reimport Card Art")]
  public static void Reimport()
  {
      foreach (string guid in AssetDatabase.FindAssets("t:Texture2D", new[] { "Assets/Art/Cards" }))
          AssetDatabase.ImportAsset(AssetDatabase.GUIDToAssetPath(guid), ImportAssetOptions.ForceUpdate);
  }
  ```
  Headless: `Unity.exe -batchmode -quit -projectPath <p> -executeMethod MyNamespace.MyClass.Reimport`.
- Check one `.meta` afterwards: the forced import writes the new value there. Commit those `.meta` files, so the
  setting no longer depends on anyone's Editor reimporting.
- Add a test that loads one imported asset and asserts the setting (e.g. `texture.isReadable`).

**Common mistake:** trusting the version bump alone, and debugging the runtime code when the import is what never
ran.
