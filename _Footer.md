# Tetris Co-op

## Author
Juan Sebastián Vásquez Vega
## Abstract
The project consists of developing a collaborative multiplayer Tetris game. In this game, multiple players can move pieces simultaneously on a single board, earning points by completing lines. The goal is to encourage cooperation and strategy in a classic game environment.

## Background
Tetris is a popular puzzle video game created by Russian software engineer Alekséi Pázhitnov in 1984. The objective of the game is to manipulate a series of geometric pieces called "tetrominoes", which fall from the top of the screen, so that they fit together and form Complete horizontal lines without gaps. When a line is completed, it disappears, and the remaining blocks move down, making room for more pieces. The game ends when the pieces accumulate to the top of the screen. Tetris is known for its simplicity and its ability to challenge the player's spatial thinking and coordination skills.

Traditionally, Tetris is a single-player game, but there are multiplayer variants that introduce direct competition between players.


<p align="center">
    <img src="https://github.com/Sebasvasquezz/Collaborative-Multiplayer-Tetris/assets/142455613/36f11346-b61e-4330-9325-4693cd25b2cf" alt="Traditional Tetris" width="200"/>
</p>


## Game Description
Tetris Co-op is a real-time multiplayer version of the classic Tetris game. In this game:

* **Tetris Board:** Players work together to place falling Tetris pieces on a shared board, aiming to clear as many lines as possible.
* **Collaboration:** Unlike traditional competitive multiplayer Tetris games, this version emphasizes teamwork.
* **Real-time Multiplayer:** The application allows multiple users to connect and play simultaneously on the same board, fostering a collaborative environment.
* **Shared Goal:** The main objective is to achieve a common goal, such as clearing a specific number of lines or achieving a high score through coordinated efforts.

## User Stories
## Description
**1. User Registration:**
As a new player, I want to register on the platform to access and play.
   
**Acceptance Criteria:**
   * The registration form must request a short name, which will be the player's name.

---

**2. Start Game:**
As a player, I want to join a game to play and collaborate with other players in real-time.
   
   **Acceptance Criteria:**
   * A distinctive color is assigned to the pieces.
   * The game starts when all players agree.

---

**3. Move Pieces:**
As a player, I want to move the Tetris pieces to participate in the game.
  
   **Acceptance Criteria:**
   * The player can move pieces to the left, right, and make them fall faster.
   * Movement must be smooth and without lag.
   * Each player's movements must be visible to all players.
   * There must be a mechanism to avoid collisions between pieces controlled by different players.

---

**4. Complete Lines:**
As a player, I want to earn points by completing lines to feel progress and success in the game.
   
   **Acceptance Criteria:**
   * TA predefined number of points should be awarded to the player who completes a line and to the overall score.
   * The completed line should disappear, and the remaining pieces should fall correctly.

---

**5. Scoring:**
As a player, I want to view the points each player has in the game and the overall score to see who is the best player and how the game is going overall.
   
   **Acceptance Criteria:**
   * Achieve visualization of all players' scores and the overall score.

---

**6. Statistics Consultation:**
As a player, I want to consult the history of best scores to know who has the highest score.
   
   **Acceptance Criteria:**
   * Achieve visualization of the highest scores both individually and collectively.

---

**7. Join Game:**
As a player, I want to join a game session so that I can participate in the Tetris game.

   **Acceptance Criteria:**
   * The player sends a "JOIN" message with their name.
   * The server adds the player to the game session.
   * The server assigns a random color to the player.
   * The server sends an updated list of players to all connected clients.

---

**8. Use Case 2: Mark Player Ready:**
As a player, I want to indicate that I am ready to start the game so that the game can begin when all players are ready.

   **Acceptance Criteria:**
   * The player sends a "PLAYER_READY" message.
   * The server updates the player's ready status.
   * The server sends an updated player status to all connected clients.
   * The server starts the game when all players are ready.

---

**9. Request New Tetromino:**
As a player, I want to request a new tetromino so that I can continue playing the game.

   **Acceptance Criteria:**
   * The player sends a "REQUEST_NEW_TETROMINO" message.
   * The server generates a random tetromino.
   * The server sends the new tetromino to the requesting player.
   * The server broadcasts the updated game state to all connected clients.

---

**10. Update Game State:**
As a player, I want to send my game state updates to the server so that the server can synchronize the game state with all players.

   **Acceptance Criteria:**
   * The player sends a "GAME_STATE" message with the current game state.
   * The server updates the game state based on the received data.
   * The server broadcasts the updated game state to all connected clients.

---

**11. Scoring:**
As a player, I want to view the points each player has in the game and the overall score to see who is the best player and how the game is going overall.

   **Acceptance Criteria:**
   * Achieve visualization of all players' scores and the overall score.

---

**12. Player Lost:**
As a player, I want to notify the server when I lose the game so that the server can handle the game over logic.

   **Acceptance Criteria:**
   * The player sends a "PLAYER_LOST" message.
   * The server requests scores from all players.
   * The server handles the game over logic and sends a "REQUEST_SCORES" message to all players.

---

**13. Send Score:**
As a player, I want to send my score to the server so that it can be recorded and displayed.

### Acceptance Criteria:
   * The player sends a "SEND_SCORE" message with their score.
   * The server updates the player's score in the game state and database.
   * The server saves the score to the ScoreRepository.

---

**14. Request Final Scores:**
As a player, I want to request the final scores so that I can see the results of the game.

   **Acceptance Criteria:**
   * The player sends a "REQUEST_FINAL_SCORES" message.
   * The server sends a "FINAL_SCORES" message with the final scores to all players.
   * The final scores are displayed to the players.

---

**15. Connection Established:**
As a system, I want to handle a WebSocket connection being established so that I can manage the player's session.

   **Acceptance Criteria:**
   * A WebSocket connection is established.
   * The server adds the session to the list of sessions.
   * The server initializes the player's status.
   * The server sends an updated player status to all connected clients.

---
**16.  Connection Closed:**
As a system, I want to handle a WebSocket connection being closed so that I can manage the player's session and update the game state.

   **Acceptance Criteria:**
   * A WebSocket connection is closed.
   * The server removes the session from the list of sessions.
   * The server updates the player's status.
   * The server sends an updated player status to all connected clients.


