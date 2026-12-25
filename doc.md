# Project Overview: Chess Engine with DDD Architecture

This document provides a comprehensive summary of the chess engine project, detailing its architectural design, tactical patterns, and key engineering decisions based on Domain-Driven Design (DDD) principles.

## 🏛️ Architecture Overview

The project is structured as a **Turborepo monorepo**, strictly separating the core business logic (Chess Engine) from the presentation layer (React Web App).

- **`apps/web`**: The presentation layer, built with React and Tailwind CSS.
- **`packages/chess-engine`**: The "Heart of the Software," containing pure domain logic and application orchestration, following **Hexagonal Architecture (Ports & Adapters)**.

### Layered Structure
1.  **Domain Layer**: Pure business logic. Zero dependencies on external libraries or frameworks.
2.  **Application Layer**: Orchestrates use cases and defines "ports" (interfaces) for external communication.
3.  **Infrastructure Layer**: Implements ports (e.g., `InMemoryGameRepository`) and handles external concerns.

---

## 🧩 Domain-Driven Design (DDD) Strategy

The system is designed using DDD tactical patterns to model the "Ubiquitous Language" of chess.

### 1. Simple Tactical Patterns
- **Aggregates**: The `Game` class serves as the **Aggregate Root**. It defines the consistency boundary for a single match, ensuring all moves follow the rules and maintain valid state invariants.
- **Entities**: Objects with a unique identity that changes over time. (Currently, the main entity focused on is the `Game` aggregate root).
- **Value Objects**: Immutable objects defined by their attributes.
    - `Piece`: Defined by its type and color. In this domain, pieces are interchangeable based on their properties.
    - `Board`: An immutable representation of the piece layout. Operations return a new Board instance.
    - `Position`: Coordinates `{ x, y }` (0-7).
    - `CastlingRights`: Tracks available castling moves.
    - `Move`: Represents a transition, which is treated as a value object once calculated.
- **Domain Services**: Logic that doesn't naturally fit into an entity.
    - `GameFactory`: Handles complex initialization of a new game.
    - `MoveGenerator`: Calculates all possible moves for a piece based on chess rules.
    - `RulesEngine`: Evaluates complex game states like Check, Checkmate, and Stalemate.
    - `FenService`: Handles serialization and deserialization of the game state using Forsyth–Edwards Notation (FEN).
    - `MoveNotationService`: Converts moves to standard Algebraic Notation.

### 2. Domain Events
The project utilizes **Domain Events** to decouple the core engine from side effects.
- **Events**: `PieceMovedEvent`, `PieceCapturedEvent`, `GameStatusChangedEvent`, `PawnPromotedEvent`, `CastledEvent`.
- **Mechanism**: The `BaseAggregateRoot` collects events during state transitions, which are later dispatched by the application layer.

---

## ⚙️ Key Architectural Decisions

### 🛡️ Guarding Invariants
The `Game` Aggregate Root is responsible for enforcing business rules. It throws specific domain errors (e.g., `InvalidTurnError`, `GameOverError`) if an invalid action is attempted, ensuring the system never enters an inconsistent state.

### 🧬 Polymorphic Move Strategy
Instead of a monolithic `switch` statement for piece movement, the project employs a **Polymorphic Strategy**.
- Each move type (`StandardMove`, `EnPassantMove`, `CastleMove`, `PromotionMove`) is a separate class implementing the `Move` interface.
- This adheres to the **Open/Closed Principle**, allowing for new special moves to be added without modifying existing logic.

### 🔄 Immutability & Cloning
To support "what-if" scenarios (like checking if a move leaves the King in check), the engine relies on **Deep Cloning**. The `Game` and `Board` can be cloned to simulate moves in a sandbox, preventing data corruption in the primary state.

### 🔌 Hexagonal Ports
The application layer defines interfaces like `IGameRepository`. This allows the engine to be tested in isolation with an `InMemoryGameRepository` while remaining ready to integrate with a real database or persistent storage in the future without modification.

---

## 🚀 Use Cases (Application Layer)
The application layer exposes specific tasks through the **Use Case Pattern**:
- `MakeMove`: Orchestrates the process of validating a move, applying it to the aggregate, updating game status (Checkmate/Stalemate), and dispatching events.
- `GetLegalMoves`: Provides the UI with available actions for a specific piece.

---

## 📈 Future Scalability
- **Engine Extensibility**: The modular move strategy makes adding variants (e.g., Fischer Random) straightforward.
- **Persistance**: Swapping `InMemoryGameRepository` for `PostgresGameRepository` requires zero changes to domain logic.
- **Multiplayer**: The event-driven nature simplifies synchronizing game state over WebSockets.

---
