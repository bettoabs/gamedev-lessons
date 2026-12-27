# One-lane traffic without deadlocks

**Context:** vehicles share one-tile-wide roads on a grid, the player can rebuild the roads at any time, and two vehicles meeting head-on would be stuck forever.

**The insight:** don't solve the jam, make it impossible. A vehicle that only moves when its *whole* route is reserved can never wait halfway. Two things still break this, and both are easy to miss:
- **Releasing tiles too early.** In a turn the back of a vehicle swings over a tile its middle already left.
- **Demolition.** The player can remove the only way out while a vehicle is parked.

**Fix / pattern:**
1. Give out a destination only together with everything needed to reach it (here: runway and parking spot).
2. Reserve the full route before moving. Release each tile once the vehicle is a clear distance past it. For a vehicle about 0.9 tile long, half a tile was too little and 0.8 worked.
3. Remember one way out per vehicle for the whole visit and refuse to demolish it.
4. Serve in a fixed order: already inside, then leaving, then arriving. Otherwise a queue of arrivals starves the ones that free up space.
5. Keep all of it in plain code without a scene. Then a test can fast-forward hundreds of visits on random maps, demolish whatever the game allows at random, and check every step that nobody stands on a tile they don't hold.

**Common mistake:** adding a timer that removes or teleports stuck vehicles. It hides the bug, and players notice.
