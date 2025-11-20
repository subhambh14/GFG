# Classic Stack and Queue Problems in Data Structures and Algorithms

## Table of Contents
- [Stacks](#stacks)
  - [Basic Stack Implementation](#basic-stack-implementation)
  - [Stack Using Arrays](#stack-using-arrays)
  - [Stack Using Linked List](#stack-using-linked-list)
  - [Stack Problems](#stack-problems)
    - [Balanced Parentheses](#balanced-parentheses)
    - [Infix to Postfix Conversion](#infix-to-postfix-conversion)
    - [Postfix Evaluation](#postfix-evaluation)
    - [Next Greater Element](#next-greater-element)
    - [Minimum Element in Stack with O(1) Time](#minimum-element-in-stack-with-o1-time)
    - [Sort a Stack](#sort-a-stack)
    - [Implement Queue Using Stacks](#implement-queue-using-stacks)
    - [Stock Span Problem](#stock-span-problem)
    - [Implement Stack Using Only One Queue](#implement-stack-using-only-one-queue)
- [Queues](#queues)
  - [Basic Queue Implementation](#basic-queue-implementation)
  - [Queue Using Arrays](#queue-using-arrays)
  - [Queue Using Linked List](#queue-using-linked-list)
  - [Circular Queue](#circular-queue)
  - [Double-Ended Queue (Deque)](#double-ended-queue-deque)
  - [Priority Queue](#priority-queue)
    - [Basic Priority Queue Implementation](#basic-priority-queue-implementation)
    - [K Largest Elements](#k-largest-elements)
    - [Merge K Sorted Arrays](#merge-k-sorted-arrays)
    - [Minimum Cost of Ropes](#minimum-cost-of-ropes)
    - [Find Median in Stream](#find-median-in-stream)
  - [Queue Problems](#queue-problems)
    - [Implement Stack Using Queues](#implement-stack-using-queues)
    - [Reverse First K Elements of Queue](#reverse-first-k-elements-of-queue)
    - [Generate Binary Numbers](#generate-binary-numbers)
    - [Level Order Traversal of Binary Tree](#level-order-traversal-of-binary-tree)
    - [Sliding Window Maximum](#sliding-window-maximum)
    - [Interleave Queue Elements](#interleave-queue-elements)

## Stacks

A stack is a linear data structure that follows the Last-In-First-Out (LIFO) principle. The last element inserted is the first one to be removed.

### Basic Stack Implementation

#### Stack Operations
- **push(item)**: Add an item to the top of the stack
- **pop()**: Remove and return the top item from the stack
- **peek()**: Return the top item without removing it
- **isEmpty()**: Check if the stack is empty
- **size()**: Return the number of elements in the stack

### Stack Using Arrays

```java
class Stack {
    private int maxSize;
    private int[] stackArray;
    private int top;
    
    public Stack(int size) {
        maxSize = size;
        stackArray = new int[maxSize];
        top = -1;
    }
    
    public boolean isEmpty() {
        return (top == -1);
    }
    
    public boolean isFull() {
        return (top == maxSize - 1);
    }
    
    public void push(int item) {
        if (isFull()) {
            System.out.println("Stack is full");
            return;
        }
        stackArray[++top] = item;
    }
    
    public int pop() {
        if (isEmpty()) {
            System.out.println("Stack is empty");
            return -1;
        }
        return stackArray[top--];
    }
    
    public int peek() {
        if (isEmpty()) {
            System.out.println("Stack is empty");
            return -1;
        }
        return stackArray[top];
    }
    
    public int size() {
        return top + 1;
    }
}
```

### Stack Using Linked List

```java
class Node {
    int data;
    Node next;
    
    public Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class Stack {
    private Node top;
    private int size;
    
    public Stack() {
        top = null;
        size = 0;
    }
    
    public boolean isEmpty() {
        return top == null;
    }
    
    public void push(int data) {
        Node newNode = new Node(data);
        newNode.next = top;
        top = newNode;
        size++;
    }
    
    public int pop() {
        if (isEmpty()) {
            System.out.println("Stack is empty");
            return -1;
        }
        int data = top.data;
        top = top.next;
        size--;
        return data;
    }
    
    public int peek() {
        if (isEmpty()) {
            System.out.println("Stack is empty");
            return -1;
        }
        return top.data;
    }
    
    public int size() {
        return size;
    }
}
```

### Stack Problems

#### Balanced Parentheses
Check if parentheses in a string are balanced.

```java
import java.util.Stack;
import java.util.HashMap;

public class ParenthesisChecker {
    public static boolean isBalanced(String expression) {
        Stack<Character> stack = new Stack<>();
        
        // Map to store parenthesis pairs
        HashMap<Character, Character> brackets = new HashMap<>();
        brackets.put(')', '(');
        brackets.put('}', '{');
        brackets.put(']', '[');
        
        for (char c : expression.toCharArray()) {
            if (c == '(' || c == '{' || c == '[') {
                stack.push(c);
            } else if (c == ')' || c == '}' || c == ']') {
                if (stack.isEmpty() || stack.pop() != brackets.get(c)) {
                    return false;
                }
            }
        }
        
        return stack.isEmpty();
    }
}
```

#### Infix to Postfix Conversion
Convert an infix expression to postfix notation.

```java
import java.util.Stack;

public class InfixToPostfix {
    public static String infixToPostfix(String expression) {
        StringBuilder result = new StringBuilder();
        Stack<Character> stack = new Stack<>();
        
        for (int i = 0; i < expression.length(); i++) {
            char c = expression.charAt(i);
            
            // If the scanned character is an operand, add it to output
            if (Character.isLetterOrDigit(c)) {
                result.append(c);
            }
            // If the scanned character is '(', push it to the stack
            else if (c == '(') {
                stack.push(c);
            }
            // If the scanned character is ')', pop and output from the stack 
            // until '(' is encountered
            else if (c == ')') {
                while (!stack.isEmpty() && stack.peek() != '(') {
                    result.append(stack.pop());
                }
                
                if (!stack.isEmpty() && stack.peek() != '(') {
                    return "Invalid Expression"; // Invalid expression
                } else {
                    stack.pop(); // Pop '('
                }
            }
            // If an operator is encountered
            else {
                while (!stack.isEmpty() && precedence(c) <= precedence(stack.peek())) {
                    result.append(stack.pop());
                }
                stack.push(c);
            }
        }
        
        // Pop all remaining operators from the stack
        while (!stack.isEmpty()) {
            if (stack.peek() == '(') {
                return "Invalid Expression"; // Invalid expression
            }
            result.append(stack.pop());
        }
        
        return result.toString();
    }
    
    // A utility function to return precedence of a given operator
    // Higher returned value means higher precedence
    private static int precedence(char ch) {
        switch (ch) {
            case '+':
            case '-':
                return 1;
            case '*':
            case '/':
                return 2;
            case '^':
                return 3;
            default:
                return -1;
        }
    }
}
```

#### Postfix Evaluation
Evaluate a postfix expression.

```java
import java.util.Stack;

public class PostfixEvaluation {
    public static int evaluatePostfix(String expression) {
        Stack<Integer> stack = new Stack<>();
        
        for (int i = 0; i < expression.length(); i++) {
            char c = expression.charAt(i);
            
            // If the character is a digit, push it to the stack
            if (Character.isDigit(c)) {
                stack.push(c - '0');  // Convert char to int
            }
            // If the character is an operator, pop two elements from stack
            // Apply the operator and push the result back
            else {
                int val1 = stack.pop();
                int val2 = stack.pop();
                
                switch (c) {
                    case '+':
                        stack.push(val2 + val1);
                        break;
                    case '-':
                        stack.push(val2 - val1);
                        break;
                    case '*':
                        stack.push(val2 * val1);
                        break;
                    case '/':
                        stack.push(val2 / val1);
                        break;
                }
            }
        }
        return stack.pop();
    }
}
```

#### Next Greater Element
Find the next greater element for each element in an array.

```java
import java.util.Stack;
import java.util.Arrays;

public class NextGreaterElement {
    public static int[] findNextGreaterElements(int[] arr) {
        int n = arr.length;
        int[] result = new int[n];
        Arrays.fill(result, -1); // Initialize result array with -1
        
        Stack<Integer> stack = new Stack<>();
        
        // Process all elements from right to left
        for (int i = n - 1; i >= 0; i--) {
            // Remove all elements smaller than current element
            while (!stack.isEmpty() && stack.peek() <= arr[i]) {
                stack.pop();
            }
            
            // If stack is not empty, the top element is the next greater element
            if (!stack.isEmpty()) {
                result[i] = stack.peek();
            }
            
            // Push current element to stack
            stack.push(arr[i]);
        }
        
        return result;
    }
}
```

#### Next Smaller Element
Find the next smaller element for each element in an array.

```java
import java.util.Stack;
import java.util.Arrays;

public class NextSmallerElement {
    public static int[] findNextSmallerElements(int[] arr) {
        int n = arr.length;
        int[] result = new int[n];
        Arrays.fill(result, -1); // Initialize result array with -1
        
        Stack<Integer> stack = new Stack<>();
        
        // Process all elements from right to left
        for (int i = n - 1; i >= 0; i--) {
            // Remove all elements greater than current element
            while (!stack.isEmpty() && stack.peek() >= arr[i]) {
                stack.pop();
            }
            
            // If stack is not empty, the top element is the next smaller element
            if (!stack.isEmpty()) {
                result[i] = stack.peek();
            }
            
            // Push current element to stack
            stack.push(arr[i]);
        }
        
        return result;
    }
}
```

#### Stock Span Problem
Calculate the span of stock's price for all n days.

```java
import java.util.Stack;

public class StockSpan {
    public static int[] calculateSpan(int[] price) {
        int n = price.length;
        int[] span = new int[n];
        
        Stack<Integer> stack = new Stack<>();
        
        // Span value of first element is always 1
        span[0] = 1;
        stack.push(0);
        
        // Calculate span values for rest of the elements
        for (int i = 1; i < n; i++) {
            // Pop elements from stack while stack is not empty and top of
            // stack is smaller than price[i]
            while (!stack.isEmpty() && price[stack.peek()] <= price[i]) {
                stack.pop();
            }
            
            // If stack becomes empty, then price[i] is greater than all elements
            // on left of it, i.e., price[0], price[1], ..price[i-1]. Else price[i]
            // is greater than elements after top of stack
            span[i] = (stack.isEmpty()) ? (i + 1) : (i - stack.peek());
            
            // Push this element to stack
            stack.push(i);
        }
        
        return span;
    }
}
```

