# Code inside `#if UNITY_EDITOR` that runtime code reads breaks the player build

## Context
A ScriptableObject (an art library, a content list) has editor-only "fill" methods that an Editor tool calls, wrapped
in `#if UNITY_EDITOR`. Later you add a new field and its public getter next to those methods.

## The insight
The Editor, Play mode and every EditMode/PlayMode test compile with `UNITY_EDITOR` defined, so everything passes. The
player build strips the block, and any runtime script that reads the getter fails with
`error CS1061: '...' does not contain a definition for '...'`, only when you build.

## Fix / pattern
- Inside `#if UNITY_EDITOR` put only methods the Editor tools call (name them `Editor...` so it's obvious).
- Getters and anything the game reads go above the block.
- Make a real player build every few features, not only at the end: tests won't catch this.

```csharp
public Sprite MapBackground => mapBackground;            // runtime: outside

#if UNITY_EDITOR
public void EditorFillMapBackground(Sprite s) => mapBackground = s;   // Editor tool only
#endif
```

## Common mistake
Adding a new member by pasting it next to the "similar" ones, which happen to sit inside the editor-only block.
