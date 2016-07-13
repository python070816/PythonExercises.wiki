**Exercise 1 Trees:**

Write a class that implements a binary search tree. The class should allow you to insert an element, remove an element, find an element, find a predecessor and successor, print the number of elements in the tree, and print the content of the tree.

**Exercise 2 - Trees:**

Design an algorithm and write code to find the first common ancestor of two nodes in a binary tree. Avoid storing additional nodes in a data structure. Note: this is not necessarily a binary search tree.

**Exercise 3 - Graphs:**

The code below implements depth first search on a graph and prints the nodes that are in the same connected component as node A.

```Python
graph = {'A': set(['B', 'C']),
         'B': set(['A', 'D', 'E']),
         'C': set(['A', 'F']),
         'D': set(['B']),
         'E': set(['B', 'F']),
         'F': set(['C', 'E']),
         'G': set(['H']),
         'H': set(['G'])}

def dfs(graph, start):
    visited, stack = set(), [start]
    while stack:
        vertex = stack.pop()
        if vertex not in visited:
            visited.add(vertex)
            stack.extend(graph[vertex] - visited)
    return visited

print dfs(graph, 'A')
```

Write a function `bfs(graph,start)` that implements breadth first search. Use the function to find out if a graph contains a cycle.

**Exercise 4 - Graphs:**

DRAFT DRAFT DRAFT: Mini project: use the NetworkX graph library to manipulate a large data set. Start by exploring the NetworkX library. Examples of use of the library are [here](https://networkx.readthedocs.io/en/stable/examples/). Then download a sample data sets from [here](https://snap.stanford.edu/). One suitable data set is the directed graph of the California road network [here](https://snap.stanford.edu/data/roadNet-CA.html). Read the graph, print the graph properties (see [here](https://networkx.readthedocs.io/en/stable/examples/basic/properties.html)), and plot a degree histogram (see [here](https://networkx.readthedocs.io/en/stable/examples/drawing/degree_histogram.html)).

**Exercise 5 - Sets and Bit manipulations:**

A. On the input you have the names of people who registered for a class (represented as a set) as well as the attendance list for each lecture (represented as a list of sets). Write the following four functions. The first one returns a set containing the names of people who attended at least one lecture. The second returns a set of people who registered for the class but didn't attend any lecture. The third returns a set of people who attended at least one lecture but did not register. The fourth returns a set of people who attended the first lecture but did not attend any of the subsequent lectures. 

B. The following shifting and bitwise logical operators can be applied to integers: `<<, >>, &, |, ^, ~`. Write a function to determine the number of bits you would need to flip to convert integer A to integer B.

```
Example:
Input: 29 (or 11101), 15 (or 01111)
Output: 2
```