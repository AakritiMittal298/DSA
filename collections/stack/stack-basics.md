# Stack in Java

**Topic:** Java Collections Framework — Stack

## 1. What is a Stack?

A Stack follows **LIFO — Last In, First Out**.

The element inserted last is removed first.

Example:

```text
TOP -> 30
       20
       10
```

Here, `30` was inserted last, so it will come out first.

## 2. Stack Declaration

```java
import java.util.Stack;

Stack<Integer> st = new Stack<>();
```

- `Stack` is a built-in Java class.
- `Integer` is the type of elements stored in the stack.
- `st` is the reference variable.
- `new Stack<>()` creates an empty Stack object.

## 3. Important Stack Methods

| Method | Work | Example |
|---|---|---|
| `push(x)` | Inserts an element at the top | `st.push(10)` |
| `pop()` | Removes and returns the top element | `st.pop()` |
| `peek()` | Returns the top element without removing it | `st.peek()` |
| `empty()` | Checks whether the stack is empty | `st.empty()` |
| `isEmpty()` | Checks whether the stack is empty | `st.isEmpty()` |
| `size()` | Returns the number of elements | `st.size()` |
| `search(x)` | Returns the element's 1-based position from the top | `st.search(10)` |

## 4. Understanding the Main Methods

### push() — Insert an element

```java
st.push(10);
st.push(20);
st.push(30);
```

Stack:

```text
TOP -> 30
       20
       10
```

### peek() — View the top element

```java
int x = st.peek();
```

- Returns `30`.
- Does not remove `30` from the stack.

### pop() — Remove the top element

```java
int x = st.pop();
```

- Returns `30`.
- Removes `30` from the stack.

Stack after pop:

```text
TOP -> 20
       10
```

### isEmpty() — Check whether the stack is empty

```java
if (st.isEmpty()) {
    System.out.println("Stack is empty");
}
```

### size() — Count the elements

```java
System.out.println(st.size());
```

### search() — Find an element

```java
Stack<Integer> st = new Stack<>();

st.push(10);
st.push(20);
st.push(30);

System.out.println(st.search(30)); // 1
System.out.println(st.search(20)); // 2
System.out.println(st.search(10)); // 3
```

Important:
- Search starts from the top.
- The position is 1-based, not 0-based.
- If the element is not found, `search()` returns `-1`.

## 5. What Happens When the Stack Is Empty?

Calling `pop()` or `peek()` on an empty Stack throws `EmptyStackException`.

```java
Stack<Integer> st = new Stack<>();

st.pop();  // EmptyStackException
st.peek(); // EmptyStackException
```

Therefore, check before accessing the top:

```java
if (!st.isEmpty()) {
    int x = st.peek();
}
```

## 6. Complete Example

```java
import java.util.Stack;

class Main {
    public static void main(String[] args) {

        Stack<Integer> st = new Stack<>();

        st.push(10);
        st.push(20);
        st.push(30);

        System.out.println(st.peek());   // 30
        System.out.println(st.pop());    // 30
        System.out.println(st.peek());   // 20
        System.out.println(st.size());   // 2
        System.out.println(st.isEmpty()); // false
    }
}
```

## 7. Methods Needed for Next Greater Element

For the **Next Greater Element** problem, the main Stack operations are:

| Method | How it will be used |
|---|---|
| `push()` | Push an element or index onto the stack |
| `pop()` | Remove an element from the top |
| `peek()` | Check the top element before deciding whether to pop |
| `isEmpty()` | Check whether there is an element available at the top |

## 8. Quick Revision

- Stack follows LIFO.
- `push()` inserts at the top.
- `pop()` removes and returns the top.
- `peek()` returns the top without removing it.
- `isEmpty()` checks whether the stack has no elements.
- `search()` counts positions from the top starting at 1.
- Check `isEmpty()` before calling `pop()` or `peek()` when the stack may be empty.
