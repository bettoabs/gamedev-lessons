# Automatic tests that write into the player's real save

**Context:** a game that saves by itself, also when its scene closes, and tests that switch a static "save folder" to a temporary one.

**The insight:** the clean-up of a test runs *before* the scene is unloaded. The test sets the folder back to the real one, then the old scene closes, saves one last time, and writes the test's world into the player's folder. All tests can still pass.

**Fix / pattern**
- Read the folder once, when the save object is made, and keep it in that object. A game that is still closing can then never write anywhere else.
- Before a test deletes old save files, destroy the game object of the test before. Otherwise its last save brings the files back.
- After a test run, list the real save folder and check that nothing is new.
- Don't write on closing when nothing changed. With "new file replaces old, old becomes backup", a second identical save turns the backup into a copy of the newest file.

```csharp
public GameSave() { folder = TestFolder ?? Application.persistentDataPath; }   // chosen once
```

**Common mistake:** reading a static path property at the moment of writing.
