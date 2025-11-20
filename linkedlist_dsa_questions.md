# Classic LinkedList Problems in Java (DSA)

## Table of Contents
1. [Basic LinkedList Implementation](#basic-linkedlist-implementation)
2. [Traversal Operations](#traversal-operations)
3. [Insertion Operations](#insertion-operations)
4. [Deletion Operations](#deletion-operations)
5. [Search Operations](#search-operations)
6. [Common Interview Questions](#common-interview-questions)
7. [Advanced Problems](#advanced-problems)

## Basic LinkedList Implementation

### Singly LinkedList Implementation

```java
class Node {
    int data;
    Node next;
    
    public Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class SinglyLinkedList {
    Node head;
    
    // Constructor
    public SinglyLinkedList() {
        this.head = null;
    }
    
    // Basic operations will be added below
}
```

### Doubly LinkedList Implementation

```java
class DoublyNode {
    int data;
    DoublyNode prev;
    DoublyNode next;
    
    public DoublyNode(int data) {
        this.data = data;
        this.prev = null;
        this.next = null;
    }
}

class DoublyLinkedList {
    DoublyNode head;
    DoublyNode tail;
    
    // Constructor
    public DoublyLinkedList() {
        this.head = null;
        this.tail = null;
    }
    
    // Basic operations will be added below
}
```

## Traversal Operations

### Print LinkedList

```java
public void printList() {
    Node current = head;
    System.out.print("LinkedList: ");
    
    while (current != null) {
        System.out.print(current.data + " -> ");
        current = current.next;
    }
    
    System.out.println("NULL");
}
```

### Get Length of LinkedList

```java
public int length() {
    int count = 0;
    Node current = head;
    
    while (current != null) {
        count++;
        current = current.next;
    }
    
    return count;
}
```

### Recursive Traversal

```java
public void printRecursive(Node node) {
    if (node == null) {
        System.out.println("NULL");
        return;
    }
    
    System.out.print(node.data + " -> ");
    printRecursive(node.next);
}

// Usage: printRecursive(head);
```

## Insertion Operations

### Insert at Beginning

```java
public void insertAtBeginning(int data) {
    Node newNode = new Node(data);
    
    if (head == null) {
        head = newNode;
        return;
    }
    
    newNode.next = head;
    head = newNode;
}
```

### Insert at End

```java
public void insertAtEnd(int data) {
    Node newNode = new Node(data);
    
    if (head == null) {
        head = newNode;
        return;
    }
    
    Node current = head;
    while (current.next != null) {
        current = current.next;
    }
    
    current.next = newNode;
}
```

### Insert at Specific Position

```java
public void insertAtPosition(int data, int position) {
    if (position < 0) {
        System.out.println("Invalid position");
        return;
    }
    
    // Insert at beginning if position is 0
    if (position == 0) {
        insertAtBeginning(data);
        return;
    }
    
    Node newNode = new Node(data);
    Node current = head;
    int currentPosition = 0;
    
    // Find the position to insert
    while (current != null && currentPosition < position - 1) {
        current = current.next;
        currentPosition++;
    }
    
    // If position is beyond list length
    if (current == null) {
        System.out.println("Position out of bounds");
        return;
    }
    
    // Insert the node
    newNode.next = current.next;
    current.next = newNode;
}
```

## Deletion Operations

### Delete First Node

```java
public void deleteFirst() {
    if (head == null) {
        System.out.println("List is empty");
        return;
    }
    
    head = head.next;
}
```

### Delete Last Node

```java
public void deleteLast() {
    if (head == null) {
        System.out.println("List is empty");
        return;
    }
    
    // If only one node exists
    if (head.next == null) {
        head = null;
        return;
    }
    
    Node current = head;
    while (current.next.next != null) {
        current = current.next;
    }
    
    current.next = null;
}
```

### Delete Node at Specific Position

```java
public void deleteAtPosition(int position) {
    if (head == null) {
        System.out.println("List is empty");
        return;
    }
    
    if (position < 0) {
        System.out.println("Invalid position");
        return;
    }
    
    // Delete first node
    if (position == 0) {
        head = head.next;
        return;
    }
    
    Node current = head;
    int currentPosition = 0;
    
    // Find the position to delete
    while (current != null && currentPosition < position - 1) {
        current = current.next;
        currentPosition++;
    }
    
    // If position is beyond list length or next node is null
    if (current == null || current.next == null) {
        System.out.println("Position out of bounds");
        return;
    }
    
    // Delete the node
    current.next = current.next.next;
}
```

### Delete Node with Specific Value

```java
public void deleteNodeWithValue(int value) {
    if (head == null) {
        System.out.println("List is empty");
        return;
    }
    
    // If head node contains the value
    if (head.data == value) {
        head = head.next;
        return;
    }
    
    Node current = head;
    while (current.next != null && current.next.data != value) {
        current = current.next;
    }
    
    // If value not found
    if (current.next == null) {
        System.out.println("Value not found in the list");
        return;
    }
    
    // Delete the node
    current.next = current.next.next;
}
```

## Search Operations

### Search for a Value

```java
public boolean search(int value) {
    Node current = head;
    
    while (current != null) {
        if (current.data == value) {
            return true;
        }
        current = current.next;
    }
    
    return false;
}
```

### Get Node at Specific Position

```java
public Node getNodeAtPosition(int position) {
    if (position < 0 || head == null) {
        return null;
    }
    
    Node current = head;
    int currentPosition = 0;
    
    while (current != null && currentPosition < position) {
        current = current.next;
        currentPosition++;
    }
    
    return current;
}
```

### Find Middle of LinkedList

```java
public Node findMiddle() {
    if (head == null) {
        return null;
    }
    
    Node slow = head;
    Node fast = head;
    
    // Fast pointer moves twice as fast as slow pointer
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    return slow; // Slow pointer will be at middle when fast reaches end
}
```

## Common Interview Questions

### Reverse a LinkedList (Iterative)

```java
public void reverse() {
    Node prev = null;
    Node current = head;
    Node next = null;
    
    while (current != null) {
        next = current.next;  // Save next node
        current.next = prev;  // Reverse the link
        prev = current;       // Move prev forward
        current = next;       // Move current forward
    }
    
    head = prev;  // New head is the last node (prev)
}
```

### Reverse a LinkedList (Recursive)

```java
public Node reverseRecursive(Node head) {
    if (head == null || head.next == null) {
        return head;
    }
    
    Node newHead = reverseRecursive(head.next);
    head.next.next = head;
    head.next = null;
    
    return newHead;
}

// Usage: head = reverseRecursive(head);
```

### Detect Loop in LinkedList (Floyd's Cycle-Finding Algorithm)

```java
public boolean detectLoop() {
    if (head == null || head.next == null) {
        return false;
    }
    
    Node slow = head;
    Node fast = head;
    
    while (fast != null && fast.next != null) {
        slow = slow.next;          // Move one step
        fast = fast.next.next;     // Move two steps
        
        if (slow == fast) {
            return true;  // Loop found
        }
    }
    
    return false;  // No loop
}
```

### Find Starting Point of Loop

```java
public Node findLoopStart() {
    if (head == null || head.next == null) {
        return null;
    }
    
    Node slow = head;
    Node fast = head;
    boolean loopExists = false;
    
    // Detect if loop exists
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        
        if (slow == fast) {
            loopExists = true;
            break;
        }
    }
    
    // If loop exists, find the start point
    if (loopExists) {
        slow = head;
        
        while (slow != fast) {
            slow = slow.next;
            fast = fast.next;
        }
        
        return slow;  // Starting point of loop
    }
    
    return null;  // No loop
}
```

### Remove Loop in LinkedList

```java
public void removeLoop() {
    if (head == null || head.next == null) {
        return;
    }
    
    Node slow = head;
    Node fast = head;
    boolean loopExists = false;
    
    // Detect if loop exists
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        
        if (slow == fast) {
            loopExists = true;
            break;
        }
    }
    
    // If loop exists, find the start point and remove the loop
    if (loopExists) {
        slow = head;
        
        // If fast and slow meet at head
        if (slow == fast) {
            while (fast.next != slow) {
                fast = fast.next;
            }
        } else {
            // Find meeting point
            while (slow.next != fast.next) {
                slow = slow.next;
                fast = fast.next;
            }
        }
        
        // Remove the loop
        fast.next = null;
    }
}
```

### Find the Nth Node from the End

```java
public Node findNthFromEnd(int n) {
    if (head == null || n <= 0) {
        return null;
    }
    
    Node main = head;
    Node ref = head;
    
    // Move ref n nodes ahead
    for (int i = 1; i <= n; i++) {
        if (ref == null) {
            return null;  // n is greater than list length
        }
        ref = ref.next;
    }
    
    // Move both pointers until ref reaches the end
    while (ref != null) {
        main = main.next;
        ref = ref.next;
    }
    
    return main;  // Main pointer will be at nth node from end
}
```

### Check if LinkedList is Palindrome

```java
public boolean isPalindrome() {
    if (head == null || head.next == null) {
        return true;
    }
    
    // Find the middle of the list
    Node slow = head;
    Node fast = head;
    
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // Reverse the second half
    Node secondHalf = reverseList(slow.next);
    Node firstHalfStart = head;
    
    // Compare first half and reversed second half
    while (secondHalf != null) {
        if (firstHalfStart.data != secondHalf.data) {
            return false;
        }
        firstHalfStart = firstHalfStart.next;
        secondHalf = secondHalf.next;
    }
    
    return true;
}

private Node reverseList(Node head) {
    Node prev = null;
    Node current = head;
    Node next = null;
    
    while (current != null) {
        next = current.next;
        current.next = prev;
        prev = current;
        current = next;
    }
    
    return prev;
}
```

### Merge Two Sorted LinkedLists

```java
public Node mergeSortedLists(Node head1, Node head2) {
    // Create a dummy node to start
    Node dummy = new Node(0);
    Node tail = dummy;
    
    while (true) {
        // If either list is empty, append the other list and break
        if (head1 == null) {
            tail.next = head2;
            break;
        }
        if (head2 == null) {
            tail.next = head1;
            break;
        }
        
        // Compare the data of the two lists and append the smaller one
        if (head1.data <= head2.data) {
            tail.next = head1;
            head1 = head1.next;
        } else {
            tail.next = head2;
            head2 = head2.next;
        }
        
        tail = tail.next;
    }
    
    return dummy.next;
}
```

### Add Two Numbers Represented by LinkedLists

```java
public Node addTwoNumbers(Node l1, Node l2) {
    Node dummy = new Node(0);
    Node current = dummy;
    int carry = 0;
    
    while (l1 != null || l2 != null) {
        int x = (l1 != null) ? l1.data : 0;
        int y = (l2 != null) ? l2.data : 0;
        int sum = carry + x + y;
        
        carry = sum / 10;
        current.next = new Node(sum % 10);
        current = current.next;
        
        if (l1 != null) l1 = l1.next;
        if (l2 != null) l2 = l2.next;
    }
    
    if (carry > 0) {
        current.next = new Node(carry);
    }
    
    return dummy.next;
}
```

## Advanced Problems

### Intersection Point of Two LinkedLists

```java
public Node findIntersection(Node head1, Node head2) {
    if (head1 == null || head2 == null) {
        return null;
    }
    
    // Find lengths of both lists
    int len1 = getLength(head1);
    int len2 = getLength(head2);
    
    // Make sure head1 is the longer list
    if (len1 < len2) {
        Node temp = head1;
        head1 = head2;
        head2 = temp;
        
        int tempLen = len1;
        len1 = len2;
        len2 = tempLen;
    }
    
    // Advance the pointer of the longer list
    int diff = len1 - len2;
    Node current1 = head1;
    Node current2 = head2;
    
    for (int i = 0; i < diff; i++) {
        current1 = current1.next;
    }
    
    // Now both pointers are the same distance from the end
    while (current1 != null && current2 != null) {
        if (current1 == current2) {
            return current1;  // Intersection found
        }
        current1 = current1.next;
        current2 = current2.next;
    }
    
    return null;  // No intersection
}

private int getLength(Node head) {
    int length = 0;
    Node current = head;
    
    while (current != null) {
        length++;
        current = current.next;
    }
    
    return length;
}
```

### Clone a LinkedList with Random Pointers

```java
class RandomNode {
    int data;
    RandomNode next;
    RandomNode random;
    
    public RandomNode(int data) {
        this.data = data;
        this.next = null;
        this.random = null;
    }
}

public RandomNode cloneLinkedListWithRandomPointer(RandomNode head) {
    if (head == null) {
        return null;
    }
    
    // Step 1: Create a copy of each node and insert it between original nodes
    RandomNode current = head;
    while (current != null) {
        RandomNode copy = new RandomNode(current.data);
        copy.next = current.next;
        current.next = copy;
        current = copy.next;
    }
    
    // Step 2: Set random pointers for the copy nodes
    current = head;
    while (current != null) {
        if (current.random != null) {
            current.next.random = current.random.next;
        }
        current = current.next.next;
    }
    
    // Step 3: Separate the original and copied lists
    RandomNode original = head;
    RandomNode copyHead = head.next;
    RandomNode copy = copyHead;
    
    while (original != null) {
        original.next = original.next.next;
        copy.next = (copy.next != null) ? copy.next.next : null;
        original = original.next;
        copy = copy.next;
    }
    
    return copyHead;
}
```

### Sort a LinkedList (Merge Sort)

```java
public Node mergeSort(Node head) {
    if (head == null || head.next == null) {
        return head;
    }
    
    // Find the middle of the list
    Node middle = findMiddleForMergeSort(head);
    Node secondHalf = middle.next;
    middle.next = null;  // Split the list
    
    // Recursively sort both halves
    Node left = mergeSort(head);
    Node right = mergeSort(secondHalf);
    
    // Merge the sorted halves
    return merge(left, right);
}

private Node findMiddleForMergeSort(Node head) {
    if (head == null) {
        return null;
    }
    
    Node slow = head;
    Node fast = head;
    
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    return slow;
}

private Node merge(Node l1, Node l2) {
    Node dummy = new Node(0);
    Node tail = dummy;
    
    while (l1 != null && l2 != null) {
        if (l1.data <= l2.data) {
            tail.next = l1;
            l1 = l1.next;
        } else {
            tail.next = l2;
            l2 = l2.next;
        }
        tail = tail.next;
    }
    
    if (l1 != null) {
        tail.next = l1;
    } else {
        tail.next = l2;
    }
    
    return dummy.next;
}
```

### Reorder List (L0 → Ln → L1 → Ln-1 → ...)

```java
public void reorderList() {
    if (head == null || head.next == null) {
        return;
    }
    
    // Find the middle node
    Node slow = head;
    Node fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    
    // Reverse the second half
    Node prev = null;
    Node current = slow.next;
    slow.next = null;  // Cut off the first half
    
    while (current != null) {
        Node next = current.next;
        current.next = prev;
        prev = current;
        current = next;
    }
    
    // Merge the two halves
    Node first = head;
    Node second = prev;
    
    while (second != null) {
        Node temp1 = first.next;
        Node temp2 = second.next;
        
        first.next = second;
        second.next = temp1;
        
        first = temp1;
        second = temp2;
    }
}
```

### Flatten a Multi-level Doubly LinkedList

```java
class MultilevelNode {
    int data;
    MultilevelNode next;
    MultilevelNode prev;
    MultilevelNode child;
    
    public MultilevelNode(int data) {
        this.data = data;
        this.next = null;
        this.prev = null;
        this.child = null;
    }
}

public MultilevelNode flatten(MultilevelNode head) {
    if (head == null) {
        return null;
    }
    
    MultilevelNode current = head;
    
    while (current != null) {
        if (current.child != null) {
            MultilevelNode tail = findTail(current.child);
            
            if (current.next != null) {
                tail.next = current.next;
                current.next.prev = tail;
            }
            
            current.next = current.child;
            current.child.prev = current;
            current.child = null;  // Remove child reference
        }
        
        current = current.next;
    }
    
    return head;
}

private MultilevelNode findTail(MultilevelNode node) {
    while (node.next != null) {
        node = node.next;
    }
    return node;
}
```

### Swap Nodes in Pairs

```java
public void swapPairs() {
    // Create a dummy node
    Node dummy = new Node(0);
    dummy.next = head;
    Node current = dummy;
    
    while (current.next != null && current.next.next != null) {
        Node first = current.next;
        Node second = current.next.next;
        
        // Swap
        first.next = second.next;
        second.next = first;
        current.next = second;
        
        // Move to next pair
        current = first;
    }
    
    head = dummy.next;
}
```

### Rotate LinkedList by K Positions

```java
public void rotateRight(int k) {
    if (head == null || head.next == null || k == 0) {
        return;
    }
    
    // Find the length of the list
    Node current = head;
    int length = 1;
    while (current.next != null) {
        current = current.next;
        length++;
    }
    
    // Make it circular
    current.next = head;
    
    // Find the new last node (length - k % length - 1)
    k = k % length;  // Handle if k > length
    int skipNodes = length - k - 1;
    current = head;
    
    for (int i = 0; i < skipNodes; i++) {
        current = current.next;
    }
    
    // Update the head and break the circle
    head = current.next;
    current.next = null;
}
```
