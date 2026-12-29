# Lesson 06: Lists and Tuples

[lists.py](lists.py) demonstrates how to create, inspect, and modify lists, then introduces tuples. The examples print their results as they run, so you can follow how the values change.

## Run the program

From the project root on Windows:

```powershell
py -3 .\lesson06\lists.py
```

On macOS and Linux, use `python3 lesson06/lists.py`. You can also open the file in VS Code and click **Run Python File** (▶). No additional packages are needed.

## Lists

A list stores an ordered collection of values. Lists can contain different types, can be empty, and can be changed after they are created:

```python
users = ['Dave', 'John', 'Sara']
data = ['Dave', 42, True]
emptylist = []
```

### Reading values

- `"Dave" in emptylist` checks membership and returns `False`.
- `users[0]` accesses the first item, while `users[-2]` accesses the second item from the end.
- `users.index('Sara')` finds Sara's index, and `len(data)` gives the number of items.
- A slice such as `users[0:2]` returns a new list from index `0` up to, but not including, index `2`. An omitted start or end uses the corresponding boundary.

### Changing a list

The script prints `users` after each operation:

- `append()` adds one item at the end; `+=` and `extend()` add items from another iterable.
- `insert()` adds an item at a chosen position. Slice assignment can insert items, as in `users[2:2] = ['Eddie', 'Alex']`, or replace a range, as in `users[1:3] = ['Robert', 'JPJ']`.
- `remove()` deletes the first matching value. `pop()` removes and returns the last item when called without an index.
- `del users[0]` deletes an item by index; `data.clear()` removes all items while keeping the list.

### Sorting, reversing, and copying

`users.sort()` sorts the original list. `users.sort(key=str.lower)` sorts using lowercase versions of the strings as keys, without changing the strings themselves. `nums.reverse()` reverses the original list's current order; it does not sort it.

In contrast, `sorted(nums, reverse=True)` returns a new list in descending order and leaves `nums` unchanged. The script also makes copies using `nums.copy()`, `list(nums)`, and `nums[:]`; sorting one copy does not change `nums`. These are **shallow copies**, meaning that nested objects, if present, are still shared.

## Tuples

A tuple is an ordered collection whose items cannot be reassigned. The example creates tuples with `tuple()` and parentheses, converts one to a list and back, and uses `type()` to inspect the result.

Tuple unpacking assigns values to variables:

```python
anothertuple = (1, 4, 2, 8, 2, 2)
(one, *two, hey) = anothertuple
```

Here, `one` is `1`, `two` is the list `[4, 2, 8, 2]`, and `hey` is `2`. Finally, `anothertuple.count(2)` returns `3`, the number of occurrences of `2`.

## Useful links

- [Python tutorial: lists and list methods](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
- [Python tutorial: tuples and sequences](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences)
- [Python documentation: `sorted()`](https://docs.python.org/3/library/functions.html#sorted)