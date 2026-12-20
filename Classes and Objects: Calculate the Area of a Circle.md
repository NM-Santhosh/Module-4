# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```python
x = ('p', 'y', 't', 'h', 'o', 'n', 4, 8, 12)

has_n = 'n' in x
has_8 = 8 in x

print("Contains 'n':", has_n)
print("Contains 8:", has_8)
```

## Output
```text
Contains 'n': True
Contains 8: True
```

## Result
The Python program successfully checks for the existence of `'n'` and `8` in the tuple `x` using the `in` membership operator.
