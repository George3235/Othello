# Othello – WPF in C# .NET

A desktop version of the classic board game **Othello / Reversi**, built with **C#** and **WPF**.

This was a school project from our **second year** of studies, made for the course
**Object-Oriented Program Development (TOCK13), HT23** at Jönköping University.

---

## Features

- 8 × 8 board with the standard four starting pieces in the centre
- Player 1 plays **black** and player 2 plays **white**
- Each player can be a **human** or the **computer**, so you can play human vs human, human vs computer or computer vs computer
- Players enter their names in a setup dialog before the game starts
- The game finds the valid moves, flips pieces and keeps the score updated
- If a player has no valid move, the turn passes to the opponent
- The game ends when neither player can move, and then it shows the winner or a draw

The computer player picks a random move from the valid ones.

---

## Architecture

The code follows the **MVC** (Model–View–Controller) pattern:

```
Othello/
├── GameModel/               # Model: game rules and data
│   ├── GameBoard.cs         # Board state, move validation, flipping pieces, scoring
│   ├── Player.cs            # Abstract base class for players
│   ├── HumanPlayer.cs       # Human player: waits for a click in the UI (Monitor.Wait/Pulse)
│   ├── ComputerPlayer.cs    # Computer player: picks a random valid move
│   ├── Enums.cs             # Disk (Empty/Black/White), PlayerType (Human/Computer)
│   └── Struct.cs            # Move: a position (row, column) on the board
│
├── GameController/          # Controller: runs the game flow
│   └── GameManager.cs       # Game loop on its own thread, turns, end of game
│
├── GameView/                # View: WPF windows and dialogs
│   ├── GameWindow.xaml      # Main window with the board
│   ├── SetupGameDialog.xaml # Choose player types and names
│   ├── WinnerTextBox.xaml   # Shows the winner
│   └── DrawTextBox.xaml     # Shown when the game is a draw
│
├── Styles/                  # Shared XAML resources (styles for pieces, buttons, layout)
├── App.xaml                 # Application entry point and merged resources
├── MainWindow.xaml          # Start window
├── Othello.csproj
└── Othello.sln
```

### Object-oriented concepts used

| Concept | Where in the code |
|---|---|
| **Inheritance and polymorphism** | `HumanPlayer` and `ComputerPlayer` inherit from the abstract class `Player`, and each one implements `RequestMove` / `SetMove` in its own way |
| **Abstraction** | `GameManager` works with `Player` and doesn't need to know whether a player is human or computer |
| **Encapsulation** | The game rules are kept in `GameBoard`, and the views don't change the board directly |
| **Events and delegates** | `DiskFlipped` and `OnUpdateLabel` tell the UI when the board or score changes |
| **Separation of concerns** | Model, view and controller are in separate folders and namespaces |
| **Threading** | The game loop runs on a background thread so the UI stays responsive while the game waits for a move |

---

## Getting started

### Requirements
- Windows (WPF only runs on Windows)
- [.NET SDK](https://dotnet.microsoft.com/download) 8.0 or later

### Build and run

```powershell
git clone https://github.com/George3235/Othello.git
cd Othello
dotnet build Othello.sln -c Release
dotnet run --project Othello.csproj
```

You can also open `Othello.sln` in **Visual Studio** and press **F5**.

---

## About the course

**Object-Oriented Program Development (TOCK13), HT23, Jönköping University**

This introductory course in object-oriented programming builds on what students already know about imperative programming languages. It covers:

- Basic object-oriented concepts, including objects, classes, inheritance and encapsulation
- Object-oriented modelling with **UML** (Unified Modeling Language)
- Object-oriented programming in **C#**
- The design principles in **SOLID** (Single Responsibility, Open–Closed, Liskov Substitution, Interface Segregation, Dependency Inversion)
- Design patterns from **GoF** (Gang of Four)

### Selected intended learning outcomes
- Communicate a program design in a modelling language (UML)
- Apply SOLID design principles and GoF design patterns when developing an object-oriented application
- Create object-oriented applications that follow good object-oriented principles
- Assess whether object-oriented program constructions suit a given problem

---

## Note

This is a school project, and the code is kept as it was when it was submitted.
