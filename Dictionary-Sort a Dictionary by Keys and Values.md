# 📘 Dictionaries in Python: Sort a Dictionary by Keys and Values

## 🎯 Aim
To write a Python program that sorts a dictionary **by keys** and **by values** (in ascending order) and displays both sorted dictionaries.

## 🧠 Algorithm
1. Define a dictionary `scores` with key-value pairs.
2. Sort the dictionary by keys using `sorted(scores.items())` and convert it back to a dictionary with `dict()`.
3. Sort the dictionary by values using `sorted(scores.items(), key=lambda item: item[1])` and convert it back to a dictionary with `dict()`.
4. Print the original dictionary, the key-sorted dictionary, and the value-sorted dictionary.

## 💻 Program
```python
scores = {
    "math": 92,
    "science": 85,
    "english": 95,
    "history": 78,
}

sorted_by_keys = dict(sorted(scores.items()))
sorted_by_values = dict(sorted(scores.items(), key=lambda item: item[1]))

print("Original dictionary:", scores)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Output
```text
Original dictionary: {'math': 92, 'science': 85, 'english': 95, 'history': 78}
Sorted by keys: {'english': 95, 'history': 78, 'math': 92, 'science': 85}
Sorted by values: {'history': 78, 'science': 85, 'math': 92, 'english': 95}
```

## Result
The Python program successfully sorts a dictionary by both keys and values using `sorted()` and prints the resulting dictionaries.
