# Lesson 08: Loops and Replaying the Game

This lesson introduces loops in [loops.py](loops.py) and applies them to an updated rock, paper, scissors game in [rps2.py](rps2.py).

## Run the examples

From the project root on Windows:

```powershell
py -3 .\lesson08\loops.py
py -3 .\lesson08\rps2.py
```

On macOS and Linux, use `python3 lesson08/loops.py` and `python3 lesson08/rps2.py`. You can also open either file in VS Code and click **Run Python File** (▶). No additional packages are needed.

## Loop examples

`loops.py` contains both active code and commented-out examples. Only the active code runs unless you uncomment another example.

### Counting with `range()`

```python
for x in range(5, 101, 5):
    print(x)
else:
    print("Glad that's over!")
```

`range(5, 101, 5)` starts at `5`, increases by `5`, and stops before `101`, so it prints `5` through `100`. The loop's `else` block runs when the loop finishes normally; it does not run if the loop ends with `break`.

The commented examples also demonstrate `while`, iterating through a list or string, and other forms of `range()`. They show how `break` exits a loop and `continue` skips the rest of the current iteration.

### Nested loops

The active nested loop visits each action (`codes`, `eats`, and `sleeps`) and, for each action, visits every name. This prints nine lines, beginning with:

```text
Dave codes.
Sara codes.
John codes.
```

A commented-out version reverses the nesting, grouping the output by name instead.

## Replaying rock, paper, scissors

Unlike the one-round game in [Lesson 05](../lesson05/README.md), `rps2.py` uses a `while` loop to play multiple rounds:

1. The player enters `1` for rock, `2` for paper, or `3` for scissors. The input is converted to an integer.
2. The computer randomly selects a move. The `RPS` enum gives the numeric moves names, and the program prints both choices.
3. Conditional statements determine whether the player wins, Python wins, or the round is a tie.
4. The player is asked whether to play again. `Y` or `y` starts another round using `continue`; any other response ends the loop.

An integer outside `1` to `3` exits with an error message, while non-numeric input raises `ValueError`. After quitting, `sys.exit("Bye! 👋")` prints the message and exits with a non-zero status because it receives a string.

## Useful links

- [Python tutorial: `for` statements](https://docs.python.org/3/tutorial/controlflow.html#for-statements)
- [Python tutorial: `range()`](https://docs.python.org/3/tutorial/controlflow.html#the-range-function)
- [Python tutorial: `break`, `continue`, and loop `else`](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements)
- [Python documentation: `while` statement](https://docs.python.org/3/reference/compound_stmts.html#the-while-statement)
- [Python documentation: `sys.exit()`](https://docs.python.org/3/library/sys.html#sys.exit)