# Lesson 02: Welcome Message

[welcome.py](welcome.py) uses variables and `print()` to display a welcome message inside a text border.

The variables `line01`, `line02`, and `line03` hold the lines of text. The program prints a blank line first, then prints the stored lines in order. It reuses `line01` and `line02` to complete the border.

## Run the program

From the project root folder on Windows:

```powershell
py -3 .\lesson02\welcome.py
```

On macOS and Linux, use `python3 lesson02/welcome.py`. To run it in VS Code, open `welcome.py` and click **Run Python File** (▶); see [Lesson 01](../lesson01/README.md#running-in-vs-code) for setup.

The program prints a blank line followed by:

```text
********************
*                  *
*     WELCOME!     *
*                  *
********************
```

## Useful links

- [Python tutorial: text and strings](https://docs.python.org/3/tutorial/introduction.html#text)
- [Python documentation: `print()`](https://docs.python.org/3/library/functions.html#print)