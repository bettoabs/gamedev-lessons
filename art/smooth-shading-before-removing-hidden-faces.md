# Work out smooth shading before removing hidden faces

**Context:** a script makes models and leaves out faces nobody can see, or simplifies them.

**The insight:** smooth shading at a corner is the average of all faces around it. If hidden faces are removed first, the average comes from the few that are left and can even point the wrong way. The model looks fine in wireframe, but gets a dark or light band with a ragged edge that is easily mistaken for a shadow.

**How to tell it from a shadow:** light the model from the opposite side. A shadow moves or goes away. A wrong band stays in the same place and turns from too dark to too light.

**Fix / pattern**
1. Calculate the directions (normals) on the complete model.
2. Remove the hidden faces.
3. Give the remaining corners the directions from step 1.
4. Let the export stop when a corner points away from its own face:
   `if face.area > tiny and min(dot(face.normal, n) for n in corners) < -0.3: fail`

Also check formulas that take a small step to both sides of a point: at the end of a surface, a clamped step can swap the order and flip the direction.

**Common mistake:** raising the shadow resolution or bias to get rid of the band.
