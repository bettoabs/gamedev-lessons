# Unity: static fields keep last Play's values when domain reload is off

## Context
The project has **Edit → Project Settings → Editor → Enter Play Mode Options** turned on with
**Reload Domain** off (faster Play). You keep game state in a `static` class between scenes
(a "session" or "game manager" holder).

## The insight
Without a domain reload, scripts aren't reloaded when Play starts, so **every static field keeps
its value from the previous Play session**. The game looks as if it "remembers" things it shouldn't:
deleting a save file does nothing, because the old run is still in memory and gets saved straight back.
Nothing errors; the bug only shows in the Editor (a built game always starts fresh).

## Fix / pattern
Reset each static holder when Play starts:

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
private static void ResetOnPlay() { run = null; profile = null; }
```

Also unsubscribe static event handlers there. Editor buttons that change saved data (e.g. "Delete save")
should clear the in-memory copy too.

To check whether a project is affected: `ProjectSettings/EditorSettings.asset` has
`m_EnterPlayModeOptionsEnabled: 1` and `m_EnterPlayModeOptions` with bit 1 set (Disable Domain Reload).

## Common mistake
Assuming "stop Play, press Play" starts from a clean slate, and debugging the save code instead of the
statics. Tests that run in a fresh batchmode Editor won't catch it either: it needs two Plays in one Editor session.
