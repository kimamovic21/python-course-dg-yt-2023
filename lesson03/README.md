# Lesson 03: Conditional Expressions

[meaning.py](meaning.py) assigns `42` to `meaning` and checks whether it is greater than `10`. The active code uses a conditional expression to choose which message to print:

```python
print('Right on!') if meaning > 10 else print('Not today')
```

The file also contains a commented-out `if`/`else` version. With the current value, the program prints a blank line followed by:

```text
Right on!
```

## Run the program

From the project root on Windows:

```powershell
py -3 .\lesson03\meaning.py
```

On macOS and Linux, use `python3 lesson03/meaning.py`. You can also open the file in VS Code and click **Run Python File** (▶).

## Useful links

- [Python documentation: conditional expressions](https://docs.python.org/3/reference/expressions.html#conditional-expressions)
- [Python tutorial: `if` statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements)