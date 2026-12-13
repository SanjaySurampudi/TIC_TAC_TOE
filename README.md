# Tic-Tac-Toe (C++)

A simple two-player, console-based Tic-Tac-Toe game developed in C++.
Players take turns selecting positions on a 3×3 board. Player 1 uses
**X**, and Player 2 uses **O**.

## Features

-   Displays a 3×3 Tic-Tac-Toe board in the console.
-   Supports two-player gameplay.
-   Allows players to select cells using positions numbered 1--9.
-   Checks whether a selected cell is already occupied.
-   Checks rows, columns, and diagonals for a winning combination.
-   Includes a replay prompt after a draw.

## Technologies Used

-   **Language:** C++
-   **Standard Library:** C++ Standard Library (`bits/stdc++.h`)
-   **Concepts:** 2D character arrays, functions, loops, conditional
    statements, input/output, and basic game logic.

## How to Compile and Run

### Using g++

``` bash
g++ tic_tac_toe.cpp -o tic_tac_toe
./tic_tac_toe
```

On Windows:

``` bash
g++ tic_tac_toe.cpp -o tic_tac_toe.exe
tic_tac_toe.exe
```

## How to Play

1.  Run the program.
2.  The board displays positions 1 through 9.
3.  Player 1 selects a position and places **X**.
4.  Player 2 selects an available position and places **O**.
5.  The game checks for a winning combination after each move.
6.  A player wins by completing a row, column, or diagonal.

## Board Layout

``` text
  1 | 2 | 3
 ---|---|---
  4 | 5 | 6
 ---|---|---
  7 | 8 | 9
```

## Project Purpose

This project provides practice with fundamental C++ programming concepts
by implementing a familiar turn-based game. It is suitable as a
beginner-level console application and can be extended with improved
input validation, a reliable draw condition, and a replay option after
either a win or a draw.
