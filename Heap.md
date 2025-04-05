## Heap
Heaps in Python are binary trees that satisfy the heap property: in a min-heap, the value of each node is less than or equal to the value of its children; in a max-heap, the value of each node is greater than or equal to the value of its children. Python's heapq module provides an implementation of the min-heap. 

Key operations provided by the heapq module:

`heapq.heappush(heap, item):` Adds an item to the heap, maintaining the heap property.

`heapq.heappop(heap):` Removes and returns the smallest item from the heap, maintaining the heap property.

`heapq.heapify(x):` Transforms a list x into a heap, in-place.

`heapq.nlargest(n, iterable, key=None):` Returns a list with the n largest elements from the dataset.

`heapq.nsmallest(n, iterable, key=None):` Returns a list with the n smallest elements from the dataset.

### Basic Usage
```Python
import heapq

# Create an empty heap (represented as a list)
my_heap = []

# Add elements to the heap
heapq.heappush(my_heap, 5)
heapq.heappush(my_heap, 1)
heapq.heappush(my_heap, 3)

print(my_heap)  # Output: [1, 5, 3]

# Get the smallest element (and remove it from the heap)
smallest = heapq.heappop(my_heap)
print(smallest)  # Output: 1
print(my_heap)  # Output: [3, 5]

# Transform a list into a heap
my_list = [5, 2, 8, 1, 9, 4]
heapq.heapify(my_list)
print(my_list)  # Output: [1, 2, 4, 5, 9, 8]
***
```

Time Complexity
heappush and heappop have a time complexity of O(log n), where n is the number of elements in the heap.
heapify has a time complexity of O(n).
nlargest and nsmallest have a time complexity of O(n log k), where k is the number of largest/smallest elements to be retrieved.
Applications
Heaps are useful for: Implementing priority queues, Finding the smallest or largest element in a collection, Heap sort, and Graph algorithms like Dijkstra's shortest path algorithm.
***
