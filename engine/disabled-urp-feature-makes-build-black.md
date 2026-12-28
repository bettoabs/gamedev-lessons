# A disabled URP renderer feature makes the build black

**Context:** Unity 6 with URP. You switch off a renderer feature such as SSAO to save time. The Editor looks fine, but the built game shows a black screen.

**The insight:** the build leaves out the shaders of features that are switched off, but the feature itself is still listed in the renderer and still asks for them. The log says "Couldn't find the required resources for the ScreenSpaceAmbientOcclusion" and drawing stops. The Editor never strips anything, so it can't show the problem.

**Fix:**
1. Remove the feature from the renderer asset completely, its sub-asset too. Don't only clear its checkbox.
2. Make a real build and look at a picture of it after every renderer change.
3. Search the player log for "required resources" when a build is black.

**Common mistake:** hunting for a broken material or camera, because the Editor looks right.
