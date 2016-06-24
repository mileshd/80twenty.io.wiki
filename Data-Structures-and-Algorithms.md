## Data Structures

### Binary Search Tree

### Graph

### Hash Table

### Heap

### Linked List

### Queue

### Set

### Stack

A structure where insertion and deletion of items take place at one end called the top of the stack. The implementation is LIFO (Last In First Out). The three primary operations performed on stacks are 1) inserting an item into the stack (push), 2) deleting an item from the stack (pop), and 3) displaying the contents from the stack (pip).

```
function Stack(capacity) {
  this._capacity = capacity || Infinity;
  this._storage = {};
  this._count = 0;
}

// O(1)
Stack.prototype.push = function push(value) {
  if (this._count < this._capacity) {
    this._count += 1
    this._storage[this._count] = value;
    return this._count;
  }
  return 'Max capacity reached. Remove element before adding a new one.'
};

// O(1)
Stack.prototype.pop = function pop() {
  this._count -= 1;
  var value = this._storage[this._count];
  if (this._count < 0) {
    this._count = 0;
  }
  return value;
};

// O(1)
Stack.prototype.peek = function peek() {
  this._count -= 1;
  return this._storage[this._count];
};

// O(1)
Stack.prototype.count = function count() {
  return this._count;
};
```

### Tree

## Sorting Algorithms

### Bubble Sort

### Selection Sort

### Insertion Sort

### Merge Sort

### Quick Sort

## Searching Algorithms

### Binary Search Array