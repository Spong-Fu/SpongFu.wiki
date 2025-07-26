### **User Journey**

1.  **Client Connects:** The user's browser establishes a WebSocket connection to `ws://.../ws`.
2.  **Client Subscribes to Private Queue:** Immediately after connecting, the client subscribes to its personal `/user/queue/private` destination to receive its game assignment.
3.  **Client Finds Game & Declares Nickname (One Action):** The user enters their nickname and clicks "Play." The client sends a single message.
    *   **Destination:** `/app/game.find`
    *   **Payload:** `{ "nickname": "PlayerOne" }`
4.  **Server Finds/Creates Game & Adds Player:** The `GameLobbyService` receives the request. It performs the matchmaking logic (finds an open game or creates a new one) and **immediately adds the new player** with their nickname to that game instance. It then sends the `gameId` back privately.
    *   **Destination:** `/user/queue/private` (sent only to the requesting user)
    *   **Payload:** `{ "gameId": "a1b2-c3d4-e5f6" }`
5.  **Client Receives `gameId` & Subscribes:** The client's private queue receives the `gameId`. It now knows its "room" and immediately subscribes to the public game topics.
    *   `/topic/a1b2-c3d4-e5f6/game.state`
    *   `/topic/a1b2-c3d4-e5f6/game.events`

The player is now fully in the game, ready for the countdown to start.

---

### **Definitive API Endpoint List (Final Version)**

#### **Client-to-Server (`/app` prefix)**

1.  **Find Game and Join with Nickname**
    *   **Destination:** `/app/game.find`
    *   **Purpose:** The single entry point for a player to join the matchmaking pool and declare their identity.
    *   **Payload:**
        ```json
        {
          "nickname": "PlayerOne"
        }
        ```

2.  **Perform Player Action in Game**
    *   **Destination:** `/app/game/{gameId}/action`
    *   **Purpose:** The gameplay command for a specific game.
    *   **Payload:** `{ "action": "expel" }`

**(Note: `/app/game/{gameId}/join` is no longer needed and should be removed from the plan.)**

#### **Server-to-Client (Broadcasts & Private Messages)**

1.  **Private Game Assignment (User-Specific)**
    *   **Destination:** `/user/queue/private`
    *   **Purpose:** To privately inform a user which `gameId` they have been assigned to.

2.  **Game State Broadcast (High-Frequency)**
    *   **Destination:** `/topic/{gameId}/game.state`
    *   **Purpose:** Broadcasts the world state only to players subscribed to this specific game's topic.

3.  **Game Events Broadcast (Low-Frequency)**
    *   **Destination:** `/topic/{gameId}/game.events`
    *   **Purpose:** Sends notifications only to players in that specific game.