# Lesson 07: Dictionaries and Sets

[dictionaries.py](dictionaries.py) demonstrates how to create and modify dictionaries and sets. It prints results throughout the script so you can follow each operation.

## Run the program

From the project root on Windows:

```powershell
py -3 .\lesson07\dictionaries.py
```

On macOS and Linux, use `python3 lesson07/dictionaries.py`. You can also open the file in VS Code and click **Run Python File** (▶). No additional packages are needed.

## Dictionaries

A dictionary stores values under keys. The script creates the same dictionary using both a literal and the `dict()` constructor:

```python
band = {"vocals": "Plant", "guitar": "Page"}
band2 = dict(vocals="Plant", guitar="Page")
```

### Reading and changing values

- `band["vocals"]` and `band.get("guitar")` retrieve values by key. For a missing key, square brackets raise `KeyError`, while `get()` returns `None` unless another default is supplied.
- `keys()`, `values()`, and `items()` provide views of the keys, values, and key-value pairs. `"guitar" in band` checks whether a key exists.
- `band["vocals"] = "Coverdale"` changes a value. `band.update({"bass": "JPJ"})` adds a key-value pair; `update()` can also change existing keys.
- `pop("bass")` removes the specified key and returns its value. `popitem()` removes and returns the last inserted key-value pair.
- `del band["drums"]` removes an entry, while `band2.clear()` removes all entries. `del band2` deletes the variable name.

### Copies and nested dictionaries

`band.copy()` and `dict(band)` create new dictionaries. Adding a key to a copy does not add it to the original. Assigning `band2 = band` instead would make both names refer to the same dictionary. The copies are **shallow**: nested mutable values would still be shared.

The script also stores dictionaries inside `band`. For example, `band["member1"]["name"]` accesses the name inside the nested `member1` dictionary.

## Sets

A set holds unique values. The script creates sets using `{1, 2, 3}` and `set((1, 2, 3, 4))`. Duplicate values are kept only once: in a set, `True` compares equal to `1`, and `False` compares equal to `0`. Set elements cannot be accessed by index, and their displayed order is not guaranteed.

- `2 in nums` checks membership, and `len(nums)` counts the elements.
- `nums.add(8)` adds one element; `nums.update(morenums)` adds elements from another iterable.
- `one.union(two)` returns a new set containing elements from both sets.
- `one.intersection_update(two)` changes `one` to keep only elements present in both sets.
- `one.symmetric_difference_update(two)` changes `one` to keep elements present in exactly one of the two sets. With `{1, 2, 3}` and `{2, 3, 4}`, the result is `{1, 4}`.

## Useful links

- [Python tutorial: dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)
- [Python documentation: dictionary methods](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)
- [Python tutorial: sets](https://docs.python.org/3/tutorial/datastructures.html#sets)
- [Python documentation: set operations](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)