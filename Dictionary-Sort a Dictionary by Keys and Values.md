# 📘 Dictionaries in Python: Key Existence Check

## 🎯 Aim
To write a Python program that checks whether a given key exists in a dictionary.

## 🧠 Algorithm
1. Define a dictionary `person` with key-value pairs (e.g., `name`, `age`, `city`).
2. Read the key to search for from the user (or use a predefined key).
3. Use the `in` operator to check if the key exists in the dictionary.
4. Print a message indicating whether the key is present or not.

## 💻 Program
```python
person = {
    "name": "Santhosh",
    "age": 18,
    "city": "Chennai",
}

key = input("Enter the key to check: ")

if key in person:
    print(f"Key '{key}' exists with value: {person[key]}")
else:
    print(f"Key '{key}' does not exist in the dictionary.")
```

## Output
```text
Enter the key to check: city
Key 'city' exists with value: Chennai
```

## Result
The Python program successfully checks for key existence in a dictionary using the `in` membership operator.
