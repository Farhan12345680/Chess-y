# Chess-y

**Chess-y** is an online multiplayer chess platform built to provide real-time chess gameplay and a dedicated backend infrastructure.

The project focuses on real-time player-versus-player matchmaking, synchronized chess clocks, game management, and persistent game records.

## Features

- **Real-time Multiplayer:** Play chess against other players through WebSocket communication.
- **Matchmaking:** Automatically match players using their selected time control.
- **Custom Time Controls:** Support for different chess formats, including Bullet, Blitz, and Rapid.
- **Chess Clock:** Local countdown clocks synchronized with authoritative server-side time.
- **Game Validation:** Server-side move validation using `chess.js`.
- **Game Management:** Handle checkmate, stalemate, draws, resignation, timeout, and disconnection.
- **Game History:** Store completed games, player information, results, and PGN records in PostgreSQL.
- **Authentication:** Session-based authentication for secure WebSocket connections.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React Native, Expo |
| Backend | Node.js, Express.js |
| Real-time Communication | WebSocket |
| Database | PostgreSQL |
| Chess Logic Validation | chess.js |



## Game Flow

1. A player authenticates with the backend.
2. The client establishes a WebSocket connection using the session ID.
3. The player requests a game with a specific time control.
4. The matchmaking system searches for another player with the same time control.
5. A game session is created and colors are randomly assigned.
6. Players exchange moves through WebSocket communication.
7. The server validates moves and manages the authoritative game clocks.
8. When the game ends, the result and PGN are stored in PostgreSQL.




## Future Plans

- Game history and replay system
- Player ratings and leaderboards
- Friend challenges and private games
- Spectator mode
- Improved matchmaking
- Integration of the Swamp chess engine for computer opponents and analysis

