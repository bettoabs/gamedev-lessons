# Unity build fails: "Failed to Copy File … WindowsPlayer.exe"

**Context:** a Windows build (menu or command line) fails with
`IOException: Failed to Copy File / Directory from '…/PlaybackEngines/WindowsStandaloneSupport/Variations/<variation>/WindowsPlayer.exe' to 'Temp/StagingArea/WindowsPlayer.exe'`,
even though "Windows Build Support" looks installed and the game runs fine in the editor.

**The insight:** it's not your code. The build-support module is **partly installed**. Each build
type copies a ready-made player from its own `Variations` folder:
`win64_player_nondevelopment_mono`, `win64_player_development_mono`, `win32_…`. If that folder
is missing, or is missing `WindowsPlayer.exe` (antivirus quarantine, an interrupted install), the
build dies at the copy step. Switching 64-bit → 32-bit only helps if *that* folder is complete.

**Fix / pattern:**
1. Read the path in the error and open that `Variations` folder. List which variations exist
   and which contain `WindowsPlayer.exe`.
2. Real fix: Unity Hub → Installs → your version → ⚙ → Add modules → Windows Build Support.
   If it's already ticked, remove it and add it again. Check your antivirus's quarantine list.
   If repairing keeps failing, installing a newer Unity version (with Windows Build Support) and
   opening the project in it also works: each install has its own player files.
3. Stop-gap: build with a target/options combination whose folder *is* complete
   (e.g. a 32-bit Development build if only `win32_player_development_mono` is whole).

**Common mistake:** changing build settings at random (64→32-bit, Mono↔IL2CPP) without first
looking at which player files exist. Look at the folder named in the error first.
