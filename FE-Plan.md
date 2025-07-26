### **Sumo Sponges: The Complete Frontend Plan**

This plan divides all frontend work between two distinct roles: the **UI & Art Director**, who controls everything the user sees, and the **Frontend Developer**, who controls all logic and interactivity.

### **The Collaboration Contract (The API)**

This is the most critical part. Both team members must agree on this foundation.

1.  **The HTML Structure (Provided by Art Director):** A single `index.html` file with clearly defined `id` attributes for all interactive or dynamic elements. The Developer will use these `id`s to manipulate the page.
2.  **The CSS Classes (Provided by Art Director):** The Art Director will define a utility class like `.is-hidden` that the Developer's JavaScript will add or remove to show and hide different UI screens.
3.  **The Asset Folder (Provided by Art Director):** An `assets/` folder containing all game graphics as separate `.svg` files (e.g., `sponge-body.svg`, `pointer.svg`).
4.  **The Global State Object (Managed by Developer):** A single JavaScript object, `window.clientState`, that holds all data from the server. The Art Director's work will never touch this.
5.  **The Action API (Managed by Developer):** A simple set of functions, `window.gameActions`, that the Developer creates. These are the only functions the UI needs to call (e.g., when a button is clicked).

---

### **Role 1: UI & Art Director**

**Your Goal:** To create a visually stunning and intuitive user experience. You own the entire aesthetic of the game, from the menus to the characters themselves.

**Your Deliverables:**
*   `index.html`
*   `style.css`
*   An `assets/` folder containing all game graphics as `.svg` files.

#### **Phase 1: Design & Foundation (Hours 0-12)**
1.  **Mockups & Style Guide:** Quickly design the look for the four main UI states: Login, Waiting Lobby, Game HUD, and Round Over. Choose a color palette and a web font (e.g., from Google Fonts).
2.  **Create SVG Assets:** Using a vector editor (like Figma or Inkscape), create the game assets.
    *   **Export as separate `.svg` files** into an `assets/` folder.
    *   **Design in a neutral color (white or gray)** so the Developer can color them in code.
    *   **Required Assets:**
        *   `sponge-body.svg` (the main circle)
        *   `sponge-eyes.svg` (the googly eyes)
        *   `pointer.svg` (the aiming triangle)

#### **Phase 2: HTML Structure (Hours 13-24)**
1.  **Build `index.html`:** Create the HTML structure with `<div>` containers for each screen.
2.  **Assign `id`s:** Give unique and descriptive `id`s to every element the Developer needs to access:
    *   Screen containers: `<div id="login-screen">`, `<div id="waiting-screen">`, etc.
    *   Buttons & Inputs: `<input id="nickname-input">`, `<button id="find-game-button">`.
    *   Dynamic Text: `<p id="waiting-message">`, `<h2 id="winner-announcement">`.
    *   Game Area: `<div id="game-container">` (where the canvas will go) and `<div id="game-hud">`.
3.  **Handoff:** Deliver the initial HTML and the `assets` folder to the Developer so they can begin working.

#### **Phase 3: CSS Styling (Hours 25-48)**
1.  **Write `style.css`:** Style all the HTML elements to match your mockups.
2.  **Implement `.is-hidden`:** Create the `.is-hidden { display: none; }` class. Apply it in your HTML to every screen except the initial login screen.
3.  **Polish:** Refine all visuals. Add hover effects for buttons, perfect the typography and layout, and ensure the entire UI feels cohesive and professional.

---

### **Role 2: Frontend Developer**

**Your Goal:** To make the art and UI functional. You are responsible for all client-side logic, networking, state management, and rendering on the p5.js canvas.

**Your Deliverables:**
*   `main.js` (or similar file containing all JavaScript logic).

#### **Phase 1: Setup & UI Wiring (Hours 0-16)**
1.  **Setup Project:** Create the project with p5.js and StompJs libraries included. Take the `index.html` and `assets` folder from the Art Director.
2.  **Cache DOM Elements:** Get references to all `id`'d elements from the HTML and store them in JavaScript variables.
3.  **Wire Login & UI State:**
    *   Create a `showScreen(screenId)` function to manage the `.is-hidden` class on the screen `<div>`s.
    *   Attach a 'click' event listener to the `find-game-button`. On click, read the nickname, call your networking code, and switch to the waiting screen.
4.  **Preload Assets:** Use p5.js's `preload()` function to load all `.svg` files from the `assets` folder into variables.
    ```javascript
    let spongeBodyImg, spongeEyesImg;
    function preload() {
        spongeBodyImg = loadImage('assets/sponge-body.svg');
        spongeEyesImg = loadImage('assets/sponge-eyes.svg');
        // ...and so on for all assets
    }
    ```

#### **Phase 2: Networking & State Management (Hours 17-36)**
1.  **Implement Networking:** Write all StompJs code to connect, subscribe to private and game topics, and send messages.
2.  **Manage Global State:** Create the `clientState` object to hold all data from the server.
3.  **Handle Server Messages:**
    *   On receiving the `gameId`, subscribe to the game topics.
    *   On `/topic/{gameId}/game.state`, update `clientState.players` and `clientState.arenaRadius`.
    *   On `/topic/{gameId}/game.events`, update the UI (e.g., change text content of HUD elements, call `showScreen()`).
4.  **Implement `performAction()`:** In p5.js's `keyPressed()` function, check for the spacebar and send the "expel" action to the server.

#### **Phase 3: Gameplay Rendering (Hours 37-48)**
1.  **Create p5.js Canvas:** In `setup()`, create the canvas and parent it to the `<div id="game-container">`.
2.  **Render from State:** In the `draw()` loop, read directly from `clientState`.
3.  **Render with Assets:** Use the preloaded SVG images. Use `tint(player.color)` to color the `sponge-body.svg` for each player. Use `image()` to draw the assets, `push()`, `pop()`, `translate()`, and `rotate()` to position and orient the pointer correctly.
4.  **Integrate:** Work with the Art Director to ensure the rendered game looks and feels as designed.

---

### **Addons & Stretch Goals (If You Have Spare Time)**

These should only be attempted after the core game is fully working.

#### **For the UI & Art Director (Visual Polish):**

*   **Create a Logo:** Design a `logo.svg` for the login screen.
*   **Design a Collision Effect:** Create a `collision-effect.svg` (like a starburst) that the Developer can flash on screen during impacts.
*   **Animate the Lobby:** Use CSS animations to make the "Waiting for players..." text pulse or have a loading spinner.
*   **Create Cosmetic Assets:** Design simple "hat" SVGs (e.g., `hat-tophat.svg`, `hat-propeller.svg`). The Developer could then add these to players for extra personality.

#### **For the Frontend Developer (Technical Polish):**

*   **Add Sound Effects:** Use `p5.sound` to load and play sounds.
    *   `launch.mp3` on player action.
    *   `impact.mp3` on player collision.
    *   `eliminated.mp3` when a player falls off.
    *   A simple background music loop.
*   **Screen Shake:** On collision, briefly shake the canvas by adding a small, random offset to all drawing coordinates for a few frames.
*   **Pointer Interpolation:** The server might send the pointer angle at a low rate. To make it look smooth, `lerp()` (linearly interpolate) the angle between the last known angle and the new one each frame. This makes aiming feel much more responsive.
*   **Animate Lobby List:** When a `PLAYER_JOINED` event occurs, make the new player's name fade into the list instead of just appearing.