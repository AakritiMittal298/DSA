# Question 5: Largest Rectangle in Histogram

**Problem:** [LeetCode 84 – Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/description/)

## Problem Statement

Given an array `heights` where each element represents the height of a histogram bar and every bar has width `1`, find the area of the largest rectangle that can be formed in the histogram.

### Example

```text
Input:  heights = [2, 1, 5, 6, 2, 3]
Output: 10
```

Explanation: The bars with heights `5` and `6` form a rectangle of height `5` and width `2`.

Area = `5 * 2 = 10`.

---

## Approach 1: Brute Force

Treat every bar as the minimum-height bar of a possible rectangle.

For each index `i`:
1. Fix `heights[i]` as the rectangle's height.
2. Move left while the bars have height greater than or equal to `heights[i]`.
3. Move right while the bars have height greater than or equal to `heights[i]`.
4. Calculate the width and area.
5. Update the maximum area.

### Code

```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        int maxArea = 0;

        for (int i = 0; i < n; i++) {
            int left = i - 1;
            int right = i + 1;

            while (left >= 0 && heights[left] >= heights[i]) {
                left--;
            }

            while (right < n && heights[right] >= heights[i]) {
                right++;
            }

            int width = right - left - 1;
            int area = heights[i] * width;

            maxArea = Math.max(maxArea, area);
        }

        return maxArea;
    }
}
```

### Important Logic

- Each bar is considered as the **minimum height** of a rectangle.
- Continue expanding in both directions while the neighbouring bar's height is greater than or equal to the current height.
- Stop when a strictly smaller bar is found or the array boundary is reached.
- Equal heights are included because they can be part of the same rectangle.

### Dry Run

Input: `[2, 1, 5, 6, 2, 3]`

| i | Height | Left boundary index | Right boundary index | Width | Area |
|---:|---:|---:|---:|---:|---:|
| 0 | 2 | -1 | 1 | 1 | 2 |
| 1 | 1 | -1 | 6 | 6 | 6 |
| 2 | 5 | 1 | 4 | 2 | **10** |
| 3 | 6 | 2 | 4 | 1 | 6 |
| 4 | 2 | 1 | 6 | 4 | 8 |
| 5 | 3 | 4 | 6 | 1 | 3 |

Here, the left and right boundary indices are the first strictly smaller bars. The value `-1` means there is no smaller bar on the left, and `n` (here `6`) means there is no smaller bar on the right.

- **Time Complexity:** `O(n^2)` — for every bar, we may scan the array to its left and right.
- **Auxiliary Space:** `O(1)`.

---

## Approach 2: Optimized — Monotonic Stack

Instead of scanning left and right for every bar, use a monotonic stack to find the nearest strictly smaller bar on both sides.

We store **indices** in the stack, because we need the positions to calculate the width.

### Step 1: Nearest Smaller to Left (NSL)

Traverse from left to right.

- While the stack is not empty and the height at the top index is greater than or equal to the current height, pop it.
- If the stack is empty, the NSL index is `-1`.
- Otherwise, the stack top is the NSL index.
- Push the current index.

### Step 2: Nearest Smaller to Right (NSR)

Clear the stack and traverse from right to left.

- While the stack is not empty and the height at the top index is greater than or equal to the current height, pop it.
- If the stack is empty, the NSR index is `n`.
- Otherwise, the stack top is the NSR index.
- Push the current index.

### Step 3: Calculate Width and Area

```text
width = right[i] - left[i] - 1
area  = heights[i] * width
```

Update the maximum area for every index.

### Complete Code

```java
import java.util.*;

class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;

        int[] left = new int[n];
        int[] right = new int[n];

        Stack<Integer> st = new Stack<>();

        // Step 1: Nearest Smaller to Left (NSL)
        for (int i = 0; i < n; i++) {
            while (!st.isEmpty() && heights[st.peek()] >= heights[i]) {
                st.pop();
            }

            left[i] = st.isEmpty() ? -1 : st.peek();

            st.push(i);
        }

        // Clear stack before finding NSR
        st.clear();

        // Step 2: Nearest Smaller to Right (NSR)
        for (int i = n - 1; i >= 0; i--) {
            while (!st.isEmpty() && heights[st.peek()] >= heights[i]) {
                st.pop();
            }

            right[i] = st.isEmpty() ? n : st.peek();

            st.push(i);
        }

        // Step 3: Calculate maximum rectangle area
        int maxArea = 0;

        for (int i = 0; i < n; i++) {
            int width = right[i] - left[i] - 1;
            int area = heights[i] * width;

            maxArea = Math.max(maxArea, area);
        }

        return maxArea;
    }
}
```

### Dry Run — Stack Operations

Input: `heights = [2, 1, 5, 6, 2, 3]`

The stack stores **indices**, not heights. Stack contents below are shown from bottom to top.

#### NSL — Left to Right

| i | Current height | While condition / operation | Stack after push | left[i] |
|---:|---:|---|---|---:|
| 0 | 2 | Stack empty; while condition is false | [0] | -1 |
| 1 | 1 | `2 >= 1` → pop index 0 | [1] | -1 |
| 2 | 5 | `1 >= 5` → false | [1, 2] | 1 |
| 3 | 6 | `5 >= 6` → false | [1, 2, 3] | 2 |
| 4 | 2 | `6 >= 2` → pop 3; `5 >= 2` → pop 2; `1 >= 2` → false | [1, 4] | 1 |
| 5 | 3 | `2 >= 3` → false | [1, 4, 5] | 4 |

`left = [-1, -1, 1, 2, 1, 4]`

#### NSR — Right to Left

First, `st.clear()` makes the stack empty. Then traverse from index `n - 1` to `0`.

| i | Current height | While condition / operation | Stack after push | right[i] |
|---:|---:|---|---|---:|
| 5 | 3 | Stack empty; while condition is false | [5] | 6 |
| 4 | 2 | `3 >= 2` → pop index 5 | [4] | 6 |
| 3 | 6 | `2 >= 6` → false | [4, 3] | 4 |
| 2 | 5 | `6 >= 5` → pop index 3; `2 >= 5` → false | [4, 2] | 4 |
| 1 | 1 | `5 >= 1` → pop 2; `2 >= 1` → pop 4; stack becomes empty | [1] | 6 |
| 0 | 2 | `1 >= 2` → false | [1, 0] | 1 |

`right = [1, 6, 4, 4, 6, 6]`

#### Width and Area Calculation

| i | Height | left[i] | right[i] | Width = right - left - 1 | Area |
|---:|---:|---:|---:|---:|---:|
| 0 | 2 | -1 | 1 | 1 | 2 |
| 1 | 1 | -1 | 6 | 6 | 6 |
| 2 | 5 | 1 | 4 | 2 | **10** |
| 3 | 6 | 2 | 4 | 1 | 6 |
| 4 | 2 | 1 | 6 | 4 | 8 |
| 5 | 3 | 4 | 6 | 1 | 3 |

**Maximum area = 10**

### Important Logic

1. The stack stores indices, so `heights[st.peek()]` gives the height at the top index.
2. Pop while `heights[st.peek()] >= heights[i]` because we need a **strictly smaller** boundary.
3. Equal-height bars must also be popped; they should not block a rectangle from extending across equal heights.
4. In NSL, if the stack is empty, use `-1` as the left boundary.
5. In NSR, if the stack is empty, use `n` as the right boundary.
6. The `-1` and `n` values act as virtual boundaries outside the histogram.
7. `st.clear()` is necessary because NSR must start with an empty stack.

- **Time Complexity:** `O(n)` — each index is pushed once and popped at most once in each traversal.
- **Auxiliary Space:** `O(n)` for the left array, right array, and stack.

---

## Complexity Summary

| Approach | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Brute Force | `O(n^2)` | `O(1)` |
| Monotonic Stack (NSL + NSR) | `O(n)` | `O(n)` |

## Key Takeaways

- Brute force and optimized approaches both find the first strictly smaller bar on the left and right.
- Brute force scans for these boundaries separately for every bar.
- Monotonic Stack finds these boundaries efficiently.
- The final area calculation is the same in both approaches: `height * width`.
