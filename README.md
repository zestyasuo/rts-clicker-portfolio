# RTS Clicker

RTS Clicker is a real-time strategy game on an isometric hex map. Players manage resources, construct buildings, recruit units, and move armies to capture territory. The project includes online matches, solo play against a bot, and interactive tutorials.

**[Play RTS Clicker in your browser](https://rtsclicker.lordjordon.ru/web/)**

## My contribution

- **Client.** I built the entire Android and web client in Kotlin and Compose Multiplatform, including the game screens, map rendering, and multiplayer session UI.
- **Art coordination.** I coordinated the production of game assets with the artist.
- **Server and game engine.** I was an active contributor to the backend and refactored its original architecture to separate the API from the game engine. The API translates incoming player requests into game commands. The tick-based engine applies the rules and advances the game state independently of the network layer.

## Engineering

- **Android and web client.** Kotlin and Compose Multiplatform share the game screens, map rendering, and session UI across both targets.
- **Multiplayer.** The Kotlin/Spring Boot server handles lobby creation, joining a lobby, and running matches. Clients send game actions and receive match updates over WebSockets.
- **Shared game rules.** A Kotlin simulation handles movement, combat, and resources. Online matches run the simulation on the server. Solo matches and tutorials run it locally.

```mermaid
flowchart LR
    Client["Compose client · Android and web"]
    Server["Spring Boot server · Lobbies and online matches"]
    Rules["Shared Kotlin simulation"]
    Client <-->|"Match actions and updates"| Server
    Server -->|"Online matches"| Rules
    Client -->|"Solo play and tutorials"| Rules
```

Separating the simulation from the UI and transport lets the same rules run in a multiplayer match and in a guided tutorial. The simulation also has its own tests for mechanics such as movement, combat, and resource collection.
