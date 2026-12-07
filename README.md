# Lab-18---Rectangle-Class

## Directions
You will write a complete `Rectangle` class that models a geometric rectangle defined by its width and height. 

A `Rectangle` object can be created either by specifying its initial width and height (in that order), or with no arguments, which initializes both the width and height to `1.0`.

The `Rectangle` class must support the following operations:
* **`getWidth`** and **`getHeight`**, which report the rectangle's current width and height, respectively.
* **`getArea`**, which calculates and returns the area of the rectangle.
* **`scale`**, which resizes the rectangle by multiplying both its width and height by a given scale factor.
* **`isCongruent`**, which determines whether this rectangle has the exact same dimensions as another `Rectangle` object, accounting for the possibility that width and height may be reversed.

## Sample Usage and Expected Behavior
The following table shows a sequence of statements executed in a client program and the resulting return values or state changes:

| Statement | Return Value (blank if `void`) | Comment |
| :--- | :--- | :--- |
| `Rectangle r1 = new Rectangle(4.0, 5.0);` | | `r1` has width `4.0` and height `5.0` |
| `Rectangle r2 = new Rectangle();` | | `r2` has width `1.0` and height `1.0` |
| `r1.getWidth();` | `4.0` | Returns the current width of `r1` |
| `r1.getHeight();` | `5.0` | Returns the current height of `r1` |
| `r1.getArea();` | `20.0` | 4.0 &times; 5.0 = 20.0 |
| `r1.scale(2.5);` | | `r1` width becomes `10.0`, height becomes `12.5` |
| `r1.getArea();` | `125.0` | 10.0 &times; 12.5 = 125.0 |
| `Rectangle r3 = new Rectangle(12.5, 10.0);` | | `r3` has width `12.5` and height `10.0` |
| `r1.isCongruent(r3);` | `true` | `r1` (`10.0` by `12.5`) and `r3` (`12.5` by `10.0`) have identical dimensions |
| `r1.isCongruent(r2);` | `false` | `r1` (`10.0` by `12.5`) and `r2` (`1.0` by `1.0`) do not have identical dimensions |

## Implementation Requirements
Write the complete `Rectangle` class in `Rectangle.java`. All instance variables must be `private`, and all constructors and methods must be `public`.

## If time allows: 
Write a separate `RectangleRunner.java` file containing a `main` method that executes the statements in the table above and prints the returned values to verify your class works as specified.
