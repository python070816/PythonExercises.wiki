**Exercise 1 - Recursion & Dynamic Programming I:**

Given an infinite number of quarters (25 cents), dimes (10 cents), nickels (5 cents) and pennies (1 cent), write code to calculate the number of ways of representing n cents.

**Exercise 2 - Recursion & Dynamic Programming II:**

Given an M x N matrix in which each row and each column is sorted in ascending order, write a method to find an element.

**Exercise 3 - Recursion & Dynamic Programming III:**

You have a stack of n boxes, with widths w_i, heights h_i, and depths d_i. The boxes cannot be rotated and can only be stacked on top of one another if each box in the stack is strictly larger than the box above it in width, height, and depth. Implement a method to build the tallest stack possible, where the height of a stack is the sum of the heights of each box.

**Exercise 4 - Science Application - Dynamic Programming:**

DRAFT DRAFT DRAFT

**Exercise 5 - Generators and Decorators:**

A. Instead returning a single value, a function can generate an entire sequence of results if it uses the `yield` statement. Study the example below. Then write a generator for the Fibonacci sequence.

```Python
def countdown(n):
  while n > 0:
    yield n
    n -= 1
```

```
>>> c = countdown(100)
>>> c.next()
100
>>> c.next()
99
```

B. A decorator is a function that wraps another function or class to transparently alter or enhance the behavior of the object being wrapped.  

DRAFT DRAFT DRAFT Decorator example. Decorator problem.