**Exercise 1 - Basics Object Oriented Design and Inheritance:**

Create a class called GeometricObject and three classes that inherit from it: Circle, Triangle and Rectangle. The base class GeometricObject has a variable color and methods `getColor()` and `setColor()` that store and retrieve the color of the object. Use the `__init__()` method to set the default color to be white before the setColor method is used for the first time. Use inheritance to create the Circle, Triangle and Rectangle objects and specify their dimensions. Implement a method `area()` that returns the area of the object. Use a property to return the area, i.e., you should be able to calculate the area by using the command `object.area` rather than `object.area()`.

**Exercise 2 - Operator Overloading in Object Oriented Design:**

Create your own class that stores a m x n matrix of real numbers. Overload the +, -, and * operators to allow matrix addition, subtraction and multiplication. When you are done run the following methods to test your implementation:

```Python
    def testAdd(self):
        m1 = Matrix.fromList([[1, 2, 3], [4, 5, 6]])
        m2 = Matrix.fromList([[7, 8, 9], [10, 11, 12]])        
        m3 = m1 + m2
        self.assertTrue(m3 == Matrix.fromList([[8, 10, 12], [14,16,18]]))

    def testSub(self):
        m1 = Matrix.fromList([[1, 2, 3], [4, 5, 6]])
        m2 = Matrix.fromList([[7, 8, 9], [10, 11, 12]])        
        m3 = m2 - m1
        self.assertTrue(m3 == Matrix.fromList([[6, 6, 6], [6, 6, 6]]))

    def testMul(self):
        m1 = Matrix.fromList([[1, 2, 3], [4, 5, 6]])
        m2 = Matrix.fromList([[7, 8], [10, 11], [12, 13]])
        self.assertTrue(m1 * m2 == Matrix.fromList([[63, 69], [150, 165]]))
        self.assertTrue(m2 * m1 == Matrix.fromList([[39, 54, 69], [54, 75, 96], [64, 89, 114]]))
```

**Exercise 3 - Python Features and Terminology:**

Explain the following terms in the context of object oriented programming in Python:

A. What is the role of the `__init__()` and `__del__()` methods of a class?

B. How do you initialize and maintain a variable that is shared among all instances of a class? How do you initialize and maintain a variable that is assigned to a specific instance of the class?

C. What is dynamic binding (polymorphism)?

D. Explain the use of the decorators `@staticmethod` and `@classmethod`.

E. How do you define and use an abstract base class? What is a metaclass?

**Exercise 4 - Mathematics:**

A. Use the math module to write a function surface() that returns the surface area of a cone. The parameters of the function are the radius and height of the cone.

B. Use the numbers module to write a function complex_sum() that accepts a list of complex numbers as a parameter and returns their sum.

C. Use the random module and write a function stats101() that does the following. It accepts 2 parameters a and b and generates 100 random integers where each of the integers x is in the range a <= x <= b. Store the integers and calculate the mean, median, minimum, maximum, standard deviation and variance.

D. Repeat exercise C but this time generate the 100 numbers with Gaussian distribution with mean (a + b) / 2 and standard deviation (b - a) / 10.

E. Use Python as a calculator to calculate e^5 - ln(12345) + log_10(100000) - sqrt(6789).

**Exercise 5 - Algebra (Vectors and Matrices):**

DRAFT DRAFT DRAFT

Explore the numpy.linalg module [[here|http://docs.scipy.org/doc/numpy/reference/routines.linalg.html]].

A. Norms of vectors a = ..., b = ....

B. Encode matrices A = ... B = .... Calculate A * B, 5 * A, A^-1, A^T, det(A).

C. Test if the following matrices are Hermitian: diag(...), ..., ....

D. SVD application.

E. Solve equations.