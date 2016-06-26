## Data Structures

### Binary Search Tree

### Graph

### Hash Table

### Heap

### Linked List

### Queue

A structure where elements are kept in order and the principal operations on the collection are adding elements to the rear (enqueue) and removing elements from the front (dequeue). The queue is a sequential data structure which adheres to FIFO (First In First Out).

```
function Queue(capacity) {
    this._capacity = capacity || Infinity;
    this._storage = {};
    this._head = 0;
    this._tail = 0;
}

// O(1)
Queue.prototype.enqueue = function enqueue(value) {
    if (this.count() < this._capacity) {
        this._storage[this._tail] = value;
        this._tail += 1;
        return this.count();
    }
    return 'Max capacity already reached. Remove element before adding a new one.';
};

// O(1)
Queue.prototype.dequeue = function dequeue() {
    var value = this._storage[this._head];
    delete this._storage[this._head];
    if (this._head < this._tail) {
        this._head += 1;
    }
    return value;
};

// O(1)
Queue.prototype.peek = function peek() {
    return this._storage[this._head];
};

// O(1)
Queue.prototype.count = function count() {
    return this._tail - this._head;
};

// O(n)
Queue.prototype.contains = function contains(value) {
    for (var i = this._head; i < this._tail; i += 1) {
        if (value === this._storage[i]) {
            return true;
        }
    }
    return false;
};

// O(n)
Queue.prototype.until = function until(value) {
    for (var i = this._head; i < this._tail; i += 1) {
        if (this._storage[i] === value) {
            return i - this._head + 1;
        } 
    }
    return null;
};
```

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
  if (this.count() < this._capacity) {
    this._count += 1;
    this._storage[this._count] = value;
    return this._count;
  }
  return 'Max capacity reached. Remove element before adding a new one.';
};

// O(1)
Stack.prototype.pop = function pop() {
  var value = this._storage[this._count];
  delete this._storage[this._count];
    this._count -= 1;
  if (this._count < 0) {
    this._count = 0;
  }
  return value;
};

// O(1)
Stack.prototype.peek = function peek() {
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

A comparison sort that repeatedly swaps adjacent elements that are out of order. It makes n-1 passes through the list, and on each pass places the next largest value in its proper place. In essence, each item "bubbles" up to the location where it belongs.

Time Complexity: O(n^2)

Space Complexity: O(1) (Sorts within passed in array)

```
function bubbleSort(array) {
  for (var i = 1; i < array.length; i += 1) {
    for (var j = 0; j < array.length; j += 1) {
      // if current element is less than next
      if (array[j] > array[j+1]) {
        // swap
        var temp = array[j];
        array[j] = array[j+1];
        array[j+1] = temp;
      }
    }
  }
  return array;
}
```

### Selection Sort

Iterate over a passed in array and grow a sorted array behind the current element.

Implementation: For each position, find the smallest element in the unsorted subarray starting at that position,
and swap elements so that the smallest element is at the beginning of the unsorted subarray.

Example:
```
[1,2,3|9,5,7,4]
 sorted|unsorted
```
1. Smallest element in the unsorted subarray is 4
2. Swap with element at the beginning of the unsorted subarray
3. Sorted position has now grown
```
[1,2,3,4|5,7,9]
  sorted|unsorted
```

```
function selectionSort(array, comparator) {
  comparator = comparator || defaultComparator;
  
  array.forEach(function selectionInnerSort(element, index) {
    // for each position, find index of minimum value in subarray starting that that position
    var minValue = element;
    var minIndex = index;

    // traverse a subarray, by increasing the index pointer for each iteration
    // starting further and further up the list
    for (var i = index; i < array.length; i += 1) {
      if (comparator(array[i], minValue) < 0) {
        minValue = array[i];
        minIndex = i;
      }
    }

    array = swap(array, index, minIndex);
  });
  return array;
}

function swap(arr, i1, i2) {
  var temp = arr[i1];
  arr[i1] = arr[i2];
  arr[i2] = temp;
  return arr;
}

function defaultComparator(a, b) {
  if (a < b) {
    return -1; // a comes first
  } else if (a > b) {
    return 1; // b comes first
  }
  return 0;
}
```
### Insertion Sort

Iterate over array and grow a sorted array behind the current element.

For each position, compare value of element with previous elements and swap positions if previous
element is larger.

```
[3,4,5|1,2,6]
sorted| unsorted
swaps:
[3,4,1,5|2,6]
[3,1,4,5|2,6]
[1,3,4,5|2,6]
now repeat for the next unsorted element
```

```
// Array -> Array
// sort the passed in array using the insertion sort algorithm
function insertionSort(array, comparator) {
    var index;
    comparator = comparator || defaultComparator;

    // start at index 1 as sublist of array[0] is already sorted
    for (index = 1; index < array.length; index += 1) {
        var value = array[index];
        var compareIndex = index - 1;
        // swap with left element while < value
        while (compareIndex > -1 && comparator(array[compareIndex], value) > 0) {
            array = swap(array, compareIndex, index);
            index = compareIndex;
            compareIndex -= 1;
        }
    }
    return array;
}

// Number Number -> Number
// Indicate which of the passed in numbers is larger
// 1: a is larger, 0: they are equal, -1: b is larger

function defaultComparator(a, b) {
    if (a < b) {
        return -1; // a comes first
    } else if (a > b) {
        return 1; // b comes first
    } else {
        return 0;
    }
}

// Array Number Number -> Array
// Swap the values at index i1 and i2

function swap(arr, i1, i2) {
    var temp = arr[i1];
    arr[i1] = arr[i2];
    arr[i2] = temp;
    return arr;
}
```
### Merge Sort

Merge sort employs a divide and conquer strategy - merge two sorted subarrays into one sorted array.

#### Recursive Top Down Approach
Recursively break down array into two subarrays and sort them. Subarrays are broken down until they have
only 1 element.

#### Iterative Bottom Up Approach
Split array into sublists of size 1, merge adjacent sublists into sorted sublists, repeat until no more sublists.


```
// Array -> Array
// Sort the passed in array using the Merge Sort algorithm


// Array -> Array
// Sort the passed in array using the Merge Sort algorithm

// console.log(mergeSort([3,4,7,1,6,2])); // [1,2,3,4,6,7]

function mergeSort(array) {
  // base case
  if (array.length <= 1) {
    return array;
  }

  // recursive call
  var leftArray = array.slice(0, array.length/2);
  var rightArray = array.slice(array.length/2);
  var sortedLeft = mergeSort(leftArray);
  var sortedRight = mergeSort(rightArray);

  // work
  return merge(sortedLeft, sortedRight);
}

// Sorted Array Sorted Array -> Array
// Combine and sort the two arrays by the smallest value

 //console.log(merge([1,2,5], [4,7,9]));

function merge(left, right) {
  var result = [], iLeft = 0, iRight = 0;

  while (result.length < (left.length + right.length)) {
    if (iLeft === left.length) {
      result = result.concat(right.slice(iRight));
    }
    else if (iRight === right.length) {
      result = result.concat(left.slice(iLeft));
    } else if (left[iLeft] <= right[iRight]) {
      result.push(left[iLeft]);
      iLeft += 1;
    } else {   
      result.push(right[iRight]);
      iRight += 1;
    }
  }
  return result;
}
```

### Quick Sort

## Searching Algorithms

### Binary Search Array