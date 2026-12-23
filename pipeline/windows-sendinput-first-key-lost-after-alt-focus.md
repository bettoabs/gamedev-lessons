# Windows: the first simulated key vanishes after focusing a game window with the Alt trick

**Context:** a script starts a built game, brings its window to the front and sends real key presses with `SendInput`,
to test it without a person. Windows blocks `SetForegroundWindow` from background programs, and the usual trick is to
press Alt around the call.

**The insight:** if Alt goes *down* before `SetForegroundWindow` and *up* after it, the game's window receives a lone Alt
release. Windows treats that as "open the window's menu" and the next key goes to the menu instead of the game. So
exactly one key is lost after each focus change. It looks like a bug in the game's input code, or like a game that
isn't ready yet. Waiting longer doesn't help.

**Fix / pattern:**
1. Tap Alt completely first, then focus:
```powershell
[W]::Key(0x12, $false); [W]::Key(0x12, $true)          # Alt down and up, still in the old window
[void][W]::SetForegroundWindow($game.MainWindowHandle)
Start-Sleep -Milliseconds 150
```
2. Check `GetForegroundWindow()` before every key, and stop if it isn't the game, so keys never land in another program.
3. Give the game a switch that logs each step it takes, and compare the count with the keys sent.

**Common mistake:** adding longer waits, or changing the game's input code, before counting which keys really arrived.
