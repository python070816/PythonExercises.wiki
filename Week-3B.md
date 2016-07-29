**Exercise 1 - Algorithms - Sorting:**

In this exercise you will explore the built-in sort() method. First use object oriented programming and write a class that represents an address book capable of storing multiple records. Each record in the address book contains a name, telephone number, and street address including the ZIP code in the standard US format ddddd. Sort the records using Python's built in sort() method based on the ZIP code. If there are multiple records with the same ZIP code sort these records according to the names. If there are multiple records with the same ZIP code and same name they can remain in an arbitrary order. Your implementation will most likely involve sorting a list of objects based on the attributes of the objects.

**Exercise 2 - Strings and Pattern Matching:**

We will use Python's built-in strings or the string module to manipulate strings. The re module can be also used to perform regular-expression pattern matching and replacement in strings.  Write code (typically just one line of code or a short function) that manipulates a given string as follows:

* Converts all letters in the string to capitals.
* Returns true if the string only consists of alphanumeric characters.
* Checks if a string contains a properly formated IP address (such as 69.89.31.226).
* Returns a substring consisting of the first eight characters if an only if the original string contains at least 8 characters.
* Reads an input file which contains one calendar date per line. The dates can be in any of the following formats: mm/dd/yy, mm/dd/yyyy, mm-dd-yy, or mm-dd-yyyy. Convert the dates to the mm/dd/yyyy format and print them into an output file.
* Write a function that checks if a password satisfies security requirements. The requirements are as follows. The password must be at least 8 characters long, contain at least one lower case letter, one upper case letter, and one special character from the set !@#$%^&*(). It must not contain any other characters. Furthermore, the password must not be equal to Passw0rd, Pas$word, Pas$w0rd, Pa$sword, Pa$sw0rd, Pa$$word, or Pa$$w0rd.

**Exercise 3 - Multiprocessing:**

In this exercise you will explore how to run a lengthy calculation faster on a multi-core machine. Python's interpreter only allows a single thread to execute at the same time. However, multiple subprocesses can run on multiple cores simultaneously. The subprocess module defines subprocesses and message passing.

First you will create a test program that performs a lengthy calculation that can be easily parallelized. Monte Carlo calculations are good candidates. Read how to estimate Pi using Monte Carlo [[here|http://polymer.bu.edu/java/java/montepi/MontePi.html]] and implement the Pi estion in Python. After testing your code parallelize it. Use the Process class in the multiprocessing module to start several processes that perform the calculation in parallel. Use interprocess communication to communicate the results from the individual processes back to the original caller and calculate the Pi estimate. If you have a multi-core machine make sure the processes are running simultaneously.

**Exercise 4 - Plots:**

Learn how to plot in Python. See e.g. [[here|http://www.scipy-lectures.org/intro/matplotlib/matplotlib.html]]. Prepare the following plots and add titles and labels as appropriate. 

* Display the following functions on a single plot: cos2x, ln (1+x), 0.25 x^3 - x^2 + 8.
* Reproduce the scatter plot [[here|http://www.seattlecentral.edu/qelp/sets/001/001.html]].
* Reproduce the histogram [[here|http://www.seattlecentral.edu/qelp/sets/049/049.html]].
* Plot a pie chart with the title “Browser Usage for April 2012” depicting the following data: Internet Explorer 18.3%, Firefox 35.8%, Chrome 38.3%, Safari 4.5%, Opera 2.3%.
 
**Exercise 5 - Optimization (Linear Programming):**

Learn how to use the scipy.optimize.linprog module to solve linear programs. Formulate and solve the following problem as a linear program:

Suppose that a farmer has a piece of farm land, say A square miles large, to be planted with either wheat or barley or some combination of the two. The farmer has a limited permissible amount F of fertilizer and P of insecticide which can be used, each of which is required in different amounts per unit area for wheat (F1, P1) and barley (F2, P2). Let S1 be the selling price of wheat, and S2 the price of barley, and denote the area planted with wheat and barley as x1 and x2 respectively. Find the optimal area to plant with wheat and barley.