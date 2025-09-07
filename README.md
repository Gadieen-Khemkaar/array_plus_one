
# Plus One Problem Solution

This C++ solution solves the **Plus One** problem, where you are given a non-empty vector of digits representing a non-negative integer.
The task is to add one to the integer and return the resulting vector of digits.

---

### ✅ Problem Description:

* Given a vector of digits `digits[]` where each element is a digit of a non-negative integer.
* The digits are stored such that the most significant digit is at the beginning of the array.
* Increment the integer by one and return the result as a vector of digits.

---

### ⚡ Approach:

1. Start from the least significant digit (end of the vector).
2. Add `1` (the plus one) and handle carry:

   * If `digits[i] + carry > 9`, store `0` and keep carry `1`.
   * Otherwise, store `digits[i] + carry` and reset carry to `0`.
3. After the loop, if `carry == 1`, add an extra `1` at the beginning.
4. Reverse the vector to maintain correct order.
5. Return the result.

---

### ✅ Example

#### Input:

```cpp
[1, 2, 3]
```

#### Output:

```cpp
[1, 2, 4]
```

#### Input:

```cpp
[9, 9, 9]
```

#### Output:

```cpp
[1, 0, 0, 0]
```

---

### 🚀 Time Complexity:

* O(n), where n is the number of digits.

### ✅ Space Complexity:

* O(n), because of the result vector.


Would you like me to generate this as a downloadable `.md` file? 😊
