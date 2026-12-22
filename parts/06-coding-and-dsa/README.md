# Senior Python Developer Interview Guide

## Part 6 --- Python Coding & Data Structures and Algorithms (Questions 71--90)

This guide covers 20 frequently asked coding problems for senior Python
and product-based company interviews. Each solution includes the
reasoning, Python implementation, complexity analysis, and important
edge cases.

> **Interview approach:** Before coding, clarify input constraints,
> duplicates, empty inputs, whether the input is sorted, whether
> mutation is allowed, and what should happen when no answer exists.
> State the expected time and space complexity, then test normal and
> boundary cases.

------------------------------------------------------------------------

## 71. Reverse a string

**Concept:** Strings, slicing, two pointers

### Approach 1: Python slicing

Python strings are immutable. Slicing creates a new string in reverse
order.

``` python
def reverse_string(text: str) -> str:
    return text[::-1]


print(reverse_string("python"))  # nohtyp
```

**Complexity:** O(n) time and O(n) additional space for the resulting
string.

### Approach 2: Two pointers

Convert to a list because strings cannot be modified in place, swap
characters, then join.

``` python
def reverse_string_two_pointers(text: str) -> str:
    chars = list(text)
    left, right = 0, len(chars) - 1

    while left < right:
        chars[left], chars[right] = chars[right], chars[left]
        left += 1
        right -= 1

    return "".join(chars)


print(reverse_string_two_pointers("interview"))  # weivretni
```

**Complexity:** O(n) time and O(n) space for the character list. The
swaps themselves use O(1) extra space.

**Interview discussion:** Clarify whether "reverse" means Unicode code
points or user-perceived grapheme clusters. Python slicing reverses code
points, which can separate some combined emoji or accented characters.

------------------------------------------------------------------------

## 72. Check whether a string is a palindrome

**Concept:** Two pointers

A palindrome reads the same forward and backward. First clarify whether
case, spaces, and punctuation should be ignored.

``` python
def is_palindrome(text: str) -> bool:
    normalized = "".join(
        char.casefold()
        for char in text
        if char.isalnum()
    )

    left, right = 0, len(normalized) - 1

    while left < right:
        if normalized[left] != normalized[right]:
            return False
        left += 1
        right -= 1

    return True


print(is_palindrome("A man, a plan, a canal: Panama"))  # True
print(is_palindrome("Python"))  # False
```

**Complexity:** O(n) time and O(n) space for normalization. If the input
is already normalized, the two-pointer scan uses O(1) extra space.

**Alternative:** Compare `normalized == normalized[::-1]`. This is
concise but creates a reversed copy.

**Edge cases:** Empty string and a one-character string are palindromes
under the usual definition.

------------------------------------------------------------------------

## 73. Find duplicate elements in an array

**Concept:** Set / HashMap

A set allows constant-average-time membership checks. Add each value to
`seen`; if it is already present, it is a duplicate.

``` python
from collections.abc import Iterable
from typing import TypeVar

T = TypeVar("T")


def find_duplicates(values: Iterable[T]) -> list[T]:
    seen = set()
    duplicates = set()
    result = []

    for value in values:
        if value in seen and value not in duplicates:
            result.append(value)
            duplicates.add(value)
        else:
            seen.add(value)

    return result


print(find_duplicates([1, 2, 3, 2, 4, 1, 2]))  # [2, 1]
```

**Complexity:** O(n) expected time and O(n) space.

The result contains each duplicated value once, in the order it first
becomes a duplicate.

**Alternative using `Counter`:**

``` python
from collections import Counter

def find_duplicates_counter(values: list[int]) -> list[int]:
    counts = Counter(values)
    return [value for value, count in counts.items() if count > 1]
```

**Interview discussion:** Set and dictionary keys must be hashable. For
unhashable elements such as dictionaries, define a canonical key or use
a different comparison strategy.

------------------------------------------------------------------------

## 74. Find the second-largest number

**Concept:** Array traversal, maintaining two candidates

Clarify whether "second-largest" means the second distinct value. The
implementation below returns the second **distinct** largest value.

``` python
def second_largest(numbers: list[int]) -> int:
    largest = second = None

    for number in numbers:
        if largest is None or number > largest:
            second = largest
            largest = number
        elif number != largest and (second is None or number > second):
            second = number

    if second is None:
        raise ValueError("At least two distinct values are required")

    return second


print(second_largest([10, 5, 8, 10, 7]))  # 8
```

**Complexity:** O(n) time and O(1) extra space.

**Why not sort?** Sorting takes O(n log n) time. A single pass is more
efficient when only the second-largest value is needed.

**Edge cases:** Empty input, one element, and all-equal values do not
have a second distinct largest value.

------------------------------------------------------------------------

## 75. Find the missing number in an array

**Concept:** Mathematics, arithmetic series

Suppose an array contains distinct integers from 0 through n, with
exactly one number missing. The expected sum is `n * (n + 1) // 2`.

``` python
def missing_number(numbers: list[int]) -> int:
    n = len(numbers)
    expected_sum = n * (n + 1) // 2
    return expected_sum - sum(numbers)


print(missing_number([3, 0, 1]))  # 2
```

**Complexity:** O(n) time and O(1) auxiliary space (excluding the
input).

### XOR approach

XOR has the properties `x ^ x == 0` and `x ^ 0 == x`.

``` python
def missing_number_xor(numbers: list[int]) -> int:
    missing = len(numbers)

    for index, value in enumerate(numbers):
        missing ^= index ^ value

    return missing


print(missing_number_xor([0, 1, 3]))  # 2
```

**Complexity:** O(n) time and O(1) space.

**Important assumption:** Values must be distinct and drawn from the
range 0..n. If the range starts at 1, or multiple values can be missing,
adapt the method.

------------------------------------------------------------------------

## 76. Find two numbers whose sum equals a target

**Concept:** HashMap / Two Sum

For each number, calculate the complement required to reach the target.
If that complement has already been seen, return the pair of indices.

``` python
def two_sum(numbers: list[int], target: int) -> tuple[int, int] | None:
    seen = {}

    for index, number in enumerate(numbers):
        complement = target - number

        if complement in seen:
            return seen[complement], index

        seen[number] = index

    return None


print(two_sum([2, 7, 11, 15], 9))  # (0, 1)
```

**Complexity:** O(n) expected time and O(n) space.

**Why check before inserting?** This prevents using the same array
element twice, including when the target is twice the current value.

### If the array is sorted

Use two pointers for O(n) time and O(1) extra space:

``` python
def two_sum_sorted(numbers: list[int], target: int) -> tuple[int, int] | None:
    left, right = 0, len(numbers) - 1

    while left < right:
        total = numbers[left] + numbers[right]

        if total == target:
            return left, right
        if total < target:
            left += 1
        else:
            right -= 1

    return None
```

------------------------------------------------------------------------

## 77. Find the frequency of each character

**Concept:** Dictionary / HashMap

``` python
from collections import Counter

def character_frequency(text: str) -> dict[str, int]:
    return dict(Counter(text))


print(character_frequency("banana"))
# {'b': 1, 'a': 3, 'n': 2}
```

Manual implementation:

``` python
def character_frequency_manual(text: str) -> dict[str, int]:
    frequency = {}

    for char in text:
        frequency[char] = frequency.get(char, 0) + 1

    return frequency
```

**Complexity:** O(n) expected time and O(k) space, where k is the number
of distinct characters.

**Common variations:**

``` python
# Ignore case and whitespace
def normalized_frequency(text: str) -> dict[str, int]:
    return dict(Counter(char for char in text.casefold() if not char.isspace()))
```

Clarify whether spaces, punctuation, and case should count.

------------------------------------------------------------------------

## 78. Group anagrams

**Concept:** HashMap, canonical keys

Two words are anagrams if they contain the same characters with the same
frequencies. A sorted-character tuple is a convenient dictionary key.

``` python
from collections import defaultdict

def group_anagrams(words: list[str]) -> list[list[str]]:
    groups = defaultdict(list)

    for word in words:
        key = tuple(sorted(word))
        groups[key].append(word)

    return list(groups.values())


print(group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"]))
# Example: [['eat', 'tea', 'ate'], ['tan', 'nat'], ['bat']]
```

**Complexity:** O(m \* k log k) time, where m is the number of words and
k is the maximum word length. Space is O(m \* k) for the grouped output
and keys.

### Frequency-count key

For lowercase English letters, a 26-element tuple avoids sorting each
word.

``` python
def group_anagrams_lowercase(words: list[str]) -> list[list[str]]:
    groups = defaultdict(list)

    for word in words:
        counts = [0] * 26
        for char in word:
            if not ("a" <= char <= "z"):
                raise ValueError("Only lowercase a-z characters are supported")
            counts[ord(char) - ord("a")] += 1

        groups[tuple(counts)].append(word)

    return list(groups.values())
```

**Complexity:** O(m \* k) time and O(m \* k) space for this fixed
alphabet.

------------------------------------------------------------------------

## 79. Find the longest substring without repeating characters

**Concept:** Sliding window, HashMap

Maintain a window containing unique characters. When a repeated
character appears, move the left boundary beyond its previous
occurrence, but never move the boundary backward.

``` python
def longest_unique_substring(text: str) -> int:
    last_seen = {}
    left = 0
    longest = 0

    for right, char in enumerate(text):
        if char in last_seen and last_seen[char] >= left:
            left = last_seen[char] + 1

        last_seen[char] = right
        longest = max(longest, right - left + 1)

    return longest


print(longest_unique_substring("abcabcbb"))  # 3
print(longest_unique_substring("bbbbb"))     # 1
print(longest_unique_substring("pwwkew"))    # 3
```

**Complexity:** O(n) expected time and O(min(n, alphabet size)) space.

**Walk-through for `abcabcbb`:** The window grows to `abc`. When the
next `a` is seen, the left boundary moves just after the earlier `a`.
The algorithm repeats this process while tracking the maximum window
length.

**Common bug:** Setting `left = last_seen[char] + 1` unconditionally can
move `left` backward. The `last_seen[char] >= left` check prevents that.

------------------------------------------------------------------------

## 80. Merge two sorted arrays

**Concept:** Two pointers

Given two arrays sorted in ascending order, compare their current
elements and append the smaller one.

``` python
def merge_sorted_arrays(first: list[int], second: list[int]) -> list[int]:
    i = j = 0
    merged = []

    while i < len(first) and j < len(second):
        if first[i] <= second[j]:
            merged.append(first[i])
            i += 1
        else:
            merged.append(second[j])
            j += 1

    merged.extend(first[i:])
    merged.extend(second[j:])
    return merged


print(merge_sorted_arrays([1, 3, 5], [2, 4, 6]))
# [1, 2, 3, 4, 5, 6]
```

**Complexity:** O(n + m) time and O(n + m) output space.

**Why `<=`?** It handles equal values while preserving the relative
order of equal elements from the first input before the second
(stability).

**Follow-up:** If the first array has enough trailing capacity, merge
from the end in place to avoid allocating another output array.

------------------------------------------------------------------------

## 81. Find the maximum subarray sum

**Concept:** Kadane's algorithm

A subarray is contiguous. At each position, either start a new subarray
at the current number or extend the previous best-ending subarray.

``` python
def max_subarray_sum(numbers: list[int]) -> int:
    if not numbers:
        raise ValueError("Input must not be empty")

    current_sum = best_sum = numbers[0]

    for number in numbers[1:]:
        current_sum = max(number, current_sum + number)
        best_sum = max(best_sum, current_sum)

    return best_sum


print(max_subarray_sum([-2, 1, -3, 4, -1, 2, 1, -5, 4]))  # 6
```

The maximum subarray is `[4, -1, 2, 1]`, with sum 6.

**Complexity:** O(n) time and O(1) extra space.

**Important:** Initializing both sums to zero is incorrect when all
numbers are negative if the problem requires a non-empty subarray.

### Return the actual subarray as well

``` python
def max_subarray(numbers: list[int]) -> tuple[int, list[int]]:
    if not numbers:
        raise ValueError("Input must not be empty")

    current_sum = best_sum = numbers[0]
    current_start = best_start = best_end = 0

    for i in range(1, len(numbers)):
        if numbers[i] > current_sum + numbers[i]:
            current_sum = numbers[i]
            current_start = i
        else:
            current_sum += numbers[i]

        if current_sum > best_sum:
            best_sum = current_sum
            best_start = current_start
            best_end = i

    return best_sum, numbers[best_start:best_end + 1]
```

------------------------------------------------------------------------

## 82. Implement binary search

**Concept:** Searching, divide and conquer

Binary search works on a sorted collection. Each comparison eliminates
half of the remaining search interval.

``` python
def binary_search(numbers: list[int], target: int) -> int:
    left, right = 0, len(numbers) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if numbers[mid] == target:
            return mid
        if numbers[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


print(binary_search([1, 3, 5, 7, 9], 7))  # 3
print(binary_search([1, 3, 5, 7, 9], 4))  # -1
```

**Complexity:** O(log n) time and O(1) space.

### Find the first occurrence of a duplicate target

``` python
def first_occurrence(numbers: list[int], target: int) -> int:
    left, right = 0, len(numbers) - 1
    answer = -1

    while left <= right:
        mid = left + (right - left) // 2

        if numbers[mid] >= target:
            if numbers[mid] == target:
                answer = mid
            right = mid - 1
        else:
            left = mid + 1

    return answer


print(first_occurrence([1, 2, 2, 2, 3, 4], 2))  # 1
```

**Interview discussion:** Binary search requires sorted data or a
monotonic condition. For large datasets, consider the cost of sorting
first; sorting plus one search is O(n log n), not O(log n) overall.

------------------------------------------------------------------------

## 83. Implement a stack using a Python list

**Concept:** LIFO (Last In, First Out)

A stack supports push, pop, and peek. Python list `append` and `pop` at
the end are amortized O(1).

``` python
class Stack:
    def __init__(self) -> None:
        self._items = []

    def push(self, value) -> None:
        self._items.append(value)

    def pop(self):
        if self.is_empty():
            raise IndexError("Pop from empty stack")
        return self._items.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("Peek from empty stack")
        return self._items[-1]

    def is_empty(self) -> bool:
        return len(self._items) == 0

    def __len__(self) -> int:
        return len(self._items)


stack = Stack()
stack.push(10)
stack.push(20)
print(stack.peek())  # 20
print(stack.pop())   # 20
print(len(stack))    # 1
```

**Complexity:** Push O(1) amortized, pop O(1), peek O(1), and is_empty
O(1). Space is O(n).

**Use cases:** Function call stacks, undo/redo, expression evaluation,
depth-first search, and bracket matching.

**Production note:** A normal Python list is not a thread-safe
coordination primitive. Use appropriate synchronization if multiple
threads share a stack.

------------------------------------------------------------------------

## 84. Implement a queue

**Concept:** FIFO (First In, First Out)

Do not use `list.pop(0)` for a high-volume queue: removing the first
list element shifts the remaining elements and costs O(n). Use
`collections.deque`.

``` python
from collections import deque

class Queue:
    def __init__(self) -> None:
        self._items = deque()

    def enqueue(self, value) -> None:
        self._items.append(value)

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Dequeue from empty queue")
        return self._items.popleft()

    def front(self):
        if self.is_empty():
            raise IndexError("Front of empty queue")
        return self._items[0]

    def is_empty(self) -> bool:
        return not self._items

    def __len__(self) -> int:
        return len(self._items)


queue = Queue()
queue.enqueue("task-1")
queue.enqueue("task-2")
print(queue.dequeue())  # task-1
print(queue.front())    # task-2
```

**Complexity:** Enqueue O(1), dequeue O(1), front O(1), and space O(n).

**Use cases:** Background job processing, breadth-first search, request
buffering, and producer-consumer workflows.

**Concurrency note:** For inter-thread producer-consumer coordination,
Python's `queue.Queue` provides locking and blocking behavior. `deque`
alone does not provide the full coordination contract.

------------------------------------------------------------------------

## 85. Reverse a linked list

**Concept:** Linked list, pointer manipulation

Reverse each `next` pointer iteratively. Keep track of the previous node
so the current node can point backward.

``` python
class ListNode:
    def __init__(self, value: int, next_node=None):
        self.value = value
        self.next = next_node


def reverse_linked_list(head: ListNode | None) -> ListNode | None:
    previous = None
    current = head

    while current is not None:
        next_node = current.next
        current.next = previous
        previous = current
        current = next_node

    return previous


def to_list(head: ListNode | None) -> list[int]:
    result = []
    while head is not None:
        result.append(head.value)
        head = head.next
    return result


head = ListNode(1, ListNode(2, ListNode(3)))
reversed_head = reverse_linked_list(head)
print(to_list(reversed_head))  # [3, 2, 1]
```

**Complexity:** O(n) time and O(1) auxiliary space.

### Recursive version

``` python
def reverse_linked_list_recursive(head: ListNode | None) -> ListNode | None:
    if head is None or head.next is None:
        return head

    new_head = reverse_linked_list_recursive(head.next)
    head.next.next = head
    head.next = None
    return new_head
```

Recursive version uses O(n) call-stack space and can hit Python's
recursion limit for long lists. The iterative version is generally safer
in production.

------------------------------------------------------------------------

## 86. Detect a cycle in a linked list

**Concept:** Floyd's cycle detection, slow and fast pointers

Move `slow` one node at a time and `fast` two nodes at a time. If a
cycle exists, the pointers eventually meet. If `fast` reaches `None`,
there is no cycle.

``` python
def has_cycle(head: ListNode | None) -> bool:
    slow = fast = head

    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next

        if slow is fast:
            return True

    return False


a = ListNode(1)
b = ListNode(2)
c = ListNode(3)
a.next = b
b.next = c
c.next = b  # Creates a cycle

print(has_cycle(a))  # True
```

**Complexity:** O(n) time and O(1) space.

### Find the node where the cycle begins

After the pointers meet, reset one pointer to the head. Move both one
step at a time; their next meeting point is the cycle entry.

``` python
def cycle_start(head: ListNode | None) -> ListNode | None:
    slow = fast = head

    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next

        if slow is fast:
            pointer = head
            while pointer is not slow:
                pointer = pointer.next
                slow = slow.next
            return pointer

    return None
```

**Interview discussion:** Use object identity (`is`) to compare nodes,
not their stored values. Two different nodes may contain equal values.

------------------------------------------------------------------------

## 87. Validate parentheses

**Concept:** Stack

A closing bracket must match the most recent unmatched opening bracket.
This is naturally handled by a stack.

``` python
def is_valid_parentheses(text: str) -> bool:
    matching = {
        ")": "(",
        "]": "[",
        "}": "{",
    }
    stack = []

    for char in text:
        if char in "([{":
            stack.append(char)
        elif char in matching:
            if not stack or stack.pop() != matching[char]:
                return False
        else:
            # This version accepts only bracket characters.
            return False

    return not stack


print(is_valid_parentheses("({[]})"))  # True
print(is_valid_parentheses("([)]"))    # False
print(is_valid_parentheses("((("))     # False
```

**Complexity:** O(n) time and O(n) worst-case space.

**Clarify input:** If the input can contain ordinary text such as
`if (x[0])`, ignore non-bracket characters rather than returning
`False`. That variation only needs to remove the final `else` branch.

**Why stack?** Nested structures require last-in, first-out matching.

------------------------------------------------------------------------

## 88. Find the kth largest element

**Concept:** Heap

A min-heap of size k stores the k largest values seen so far. Its root
is the kth largest value.

``` python
import heapq

def kth_largest(numbers: list[int], k: int) -> int:
    if not 1 <= k <= len(numbers):
        raise ValueError("k must be between 1 and the array length")

    min_heap = []

    for number in numbers:
        heapq.heappush(min_heap, number)

        if len(min_heap) > k:
            heapq.heappop(min_heap)

    return min_heap[0]


print(kth_largest([3, 2, 1, 5, 6, 4], 2))  # 5
```

**Complexity:** O(n log k) time and O(k) space.

**Important clarification:** This implementation counts duplicates. For
`[3, 2, 3, 1, 5, 6, 4]`, the second-largest element counting duplicates
is 5. If the question asks for the kth largest **distinct** value,
deduplicate first or maintain a set alongside the heap.

### Alternative: Sorting

``` python
def kth_largest_sorting(numbers: list[int], k: int) -> int:
    if not 1 <= k <= len(numbers):
        raise ValueError("Invalid k")
    return sorted(numbers, reverse=True)[k - 1]
```

Sorting costs O(n log n) time and O(n) additional space. It is simple
and can be appropriate when the full ordering is also needed.

------------------------------------------------------------------------

## 89. Find the height of a binary tree

**Concept:** Binary tree, recursion, DFS

This solution defines height as the number of nodes on the longest
root-to-leaf path. Therefore, an empty tree has height 0 and a leaf has
height 1. Some interviewers define height by edges instead; under that
convention, an empty tree is often -1 and a leaf is 0.

``` python
class TreeNode:
    def __init__(self, value: int, left=None, right=None):
        self.value = value
        self.left = left
        self.right = right


def tree_height(root: TreeNode | None) -> int:
    if root is None:
        return 0

    left_height = tree_height(root.left)
    right_height = tree_height(root.right)

    return 1 + max(left_height, right_height)


root = TreeNode(
    1,
    TreeNode(2, TreeNode(4), TreeNode(5)),
    TreeNode(3),
)

print(tree_height(root))  # 3
```

**Complexity:** O(n) time because each node is visited once. Recursive
call-stack space is O(h), where h is the tree height; in a skewed tree
this can be O(n).

### Iterative BFS alternative

``` python
from collections import deque

def tree_height_bfs(root: TreeNode | None) -> int:
    if root is None:
        return 0

    queue = deque([root])
    height = 0

    while queue:
        level_size = len(queue)

        for _ in range(level_size):
            node = queue.popleft()
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        height += 1

    return height
```

**Complexity:** O(n) time and O(w) space, where w is the maximum tree
width.

------------------------------------------------------------------------

## 90. Implement an LRU cache

**Concept:** HashMap + Doubly linked list

An LRU (Least Recently Used) cache evicts the item that has not been
accessed for the longest time. The required operations are typically
O(1):

-   `get(key)`: return the value and mark the key as recently used.
-   `put(key, value)`: insert/update and evict the least recently used
    entry when capacity is exceeded.

A dictionary provides O(1) average lookup. A doubly linked list
maintains usage order and allows O(1) removal and movement of a known
node.

``` pythonclass DoublyLinkedNode:
    def __init__(self, key=None, value=None):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None


class LRUCache:
    def __init__(self, capacity: int):
        if capacity < 0:
            raise ValueError("Capacity cannot be negative")

        self.capacity = capacity
        self.nodes = {}

        # Dummy nodes simplify insertion and removal.
        self.left = DoublyLinkedNode()   # Least recently used side
        self.right = DoublyLinkedNode()  # Most recently used side
        self.left.next = self.right
        self.right.prev = self.left

    def _remove(self, node: DoublyLinkedNode) -> None:
        previous_node = node.prev
        next_node = node.next
        previous_node.next = next_node
        next_node.prev = previous_node

    def _insert_at_most_recent(self, node: DoublyLinkedNode) -> None:
        previous_node = self.right.prev
        previous_node.next = node
        node.prev = previous_node
        node.next = self.right
        self.right.prev = node

    def get(self, key: int) -> int:
        node = self.nodes.get(key)

        if node is None:
            return -1

        self._remove(node)
        self._insert_at_most_recent(node)
        return node.value

    def put(self, key: int, value: int) -> None:
        if self.capacity == 0:
            return

        if key in self.nodes:
            node = self.nodes[key]
            node.value = value
            self._remove(node)
            self._insert_at_most_recent(node)
            return

        node = DoublyLinkedNode(key, value)
        self.nodes[key] = node
        self._insert_at_most_recent(node)

        if len(self.nodes) > self.capacity:
            least_recent = self.left.next
            self._remove(least_recent)
            del self.nodes[least_recent.key]


cache = LRUCache(2)
cache.put(1, 10)
cache.put(2, 20)
print(cache.get(1))  # 10; key 1 becomes most recently used
cache.put(3, 30)     # Evicts key 2
print(cache.get(2))  # -1
cache.put(4, 40)     # Evicts key 1
print(cache.get(1))  # -1
print(cache.get(3))  # 30
print(cache.get(4))  # 40
```

**Complexity:** `get` and `put` are O(1) average time. Space is
O(capacity).

### Why a doubly linked list?

A singly linked list cannot remove an arbitrary known node in O(1)
without first finding its predecessor. A doubly linked list stores both
`prev` and `next`, so a node can be detached in constant time.

### Python standard-library alternative

For application code, `collections.OrderedDict` can provide a concise
LRU implementation:

``` python
from collections import OrderedDict

class SimpleLRUCache:
    def __init__(self, capacity: int):
        if capacity < 0:
            raise ValueError("Capacity cannot be negative")
        self.capacity = capacity
        self.data = OrderedDict()

    def get(self, key):
        if key not in self.data:
            return -1
        self.data.move_to_end(key)
        return self.data[key]

    def put(self, key, value):
        if self.capacity == 0:
            return

        if key in self.data:
            self.data.move_to_end(key)

        self.data[key] = value

        if len(self.data) > self.capacity:
            self.data.popitem(last=False)
```

**Production considerations:** Decide whether cache access must be
thread-safe; define TTL/expiration separately from LRU eviction;
consider memory limits, cache stampedes, observability
(hit/miss/eviction rates), and whether a distributed cache such as Redis
is more appropriate. An in-process LRU cache is not shared across
application workers.

------------------------------------------------------------------------

# Complexity quick reference

    \# Problem                        Typical time                          Extra space
  ---- -------------------------- ---------------- ------------------------------------
    71 Reverse string                         O(n)                                 O(n)
    72 Palindrome check                       O(n)   O(n) with normalization; O(1) scan
    73 Find duplicates               O(n) expected                                 O(n)
    74 Second-largest distinct                O(n)                                 O(1)
    75 Missing number                         O(n)                                 O(1)
    76 Two Sum                       O(n) expected                                 O(n)
    77 Character frequency           O(n) expected                                 O(k)
    78 Group anagrams                 O(m·k log k)                               O(m·k)
    79 Longest unique substring      O(n) expected                                 O(k)
    80 Merge sorted arrays                O(n + m)                      O(n + m) output
    81 Maximum subarray sum                   O(n)                                 O(1)
    82 Binary search                      O(log n)                                 O(1)
    83 Stack operations             O(1) amortized                                 O(n)
    84 Queue operations                       O(1)                                 O(n)
    85 Reverse linked list                    O(n)                       O(1) iterative
    86 Detect linked-list cycle               O(n)                                 O(1)
    87 Valid parentheses                      O(n)                                 O(n)
    88 Kth largest using heap           O(n log k)                                 O(k)
    89 Tree height                            O(n)                       O(h) recursive
    90 LRU cache get/put              O(1) average                          O(capacity)

Here, n and m are input lengths, k is a relevant key/heap/alphabet size,
and h is tree height.

------------------------------------------------------------------------

# Senior-level interview discussion points

1.  **Clarify requirements before coding.** Ask about empty inputs,
    duplicates, sorting, mutation, case sensitivity, and whether the
    answer should be distinct.
2.  **Explain the invariant.** For sliding window, explain what the
    current window guarantees. For a heap, explain what the heap
    contains after each iteration.
3.  **Discuss trade-offs.** Compare sorting with a one-pass solution, a
    hash map with two pointers, and recursion with iteration.
4.  **Test edge cases.** Empty input, one element, all equal values,
    negative values, duplicate values, already sorted/reversed input,
    and invalid k are common tests.
5.  **Know Python complexity details.** Dictionary and set lookup are
    O(1) on average, not guaranteed worst-case. List append is amortized
    O(1); inserting/removing at the front is O(n).
6.  **Write maintainable code.** Use descriptive names, type hints where
    useful, clear error behavior, and small helper methods.
7.  **Consider production constraints.** Thread safety, memory usage,
    input size, latency, observability, and failure behavior matter
    beyond passing sample tests.

## Suggested practice order

-   **First:** 71--77 --- arrays, strings, sets, dictionaries, and basic
    complexity.
-   **Second:** 78--82 --- hashing, sliding window, two pointers,
    Kadane's algorithm, and binary search.
-   **Third:** 83--87 --- stacks, queues, linked lists, cycle detection,
    and bracket validation.
-   **Fourth:** 88--90 --- heaps, trees, and the LRU cache design.

For a senior interview, practise explaining the brute-force solution
first, then optimize it and justify the complexity. Be ready to dry-run
your code on a small example and explain the edge cases.