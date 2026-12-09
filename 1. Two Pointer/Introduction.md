```
1. Two Pointers is an algorithmic technique in which we use two variables (pointers) to traverse 
a data structure, usually an array or string.

reduce (O(n^2)) solutions to (O(n)).
```

```
2. Types of Two Pointers

```

```
Pattern 1: Opposite Direction (Converging Pointers)
- One pointer starts at the beginning.
- Another pointer starts at the end.
- Both pointers move towards each other.
- They stop when they meet or cross.

When to use:
- Array is sorted.
- Finding pairs with a target sum.
- Checking palindromes.
- Reversing an array.
- Finding pairs satisfying certain conditions.
```

```

Pattern 2: Same Direction (Fast and Slow Pointers)
-Both pointers start from the beginning 
-but move at different speeds or for different purposes.

When to use:
- Removing duplicates from sorted arrays.
- Moving zeroes to the end.
- Removing a particular element.
- Finding elements that satisfy certain conditions.
```

```

Pattern 3: Two Pointers for Merging
Here, each pointer tracks the current position in a different array.

When to use:
- Merging two sorted arrays.
- Finding common elements in two sorted arrays.
- Intersection of arrays.
- Comparing two sorted sequences.

Complexity: (O(n+m)).

```

```

Pattern 4: Fast and Slow Pointers in Linked Lists
This is a special application of the same-direction pattern.
- Slow pointer moves one step at a time.
- Fast pointer moves two steps at a time.

When to use:
- Detecting a cycle in a linked list.
- Finding the middle node.
- Finding the starting point of a cycle.
- Finding the nth node from the end (with a fixed gap between pointers).

```

```
General Templates
These templates are worth remembering.

A. Opposite Direction
int left = 0;
int right = arr.length - 1;
while (left < right) {
    // Process arr[left] and arr[right]
    if (condition) {
        left++;
    }
    else {
        right--;
    }
}


B. Same Direction
int slow = 0;
for (int fast = 0; fast < arr.length; fast++) {
    if (condition) {
        // Update slow pointer
        slow++;
    }
}


C. Merging Two Arrays
int i = 0;
int j = 0;
while (i < a.length && j < b.length) {
    if (a[i] < b[j]) {
        i++;
    } else {
        j++;
    }
}
```

```

Important Interview Tips
4. Be careful about left < right versus left <= right.
5. Check array boundaries to avoid ArrayIndexOutOfBoundsException.
```
