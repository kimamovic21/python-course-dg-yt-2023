# Lesson 05: Rock, Paper, Scissors

[rps.py](rps.py) is a one-round rock, paper, scissors game against the computer.

## Run the program

From the project root on Windows:

```powershell
py -3 .\lesson05\rps.py
```

On macOS and Linux, use `python3 lesson05/rps.py`. You can also open the file in VS Code and click **Run Python File** (▶).

## How to play

Enter `1` for rock, `2` for paper, or `3` for scissors, then press Enter. The computer randomly selects its move, and the program displays both choices and the result: a win, a loss, or a tie.

The program exits with a message if the number is outside the range `1` to `3`. Non-numeric input raises a `ValueError` during conversion. Run the program again to play another round.

## Topics covered

- Reading input with `input()` and converting text to an integer with `int()`.
- Using `if`, `elif`, `else`, and logical operators to check the choices and decide the result.
- Using an `Enum` to name the possible moves.
- Selecting a random move with `random.choice()` and exiting with `sys.exit()`.

The `random`, `enum`, and `sys` modules are part of Python's standard library; no additional packages are needed.

## Useful links

- [Python documentation: `input()`](https://docs.python.org/3/library/functions.html#input)
- [Python documentation: `random.choice()`](https://docs.python.org/3/library/random.html#random.choice)
- [Python documentation: `enum`](https://docs.python.org/3/library/enum.html)
- [Python documentation: `sys.exit()`](https://docs.python.org/3/library/sys.html#sys.exit)