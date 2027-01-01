# A triangle limit is not a goal to fill

**Context:** you make or order a 3D model with a maximum number of triangles.

**The insight:** a model made by simplifying a dense one fills whatever limit you give it. A character with a limit of 46,000 got 45,953, spread evenly, also over flat areas. On the screen most triangles covered about 7 pixels. 8,500 looked the same.

**Fix / pattern**
1. Work out how large the model is on the screen, and how many pixels a triangle covers.
2. Build sleeves, legs, fingers and round parts directly from rings with 8 to 14 sides. Simplify only free shapes, such as hair and faces.
3. Put the points slightly outside the true surface, or round parts get thinner.
4. Take the surface directions (normals) from the detailed model. Smooth shading hides most corners; the outline doesn't.
5. Also build a version that is clearly too simple. It shows which parts suffer first, and that's where triangles belong.
6. Compare pictures at the real size, by measurement and by eye, also halfway between poses.

**Common mistake:** deciding the front side of each triangle one by one from its normal. In folds, such as an armpit, that goes wrong and gives black patches and holes. Let each triangle face the same way as its neighbors.
