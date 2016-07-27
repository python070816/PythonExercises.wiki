**Exercise 1 - Recursion & Dynamic Programming I:**

Given an infinite number of quarters (25 cents), dimes (10 cents), nickels (5 cents) and pennies (1 cent), write code to calculate the number of ways of representing n cents.

**Exercise 2 - Recursion & Dynamic Programming II:**

Given an M x N matrix in which each row and each column is sorted in ascending order, write a method to find an element.

**Exercise 3 - Recursion & Dynamic Programming III:**

You have a stack of n boxes, with widths w_i, heights h_i, and depths d_i. The boxes cannot be rotated and can only be stacked on top of one another if each box in the stack is strictly larger than the box above it in width, height, and depth. Implement a method to build the tallest stack possible, where the height of a stack is the sum of the heights of each box.

**Exercise 4 - Science Application - Dynamic Programming:**

A simple similarity test of two DNA sequences searches for the longest common subsequence (LCS). In the LCS problem, we are given two character strings, X = x(0)x(1)x(2) ··· x(n−1) and Y = y(0)y(1)y(2) ··· y(m−1), over some alphabet (such as the alphabet {A,C,G,T} representing a nucleotide sequence, or an alphabet representing amino acids) and are asked to find a longest string S that is a subsequence of both X and Y. The longer the string the greater the similarity. One way to solve the longest common subsequence problem is to enumerate all subsequences of X and take the largest one that is also a subsequence of Y. Since each character of X is either in or not in a subsequence, there are potentially 2^n different subsequences of X, each of which requires O(m) time to determine whether it is a subsequence of Y. Thus, this brute-force approach yields an exponential-time algorithm that runs in O(2^(n)m) time, which is very inefficient. Fortunately, the LCS problem is efficiently solvable using dynamic programming. 

Implement the LCS problem using dynamic programming and estimate the running time using the big O notation. To
show that your program works, test it on the same sequences LYMLEKCLGPAFTPATRAAWSQLYGAV and LYMLFTPAFTPATRAAASQL.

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

B. Study [[this|http://simeonfranklin.com/blog/2012/jul/1/python-decorators-in-12-steps/]] blog post on decorators. You will create your own memoization decorator that remembers the results of previous function calls and if the function is called again with the same parameter the result is retrieved from the cache. First create a recursive function `recursive_factorial(n)` that calculates the factorial n! Test that it works for small n, but fails for some large n (typically above 1,000) due to exceeding the maximum recursion limit. Then create your memoization decorator and demonstrate that it works as intended.  Finally, use the built in @memoize decorator and check that it behaves identically.