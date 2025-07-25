## MVP

This is the agreed-upon list of what **must** be done for the project to be considered a success.

**Must-Haves:**
1.  **Nickname Entry:** A simple text box for a player to enter their name before joining. This name must be visible above their character in-game.
2.  **Core Game Loop:** Game automatically runs the `WAITING -> COUNTDOWN -> RUNNING -> ROUND_OVER` cycle.
3.  **Spin & Expel Mechanic:** The single-button, spinning-pointer control scheme is fully functional.
4.  **Server-Side Physics:** All physics, including player-vs-player knockback collisions, are calculated on the server.
5.  **Elimination:** Players are removed from the round when they fall off the edge.
6.  **Sudden Death Timer:** After 30 seconds in a round, the **arena platform visibly starts to shrink**, forcing the remaining players together until a winner is decided.
7.  **Winner Declaration:** The game correctly identifies the winner and displays their name.

## Stretch Goals

If you finish the MVP ahead of schedule, tackle these in order.

1.  **Persistent Ranking:** The server keeps track of total wins for each player nickname for as long as the server is running. A simple scoreboard is displayed on the frontend showing the top players.
2.  **Sound Effects:** Simple sounds for boosting, colliding, and winning/losing.
3.  **"Ghost" Mode:** Eliminated players can fly around the arena as non-colliding spectators.
4.  **Visual Polish:** Particle effects, screen shake on big impacts, etc.

## "Out of Scope"

*   User accounts or saving scores permanently.
*   Multiple game rooms.
*   Chat.