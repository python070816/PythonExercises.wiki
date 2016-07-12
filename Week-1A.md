**Exercise 1 Arrays (Tuples, Lists, Dictionaries):**

A. Write a function that returns true if and only if two tuples contain the same elements in the same order. E.g. `('one', 'two', 'three'), ('one', 'two', 'three')` returns true and `('one', 'two', 'three'), ('one', 'three', 'two')` returns false. Write another function that returns true if two tuples contain the same elements in any order. E.g. `('one', 'two', 'three'), ('one', 'three', 'two')` returns true and `('one', 'two', 'three'), ('one', 'two', 'three', 'three')` returns false. Finally, write a function that returns true if the two tuples contain the same elements in any order and ignoring duplicity. E.g. `('one', 'two', 'three'), ('two', 'one', 'three', 'three')` returns true and `('one', 'two'), ('one', 'two', 'three')` returns false.

B. You are going to use a "list of lists" to represent a N x N matrix of binary values. Write a function that takes a black and white image represented by an NxN matrix and outputs the image rotated by 90 degrees. Can you do this in place?

Here is a code snippet that initializes a 2 x 2 matrix:

```python
from random import randint
# Create a list containing 2 lists, each of 2 items, all set to 0
w, h = 8, 5
Matrix = [[0 for x in range(w)] for y in range(h)]
# Use random assignment to create the image for rotation
Matrix[0][0] = randint(0,1)
Matrix[0][1] = randint(0,1)
Matrix[1][0] = randint(0,1)
Matrix[1][1] = randint(0,1)
```
C. Use a dictionary data structure to find the 25 most frequently used words in The Complete Works of William Shakespeare. You can download the input text file here: [http://ocw.mit.edu/ans7870/6/6.006/s08/lecturenotes/files/t8.shakespeare.txt](http://ocw.mit.edu/ans7870/6/6.006/s08/lecturenotes/files/t8.shakespeare.txt). You don't have to remove the legal disclaimer on the top.

**Exercise 2 - Strings:**

A. Given two strings, write a function that decides if one is a permutation of the other. Explore the features of Python to help you write as few lines of code as possible.

B. Implement a method to perform basic string compression using the counts of repeated characters. For example, the string aabcccccaaa would become a2b1c5a3. If the "compressed" string would not become smaller than the original string, your method should return the original string. You can assume the string has only upper and lower case letters (a-z).

**Exercise 3 - Linked Lists:**

Either use Python's built-in lists (easier), or implement your own class to manipulate a linked lists (harder). You have two numbers represented by a linked list, where each node contains a single digit. The digits are stored in reverse order, such that the 1's digit is at the head of the list. Write a function that adds the two numbers and returns the sum as a linked list.

```
Example: 617 + 295 = 912
Input: [7, 1, 6] + [5, 9, 2]
Output [2, 1, 9]
```

Followup: suppose the digits are stored in forward order. Repeat the above problem.

```
Example: 617 + 295 = 912
Input: [6, 1, 7] + [2, 9, 5]
Output: [9, 1, 2]
```

**Exercise 4 - Stacks:**

The list methods make it very easy to use a list as a stack, where the last element added is the first element retrieved (“last-in, first-out”). To add an item to the top of the stack, use `stack.append()`. To retrieve an item from the top of the stack, use `stack.pop()`, and to access the item without removing it use `stack[-1]`. Use `if not stack` to test if the stack is empty.

Write a program to sort a stack in ascending order (with biggest items on top). You may use at most one additional stack to hold items and only use the above mentioned four operations to manipulate the two stacks.

**Exercise 5 - Queues:**

Lists do not make efficient queues. Instead we will use `collections.deque` which was designed to have fast appends and pops from both ends. Inspect the following code and write down the result you expect. Run the code to compare.

```python
from collections import deque
d = deque()
d.append('1')
d.extend([6,7,8]
d.append('2')
d.rotate(1)
d.append(len(d))
d.extendleft([0])
d.pop()
d.popleft()
d.rotate(-2)
```