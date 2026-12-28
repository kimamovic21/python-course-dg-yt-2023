# Lesson 04: Data Types

[data_types.py](data_types.py) explores strings, booleans, and numeric types using Python's built-in functions and the standard-library `math` module.

## Run the program

From the project root on Windows:

```powershell
py -3 .\lesson04\data_types.py
```

On macOS and Linux, use `python3 lesson04/data_types.py`. You can also open the file in VS Code and click **Run Python File** (▶). The script prints the results of each example in sequence.

## Topics covered

- **Strings (`str`):** joining text with `+` and `+=`, converting a number with `str()`, multiline strings, and escape sequences such as `\n` and `\t`.
- **String methods:** changing case, replacing text, removing surrounding whitespace, checking prefixes and suffixes, and aligning text to build a menu. String methods such as `replace()` return a new string rather than changing the original.
- **Indexing and slicing:** accessing characters with positive and negative indexes and selecting parts of a string with slices.
- **Booleans (`bool`):** `True` and `False`, including results from string checks.
- **Numbers:** integers (`int`), floating-point numbers (`float`), and complex numbers (`complex`), including real and imaginary parts.
- **Functions and conversions:** `type()`, `isinstance()`, `len()`, `abs()`, `round()`, and conversion between strings and numbers. Converting non-numeric text with `int()` raises a `ValueError`.
- **Math module:** `math.pi`, `math.sqrt()`, `math.ceil()`, and `math.floor()`. The module is included in Python's standard library; no additional package is needed.

For example, the script builds this menu using string alignment:

```text
========MENU========
Coffee..........  $1
Muffin..........  $2
Cheesecake......  $4
```

## Useful links

- [Python documentation: strings and string methods](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)
- [Python documentation: numeric types](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex)
- [Python documentation: built-in functions](https://docs.python.org/3/library/functions.html)
- [Python documentation: `math` module](https://docs.python.org/3/library/math.html)