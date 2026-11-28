# Rock Paper Scissors

A simple **Rock Paper Scissors** game written in C, created as a fun programming exercise.

This repository contains three implementations of the classic game, each exploring a slightly different approach to handling user input and game logic.

## Versions

| Version | Description |
|---|---|
| Basic | A simple game using numeric input. |
| String Input | Allows the player to enter their choice as text. |
| Multi-Round | Extends the game to support multiple rounds. |

## How to Play

1. Run the program.
2. Enter your choice: Rock, Paper, or Scissors (depending on the version).
3. The computer randomly generates its choice.
4. The winner of the round is determined using the classic rules:

- Rock beats Scissors.
- Scissors beats Paper.
- Paper beats Rock.

## Built With

- C
- Standard C Library (`stdio.h`, `stdlib.h`, `time.h`)

## Running the Project

Compile a version using GCC:

```bash
gcc main.c -o rock-paper-scissors
```

Run the executable:

```bash
./rock-paper-scissors
```

*Replace `main.c` with the source file you want to compile.*

## What I Practiced

- Working with functions and parameters.
- Using conditional statements (`if` / `else`).
- Handling user input with `scanf()`.
- Generating random choices using `rand()` and `srand()`.
- Using loops to manage multiple rounds.
- Comparing values to determine game outcomes.

---

*A small project made for fun and C practice.*
