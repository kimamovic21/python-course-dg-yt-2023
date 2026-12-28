# Lesson 01: Hello World

## Setup

Install [Python](https://www.python.org/downloads/) and [Visual Studio Code](https://code.visualstudio.com/). In VS Code, install Microsoft's **Python** extension; debugging also requires the **Python Debugger** extension. Pylance provides code completion and analysis.

### Useful VS Code extensions

Open the Extensions view with `Ctrl+Shift+X` and search for an extension by name:

- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) (Microsoft) provides Python support, including running code and selecting an interpreter.
- [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) (Microsoft) provides code completion and error checking.
- [Python Debugger](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy) (Microsoft) lets you use breakpoints and inspect variables.
- [Ruff](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff) (Astral Software), optional, checks Python code and can format it.
- [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) (Microsoft), optional, adds notebook support. Running notebooks also requires a suitable Python environment and kernel.

The first three are recommended by this project's VS Code configuration. Ruff and Jupyter are optional and are not needed for the current examples.

The `py` commands below are for Windows. Open a terminal in VS Code using **Terminal > New Terminal**.

## Python in the terminal

Enter:

```powershell
py
```

If Python is available, this starts the interactive interpreter (REPL). It displays the version and the `>>>` prompt, where you can enter Python code directly:

```python
>>> print("Hello World!")
Hello World!
>>> exit()
```

`exit()` closes the interpreter and returns you to the terminal. If `py` is not recognized, check your Python installation and the [Python on Windows documentation](https://docs.python.org/3/using/windows.html).

To check the Python 3 version, enter the following in the terminal, **not** at the `>>>` prompt:

```powershell
py -3 --version
```

The command displays the selected Python 3 interpreter's version, for example `Python 3.13.0`, and exits. The actual version depends on your installation.

## Your first program

[hello.py](hello.py) contains:

```python
greeting = "Hello World!"
print(greeting)
```

The `greeting` variable holds text, and `print(greeting)` displays it:

```text
Hello World!
```

From the project root folder, run the program in the terminal:

```powershell
py -3 .\lesson01\hello.py
```

If you are already in the `lesson01` folder, use `py -3 hello.py`. On macOS and Linux, you can usually use `python3 lesson01/hello.py` from the project root.

## Running in VS Code

1. Open the project root folder and `lesson01/hello.py`.
2. Press `Ctrl+Shift+P`, select **Python: Select Interpreter**, and choose an installed Python 3 interpreter. The selected interpreter can differ from the one used by `py -3` in the terminal.
3. Click **Run Python File** (▶) in the top-right corner of the editor. The result appears in the integrated terminal.

To debug, set a breakpoint by clicking to the left of a line number and press `F5`. The included VS Code configuration runs the currently open Python file in the integrated terminal.

## Useful links

- [Python tutorial: assigning values to variables](https://docs.python.org/3/tutorial/introduction.html#using-python-as-a-calculator)
- [Python documentation: `print()`](https://docs.python.org/3/library/functions.html#print)
