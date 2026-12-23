# Unity's Input System ignores a mouse moved with SetCursorPos until a button is pressed

**Context:** a script tests a built Unity game on Windows with simulated input: `SetCursorPos` to place the pointer, then
`mouse_event` or `SendInput` for clicks. The game uses the Input System package.

**The insight:** clicks land in the right place, because a button event carries the pointer's position. A plain move
does not arrive: `Mouse.current.position` keeps its old value. So clicking and dragging pass, while everything that
reacts to hovering (previews, highlights, tooltips) looks broken. Nudging with one relative step right and one left
didn't help either.

**Fix / pattern:** send the move itself as input, with absolute coordinates:
```csharp
// MOUSEEVENTF_MOVE | MOUSEEVENTF_ABSOLUTE; 0..65535 covers the primary screen
input.mi.flags = 0x8001;
input.mi.dx = (int)((x * 65536L + 32768) / GetSystemMetrics(0));
input.mi.dy = (int)((y * 65536L + 32768) / GetSystemMetrics(1));
SendInput(1, new[] { input }, 40);
```
Also run one test with many small relative moves (flag `0x0001`). That is what a hand-held mouse sends, so it proves the
game works for a person.

**Common mistake:** debugging the game's hover code. First log `Mouse.current.position` in the build and compare it with
where the script put the pointer.
