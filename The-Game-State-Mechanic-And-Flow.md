### 1. The Game State Machine & Flow

This defines the lifecycle of a game round.

*   **`WAITING_FOR_PLAYERS`**
    *   Server is idle.
    *   When enough players join (e.g., 2), transition to `COUNTDOWN`.

*   **`COUNTDOWN`**
    *   Run a 3-second countdown. Send events to the frontend. Players are frozen.
    *   On completion, reset the round timer and transition to `RUNNING`.

*   **`RUNNING`**
    *   The core game loop is active. Physics are running. Players can move.
    *   The server constantly checks two conditions:
        1.  Is there only one player left? If yes, transition to `ROUND_OVER`.
        2.  Has the round timer exceeded 30 seconds? If yes, transition to `SUDDEN_DEATH`.

*   **`SUDDEN_DEATH` (New State)**
    *   This state is triggered if no winner is decided after 30 seconds.
    *   The "strange but funny" action begins: **The arena starts shrinking.**
    *   The server continues to check if only one player remains. When it happens, transition to `ROUND_OVER`.

*   **`ROUND_OVER`**
    *   The game is paused. A winner is declared.
    *   Send a `ROUND_WINNER` event, which now includes the winner's nickname and updated score.
    *   After a 5-second delay, reset the game state (including the arena size) and go back to `COUNTDOWN` for the next round.

### 2. Player Lifecycle

*   **On Connect:** A player provides their **nickname**. The server creates a `Player` object with their session ID and nickname, spawns them, and broadcasts a `PLAYER_JOINED` event.
*   **On Disconnect:** The player is removed from the game.

### 3. The "Game Feel" Configuration

This is your master list of tweakable numbers.

**Physics Constants:**
*   `ROTATION_SPEED`
*   `ARENA_RADIUS` (The *initial* radius)
*   `PLAYER_START_MASS`
*   `PLAYER_MAX_MASS`
*   `PASSIVE_GROWTH_RATE`
*   `BOOST_MULTIPLIER`
*   `FRICTION`

**Game Rule Constants:**
*   `MIN_PLAYERS_TO_START`
*   `COUNTDOWN_SECONDS`
*   `ROUND_OVER_DELAY_SECONDS`
*   `ROUND_MAX_SECONDS` (Set to **30**)
*   `SUDDEN_DEATH_SHRINK_RATE` (How many units the `ARENA_RADIUS` decreases per second during Sudden Death).