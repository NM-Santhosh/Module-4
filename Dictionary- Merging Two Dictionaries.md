# 📘 Dictionaries in Python: Merge Two Dictionaries

## 🎯 Aim
To write a Python program that merges two dictionaries into a single dictionary and prints the resulting combined dictionary.

## 🧠 Algorithm
1. Define the first dictionary `dict1` with key-value pairs.
2. Define the second dictionary `dict2` with key-value pairs.
3. Merge `dict1` and `dict2` using the dictionary unpacking/union operator (`{**dict1, **dict2}` or `dict1 | dict2`).
4. Store the merged result in a variable `merged_dict`.
5. Print the merged dictionary.

## 💻 Program
```python
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}

merged_dict = {**dict1, **dict2}

print("Merged dictionary:", merged_dict)
```

## Output
```text
Merged dictionary: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

## Result
The Python program successfully merges two dictionaries into a single dictionary and displays the result.
