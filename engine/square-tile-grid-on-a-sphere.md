# Putting a square tile grid on a sphere without rewriting the game

**Context:** a grid game (city builder, tactics, farming) with footprints and square radiuses should work on a small planet.

**The insight:** use six N x N grids, one per side of a cube, but keep storing tiles as plain `(x, y)`: put the grids side
by side, so grid g has x from `g*N` to `g*N + N-1`. Footprints that stay on one grid then need no changes. Only one
question is new: "which tile is at x, y when I count on from this grid?" Neighbours, roads and radiuses all follow from it.

**Fix / pattern:**
1. Give each grid three whole-number axes: out, east, north (`north = east x out` keeps every grid the same way round).
   Tile middles sit at odd numbers on a cube from -N to N, so folding over a seam is exact.
2. Radius: unfold the neighbouring grid as if both were one flat sheet. It is the same in both directions. The diagonal
   part at the 8 corner points doesn't exist.
3. Walking straight: after each step, find the direction that leads back and take the opposite.
4. Drawing: `normalize(out + east*tan(a) + north*tan(b))` with a and b from -45 to 45 degrees. With N = 16 the tile
   sides stay between 0.77 and 1.08.
5. Bend flat road pieces vertex by vertex. Keep buildings straight, on a block that fills the gap below the corners.
6. Turn the camera with one rotation, not latitude and longitude, or it gets stuck at the poles. Let the sun follow it.

**Test it:** every neighbour leads back; 4N straight steps return home; there are 8 corner points; A reaches B exactly
when B reaches A; neighbours are also close together in 3D, which catches a mirrored seam.

**Common mistake:** making the look first. A wrongly turned seam looks fine until a road crosses it.
