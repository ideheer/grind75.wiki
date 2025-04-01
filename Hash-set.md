# Hash set

Hash sets in Python are implemented using the built-in set data type. A set is an unordered collection of unique elements. It is similar to a mathematical set and supports operations like union, intersection, and difference. Underneath, Python sets utilize a hash table for efficient storage and retrieval of elements, providing average-case O(1) time complexity for insertion, deletion, and membership testing.

### Creating a set

``` Python
my_set = {1, 2, 3}  # Using curly braces
another_set = set([3, 4, 5])  # Using the set() constructor with a list
empty_set = set()  # Creating an empty set

```

### Adding and removing elements

```Python

my_set.add(4)  # Adds element 4 to the set
my_set.remove(1)  # Removes element 1 from the set
my_set.discard(5)  # Removes element 5 if it exists, does nothing otherwise

```

### Checking for membership

```Python

if 2 in my_set:
    print("2 is in the set")

```

### Set operations

```Python

set1 = {1, 2, 3}
set2 = {3, 4, 5}

union_set = set1.union(set2)  # Returns {1, 2, 3, 4, 5}
intersection_set = set1.intersection(set2)  # Returns {3}
difference_set = set1.difference(set2)  # Returns {1, 2}

```