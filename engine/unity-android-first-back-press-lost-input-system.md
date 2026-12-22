# Unity on Android: the first Back press is lost with the Input System alone

**Context:** a Unity game using the new Input System (`com.unity.inputsystem`) on Android, reading the phone's Back
gesture or button as `Keyboard.current.escapeKey`.

**The insight:** Android doesn't report a keyboard device until the first key event arrives. The Input System creates
the device at that point, but the event that created it never registers as a press. So the first Back after the app
opens does nothing, and every later one works. In the Editor and on PC it works every time, because a keyboard exists
from the start.

**Fix / pattern:**
1. Player Settings → Other Settings → Active Input Handling → **Both**.
2. Read Back through both paths, once a frame:
```csharp
bool pressed = Keyboard.current != null && Keyboard.current.escapeKey.wasPressedThisFrame;
pressed |= UnityEngine.Input.GetKeyDown(KeyCode.Escape);   // the older path always gets Android's Back
if (pressed) OnBack();
```
3. Test it on a device right after a fresh launch: `adb shell am force-stop <app>`, launch it, then
   `adb shell input keyevent KEYCODE_BACK`. Check the screen with `adb exec-out screencap -p > shot.png`.

**The catch (seen in Unity 6000.6, 2026-12-22):** Unity calls "Both" unsupported on Android. Each Editor session's first Android build
stops at a dialog ("Unsupported Input Handling on Android": Ignore / Cancel Build). A build started from a script then
hangs with no message. If builds must run unattended, keep the Input System alone and accept the lost first press.

**Common mistake:** testing Back only after already pressing some keys, or only in the Editor, where the bug never shows.
