### WebSocket (STOMP) Destinations

This is the real-time core of the game. The client will connect once to `ws://server/ws` and then use these STOMP destinations for all in-game communication.

#### **Client-to-Server Destinations (using the `/app` prefix)**

These are messages sent *from* the player's browser *to* the server to trigger an action.

1.  **Join Game & Set Nickname**
    *   **Destination:** `/app/game.join`
    *   **Direction:** Client -> Server
    *   **Purpose:** Sent immediately after a successful connection to register the player's chosen nickname with their session.
    *   **Payload:**
        ```json
        {
          "nickname": "PlayerOne"
        }
        ```

2.  **Perform Player Action**
    *   **Destination:** `/app/game.action`
    *   **Direction:** Client -> Server
    *   **Purpose:** The one and only gameplay command. Sent when the player presses the spacebar.
    *   **Payload:**
        ```json
        {
          "action": "expel"
        }
        ```

#### **Server-to-Client Destinations (using the `/topic` prefix)**

These are broadcast channels that the client subscribes to in order to receive updates *from* the server.

1.  **Game State Broadcast (High-Frequency)**
    *   **Destination:** `/topic/{gameId}/game.state/main`
    *   **Direction:** Server -> All Clients
    *   **Purpose:** The main firehose of data. The server broadcasts the entire world state on this topic multiple times per second. This drives the rendering on the frontend.
    *   **Payload:**
        ```json
        {
          "arenaRadius": 450.5,
          "players": [
            {
              "id": "session-123", //i think it wont be needed, but leave for now
              "nickname": "PlayerOne",
              "x": 150, "y": 200,
              "size": 1.5,
              "angle": 4.71
            },
            {
              "id": "session-456", //i think it wont be needed, but leave for now
              "nickname": "DrChaos",
              "x": 350, "y": 210,
              "size": 1.1,
              "angle": 1.25
            }
          ]
        }
        ```

2.  **Game Events Broadcast (Low-Frequency)**
    *   **Destination:** `/topic/{gameId}/game.events/main`
    *   **Direction:** Server -> All Clients
    *   **Purpose:** For sending important but infrequent notifications about the game's flow.
    *   **Payload:** An object with a `type` field to distinguish events.
        *   *On player join:*
            ```json
            { "type": "PLAYER_JOINED", "player": { "id": "session-789", "nickname": "Newbie" } }
            ```
        *   *On countdown start:*
            ```json
            { "type": "COUNTDOWN", "value": 3 }
            ```
        *   *On round end:*
            ```json
            { "type": "ROUND_WINNER", "winnerId": "session-123", "winnerNickname": "PlayerOne" }
            ```
        *   *On Sudden Death trigger:*
            ```json
            { "type": "SUDDEN_DEATH" }
            ```