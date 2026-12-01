# Question 4: Next Greater Element

**Problem:** [GeeksforGeeks – Next Larger Element](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1)

## Problem Statement

Given an array, find the **Next Greater Element (NGE)** for every element.

The Next Greater Element of `arr[i]` is the first element strictly greater than `arr[i]` on its right side. If no such element exists, the answer is `-1`.

### Example

```text
Input:  arr = [4, 5, 2, 10, 8]
Output: [5, 10, 10, -1, -1]
```

Explanation:
- For `4`, the first greater element on its right is `5`.
- For `5`, it is `10`.
- For `2`, it is `10`.
- For `10` and `8`, no greater element exists, so the answer is `-1`.

---

## Approach 1: Brute Force

For every element, scan all elements to its right until the first greater element is found.

```java
public static long[] nextLargerElement(long[] arr, int n) {
    long[] ans = new long[n];

    for (int i = 0; i < n; i++) {
        ans[i] = -1;

        for (int j = i + 1; j < n; j++) {
            if (arr[j] > arr[i]) {
                ans[i] = arr[j];
                break;
            }
        }
    }

    return ans;
}
```

- **Time Complexity:** `O(n^2)` — for each element, we may scan the remaining array.
- **Auxiliary Space:** `O(1)` excluding the output array.

---

## Approach 2: Monotonic Stack — Left to Right

This is the approach where we traverse from left to right and store **indices** in the stack.

### Code

```java
public static long[] nextLargerElement(long[] arr, int n) {
    long[] ans = new long[n];
    Stack<Integer> st = new Stack<>();

    Arrays.fill(ans, -1);

    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && arr[st.peek()] < arr[i]) {
            ans[st.peek()] = arr[i];
            st.pop();
        }

        st.push(i);
    }

    return ans;
}
```

### Important Logic

1. The stack stores **indices**, not array values.
2. The top index represents an element whose Next Greater Element has not been found yet.
3. For the current element `arr[i]`, keep popping while the element at the top index is smaller than the current element.
4. The current element is the NGE for every popped index.
5. Push the current index because its NGE may be found later.
6. `while` is required instead of `if` because one current element can be the NGE for multiple previous elements.
7. The comparison is strict `<`: an equal element is not greater.

### Dry Run

Input: `[4, 5, 2, 10, 8]`

| Current element | Stack action (indices) | Answer updates |
|---|---|---|
| 4 | Push index 0 | — |
| 5 | 4 < 5, pop index 0; push index 1 | ans[0] = 5 |
| 2 | Push index 2 | — |
| 10 | Pop index 2 and index 1; push index 3 | ans[2] = 10, ans[1] = 10 |
| 8 | Push index 4 | — |

The unresolved positions retain `-1`.

Final answer: `[5, 10, 10, -1, -1]`

- **Time Complexity:** `O(n)` — every index is pushed once and popped at most once.
- **Auxiliary Space:** `O(n)` for the stack.

---

## Approach 3: Monotonic Stack — Right to Left

Traverse from right to left. In this version, the stack stores **values**, not indices.

### Code (with `Arrays.fill`)

```java
import java.util.Arrays;
import java.util.Stack;

class Solution {
    public static long[] nextLargerElement(long[] arr, int n) {
        long[] ans = new long[n];
        Stack<Long> st = new Stack<>();

        Arrays.fill(ans, -1);

        for (int i = n - 1; i >= 0; i--) {
            while (!st.isEmpty() && st.peek() <= arr[i]) {
                st.pop();
            }

            if (!st.isEmpty()) {
                ans[i] = st.peek();
            }

            st.push(arr[i]);
        }

        return ans;
    }
}
```

### Important Logic

1. Traverse from the last index to the first: `i = n - 1` down to `0`.
2. The stack stores **values** from the elements already visited on the right.
3. Pop while `st.peek() <= arr[i]`. These values cannot be the NGE for the current element because NGE must be strictly greater.
4. After popping:
   - If the stack is not empty, `st.peek()` is the next greater element.
   - If the stack is empty, leave the answer as `-1`.
5. Push the current value so it can be a candidate for elements to its left.

### Why use `<= ` here, but `<` in the left-to-right approach?

Both approaches enforce a **strictly greater** element, but they use the stack differently:
- Left to right: pop unresolved indices when the current value is strictly greater, so use `arr[st.peek()] < arr[i]`.
- Right to left: remove candidates that are smaller than or equal to the current value, so use `st.peek() <= arr[i]`.

Equal values must not be treated as a Next Greater Element.

### Dry Run

Input: `arr = [4, 5, 2, 10, 8]`

Stack is shown from **bottom to top**.

| i | Current value | Pop operation | Stack after pushing current | ans[i] |
|---:|---:|---|---|---:|
| 4 | 8 | Stack is empty | [8] | -1 |
| 3 | 10 | Pop 8 because 8 <= 10 | [10] | -1 |
| 2 | 2 | No pop; top 10 is greater | [10, 2] | 10 |
| 1 | 5 | Pop 2 because 2 <= 5 | [10, 5] | 10 |
| 0 | 4 | No pop; top 5 is greater | [10, 5, 4] | 5 |

Final answer: `[5, 10, 10, -1, -1]`

### Why can the top of the stack be the answer?

After removing all values less than or equal to the current value, every remaining stack value is greater than the current value. The top is the most recently added remaining candidate from the right, giving the nearest greater candidate.

- **Time Complexity:** `O(n)` — each value is pushed once and popped at most once.
- **Auxiliary Space:** `O(n)` for the stack.

---

## Key Differences: Left to Right vs Right to Left

| Point | Left to Right | Right to Left |
|---|---|---|
| Traversal | `0 → n-1` | `n-1 → 0` |
| Stack stores | Indices | Values (in the code above) |
| Pop condition | `arr[st.peek()] < arr[i]` | `st.peek() <= arr[i]` |
| When answer is assigned | When a greater current element resolves an earlier index | From the stack top after removing invalid candidates |
| Default answer | Initialize with `-1` | Initialize with `-1` |

## Important Points to Remember

- **Next** means the first greater element to the right, not the greatest element in the entire right side.
- Greater means strictly greater; equal values do not qualify.
- In the left-to-right solution, store indices so you can update the correct answer position.
- In the right-to-left solution shown here, store values because only the candidate value is needed.
- Use `while`, not `if`, to remove all invalid stack elements.
- `Arrays.fill(ans, -1)` initializes every answer to `-1`. In the right-to-left code, this lets us omit the `else` branch: if the stack is empty, simply leave `ans[i]` unchanged.
- Each element is pushed once and popped at most once, which is why the monotonic stack solutions are linear time.

## Complexity Summary

| Approach | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Brute Force | `O(n^2)` | `O(1)` |
| Monotonic Stack — Left to Right | `O(n)` | `O(n)` |
| Monotonic Stack — Right to Left | `O(n)` | `O(n)` |

## Practice Check

For `arr = [6, 3, 8, 4]`, while processing `i = 2` (current value `8`) in the right-to-left approach, suppose the stack (bottom to top) is `[4, 8]`.

The condition is `st.peek() <= arr[i]`. It pops `8` as well as `4`, because equality also satisfies `<=`. The stack becomes empty, so `ans[2]` remains `-1`.

**Answer:** Empty stack `[]`.
