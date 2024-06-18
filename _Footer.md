# Tetris Co-op

## Author
Juan Sebastián Vásquez Vega
## Abstract
The project consists of developing a collaborative multiplayer Tetris game. In this game, multiple players can move pieces simultaneously on a single board, earning points by completing lines. The goal is to encourage cooperation and strategy in a classic game environment.

## Background
Tetris is a popular puzzle video game created by Russian software engineer Alekséi Pázhitnov in 1984. The objective of the game is to manipulate a series of geometric pieces called "tetrominoes", which fall from the top of the screen, so that they fit together and form Complete horizontal lines without gaps. When a line is completed, it disappears, and the remaining blocks move down, making room for more pieces. The game ends when the pieces accumulate to the top of the screen. Tetris is known for its simplicity and its ability to challenge the player's spatial thinking and coordination skills.

Traditionally, Tetris is a single-player game, but there are multiplayer variants that introduce direct competition between players.


<p align="center">
    <img src="https://github.com/Sebasvasquezz/Collaborative-Multiplayer-Tetris/assets/142455613/36f11346-b61e-4330-9325-4693cd25b2cf" alt="Traditional Tetris" width="150"/>
</p>


## Game Description
Tetris Co-op is a real-time multiplayer version of the classic Tetris game. In this game:

* **Tetris Board:** Players work together to place falling Tetris pieces on a shared board, aiming to clear as many lines as possible.
* **Collaboration:** Unlike traditional competitive multiplayer Tetris games, this version emphasizes teamwork.
* **Real-time Multiplayer:** The application allows multiple users to connect and play simultaneously on the same board, fostering a collaborative environment.
* **Shared Goal:** The main objective is to achieve a common goal, such as clearing a specific number of lines or achieving a high score through coordinated efforts.

## User Stories Diagram
<p align="center">
  <img src="https://github.com/Sebasvasquezz/Collaborative-Multiplayer-Tetris/assets/142455613/66327d7f-9ee7-490f-a2ee-fa56c8225cf7" alt="User Stories Diagram" width="300"/>
</p>

## Description
**1. User Registration:**
As a new player, I want to register on the platform to access and play.
   
   **Acceptance Criteria:**
   * The registration form must request a short name, which will be the player's name.

**2. Start Game:**
As a player, I want to join a game to play and collaborate with other players in real-time.
   
   **Acceptance Criteria:**
   * A distinctive color is assigned to the pieces.
   * The game starts when all players agree.

**3. Move Pieces:**
As a player, I want to move the Tetris pieces to participate in the game.
  
   **Acceptance Criteria:**
   * The player can move pieces to the left, right, and make them fall faster.
   * Movement must be smooth and without lag.
   * Each player's movements must be visible to all players.
   * There must be a mechanism to avoid collisions between pieces controlled by different players.

**4. Complete Lines:**
As a player, I want to earn points by completing lines to feel progress and success in the game.
   
   **Acceptance Criteria:**
   * TA predefined number of points should be awarded to the player who completes a line and to the overall score.
   * The completed line should disappear, and the remaining pieces should fall correctly.

**5. Scoring:**
As a player, I want to view the points each player has in the game and the overall score to see who is the best player and how the game is going overall.
   
   **Acceptance Criteria:**
   * Achieve visualization of all players' scores and the overall score.

**6. Statistics Consultation:**
As a player, I want to consult the history of best scores to know who has the highest score.
   
   **Acceptance Criteria:**
   * Achieve visualization of the highest scores both individually and collectively.
