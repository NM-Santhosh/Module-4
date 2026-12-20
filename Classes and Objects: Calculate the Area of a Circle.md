# Classes and Objects in Python: Area of a Circle

## 🎯 Aim
To write a Python program using classes and objects to calculate the **area of a circle** from a given radius.

## 🧠 Algorithm
1. Define a class named `Circle` with an `__init__` method that accepts `radius` and stores it as an instance attribute.
2. Add a method `area()` inside the `Circle` class to compute $\pi r^2$ (using `math.pi` or `3.14`).
3. Read the radius from the user and convert it to a floating-point number.
4. Create an object (instance) of `Circle` with the given radius.
5. Call `area()` on the object and print the calculated area.

## 🧾 Program
```python
import math


class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return math.pi * (self.radius ** 2)


radius = float(input("Enter the radius of the circle: "))
circle = Circle(radius)

print(f"Area of the circle: {circle.area():.2f}")
```

## Output
```text
Enter the radius of the circle: 5
Area of the circle: 78.54
```

## Result
The Python program successfully calculates the area of a circle using a `Circle` class and object.
