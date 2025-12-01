# 🔋 Maximum Running Time of N Computers (LeetCode 2141)

A complete, professional, GitHub‑ready **README** documenting the binary‑search solution.

---

## 📘 Problem Overview

You are given **N computers** and an array of **battery capacities**. Each battery can power **only one computer at a time**, but you can swap batteries instantly, meaning order does not matter.

Your objective is to determine the **maximum number of minutes** all N computers can run **simultaneously**.

This becomes a problem of distributing *total usable energy* across *N* devices uniformly.

---

## 🧠 Key Insight

The central idea is:

* To check whether all computers can run for `T` minutes, we only need the total usable battery contribution.
* Each battery can contribute at most `min(battery[i], T)`.
* If
 <img width="434" height="111" alt="{D1E2F992-7C30-49C6-AB37-F1CBA9E625CB}" src="https://github.com/user-attachments/assets/68752a4a-a647-4680-9b75-a778651c7db1" />

  then `T` minutes is feasible.

Because feasibility is **monotonic** (if you can run for T minutes, you can run for T-1), we can apply **Binary Search on the Answer**.

---

## 🧭 Algorithm Diagram (ASCII)

```
                +-----------------------------------------+
                |      Total Battery Energy = SUM          |
                +-------------------------+---------------+
                                          |
                                          v
                               +-------------------------+
                               | Right bound = SUM / N   |
                               +-------------------------+
                                          ^
                                          |
                               +-------------------------+
                               | Left bound = min(batts) |
                               +-------------------------+
                                          |
                                          v
                             +-----------------------------+
                             |   Binary Search on Time T   |
                             +-------------+---------------+
                                           |
                         +-----------------+------------------+
                         |                                    |
                         v                                    v
          +----------------------------+         +----------------------------+
          | Check feasibility of T     |         |  T is not feasible        |
          | sum(min(b_i, T)) >= N*T   |         +----------------------------+
          +--------------+-------------+                    |
                         |                                  |
                         v                                  v
              +---------------------+          +----------------------------+
              | Move left = mid+1   |          | Move right = mid-1        |
              +---------------------+          +----------------------------+

```

---

## 📐 Feasibility Function Diagram

```
For a given time T:

Battery capacities:      [5, 8, 3, 10]
T = 6

Contributions: min(capacity, T)
→ [5, 6, 3, 6]

Total contribution = 20
Required = N * T = 3 * 6 = 18

Since 20 >= 18 → T = 6 is feasible.
```

---

## 🧩 Code Implementation (Java)

```java
class Solution {

    private boolean possible(int[] batteries, long midTime, int n) {
        long target = n * midTime;

        for (int b : batteries) {
            target -= Math.min((long) b, midTime);
            if (target <= 0) return true;
        }
        return target <= 0;
    }

    public long maxRunTime(int n, int[] batteries) {

        long l = Long.MAX_VALUE;  // minimum battery capacity
        long sum = 0;

        for (int b : batteries) {
            l = Math.min(l, b);
            sum += b;
        }

        long r = sum / n;  // maximum possible equal time
        long result = 0;

        while (l <= r) {
            long mid = l + (r - l) / 2;

            if (possible(batteries, mid, n)) {
                result = mid;
                l = mid + 1;
            } else {
                r = mid - 1;
            }
        }

        return result;
    }
}
```

---

## ⏱️ Time & Space Complexity

### **Time Complexity:**

```
O(m log(sum / n))
```

* `m` = number of batteries
* log search over time range

### **Space Complexity:**

```
O(1)
```

No extra space used.

---

## 📊 Why This Approach Is Optimal

* Linear search is too slow for large inputs.
* Greedy distribution does not guarantee correctness.
* Binary search leverages the monotonic nature of the feasible‑time function.
* Ensures correctness even for extremely large inputs (battery values up to 10⁹).

---

## 📦 Example

```
Input:
n = 2
batteries = [3, 3, 3]

Total = 9
max possible time = 9/2 = 4

Binary search evaluates:
T = 4 → feasible
T = 5 → not feasible

Answer = 4
```

---

## 🎯 Key Learning Outcomes

* Efficient resource distribution using monotonic functions
* Binary search on the answer pattern
* Avoiding overflow using long arithmetic
* Designing feasibility checks for optimization problems

---

## 🔗 GitHub Repository

Add your repository URL here:

```
https://github.com/<username>/<repo>
```

---

## 🙌 Contribution & Feedback

Feel free to open issues or PRs if you'd like to:

* Add visual diagrams
* Add C++/Python versions
* Extend examples

Happy Coding! 🚀
