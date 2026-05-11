# 2D Geometry OOP Python

A simple Python project based on Object-Oriented Programming (OOP) concepts to perform various 2D coordinate geometry operations.

## Features

- Create and display 2D points
- Calculate distance between two points
- Find distance of a point from origin
- Check whether a point lies on a line
- Find distance between a point and a line
- Check whether two lines intersect

## Concepts Used

- Classes and Objects
- Constructors
- Instance Methods
- Encapsulation
- Mathematical Computations
- Coordinate Geometry

## Classes

### Point Class

Methods:
- `euclidean_distance()`
- `distance_from_origin()`

### Line Class

Methods:
- `point_on_line()`
- `distance_of_line_from_the_point()`
- `intersection_of_two_lines()`

## Example

```python
p1 = Point(2,3)
p2 = Point(5,7)

print(p1.euclidean_distance(p2))

l1 = Line(1,4,89)
l2 = Line(4,16,32)

print(l1.intersection_of_two_lines(l2))
```

## Mathematical Formulas Used

Distance between two points:

d = √((x₂ - x₁)² + (y₂ - y₁)²)

Distance between point and line:

d = |ax + by + c| / √(a² + b²)

## Author

Suryakant Samantray
