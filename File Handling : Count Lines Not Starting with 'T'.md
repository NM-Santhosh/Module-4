# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode** using a `with` statement.
2. Initialize a counter `count` to `0`.
3. Iterate through each line of the file:
   - Check if the line is non-empty and its first character is **not** `'T'`.
   - If so, increment `count` by `1`.
4. After processing all lines, print `count`.

## 🧾 Program
```python
count = 0

with open("story.txt", "r", encoding="utf-8") as file:
    for line in file:
        stripped_line = line.lstrip()
        if not stripped_line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```

## Output
```text
Number of lines not starting with 'T': 2
```

## Result
The Python program successfully reads `story.txt` and counts the number of lines that do not start with `'T'`.
