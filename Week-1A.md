**Exercise 1 Arrays (Tuples, Lists, Dictionaries):**

A. Write a function that returns true if and only if two lists contain the same elements in the same order. E.g. `['one', 'two', 'three'], ['one', 'two', 'three']` returns true and `['one', 'two', 'three'], ['one', 'three', 'two']` returns false. Write another function that returns true if an only if two lists contain the same elements in any order. E.g. `['one', 'two', 'three'], ['one', 'three', 'two']` returns true and `['one', 'two', 'three'], ['one', 'two', 'three', 'three']` returns false.

B. You are going to use a "list of lists" to represent a N x N matrix of binary values. Write a function that takes a black and white image represented by an NxN matrix and outputs the image rotated by 90 degrees. Can you do this in place?

Here is a code snippet that initializes a 2 x 2 matrix:

`from random import randint`
`# Create a list containing 2 lists, each of 2 items, all set to 0`
`w, h = 8, 5. `
`Matrix = [[0 for x in range(w)] for y in range(h)]`
`# Create a list containing 2 lists, each of 2 items, all set to 0`
`Matrix[0][0] = randint(0,1)`
`Matrix[0][1] = randint(0,1)`
`Matrix[1][0] = randint(0,1)`
`Matrix[1][1] = randint(0,1)`

C. Use a dictionary data structure to find the 25 most frequently used words in The Complete Works of William Shakespeare. You can download the input text file here: [http://ocw.mit.edu/ans7870/6/6.006/s08/lecturenotes/files/t8.shakespeare.txt](http://ocw.mit.edu/ans7870/6/6.006/s08/lecturenotes/files/t8.shakespeare.txt). You don't have to remove the legal disclaimer on the top.

**Exercise 2 - Strings:**

A. Given two strings, write a function that decides if one is a permutation of the other. Explore the features of Python to help you write as few lines of code as possible.

B. Implement a method to perform basic string compression using the counts of repeated characters. For example, the string aabcccccaaa would become a2b1c5a3. If the "compressed" string would not become smaller than the original string, your method should return the original string. You can assume the string has only upper and lower case letters (a-z).

**Exercise 3 - Linked Lists:**

**Exercise 4 - Stacks:**


**Exercise 5 - Queues:**
