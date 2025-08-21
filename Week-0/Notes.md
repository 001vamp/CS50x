
---

# CS50 Week 0 - Representing Information

**Date:** Aug 21, 2025

---

## Key Concepts

* Problem solving = **Input → Process → Output**
* Unary (Base-1) vs Binary (Base-2)
* Bits (0 or 1) and Bytes (8 bits)
* **Powers of 2** and place values
* How computers store numbers using just 0s and 1s

---

# Lecture

### 1. What Is Computer Science

**The study of information and how it’s represented and processed.**
At its core, it’s about **problem-solving** using **computational thinking**.

* **Input** = the problem you’re trying to solve
* **Process** = the steps (algorithm) you take to solve it
* **Output** = the solution

---

### 2. Representing Information

Before computers can solve anything, they need a way to **store and represent information**.

Humans use:

* Words
* Pictures
* Numbers

Computers only use:

* **0s and 1s (binary)**

---

### 3. Unary (Base-1)

Unary is the **simplest system** — just counting with marks or fingers.

* 1 finger up = **1**
* 2 fingers up = **2**
* 3 fingers up = **3**
* 4 fingers up = **4**
* 5 fingers up = **5**

**Problem:** One hand maxes out at **5**. No way to represent bigger numbers without extra “digits” (like another hand).

---

### 4. Binary (Base-2)

Binary is like **light switches**:

* **0 = off**
* **1 = on**

Each switch (or finger) is a **bit**.

* 1 bit → 2 possibilities: `0` or `1`
* 2 bits → 4 possibilities: `00`, `01`, `10`, `11`
* 3 bits → 8 possibilities: `000` through `111`

---

#### **Why Binary Works — The Math**

Binary works just like decimal, but instead of **powers of 10**, it uses **powers of 2**.

Think about decimal (base-10):

* Rightmost position = `10^0 = 1` (ones place)
* Next = `10^1 = 10` (tens place)
* Next = `10^2 = 100` (hundreds place)

Example: `123` =

```
(1 × 100) + (2 × 10) + (3 × 1)
```

Binary (base-2) is the same idea, but positions are:

* Rightmost position = `2^0 = 1` (ones place)
* Next = `2^1 = 2` (twos place)
* Next = `2^2 = 4` (fours place)
* Next = `2^3 = 8` (eights place), etc.

---

#### **Breaking Down 010**

Look at the binary number:

```
0  1  0
```

* The **rightmost digit** (2⁰ = **1**) is `0` → `0 × 1 = 0`
* The **middle digit** (2¹ = **2**) is `1` → `1 × 2 = 2`
* The **leftmost digit** (2² = **4**) is `0` → `0 × 4 = 0`

Add them up:

```
0 + 2 + 0 = 2
```

So `010` in binary = **2** in decimal.

---

#### **Other Examples**

| Binary | Math                  | Decimal/Number |
| ------ | --------------------- | ---------------|
| `000`  | (0×4) + (0×2) + (0×1) |      **0**     |
| `001`  | (0×4) + (0×2) + (1×1) |      **1**     |
| `010`  | (0×4) + (1×2) + (0×1) |      **2**     |
| `011`  | (0×4) + (1×2) + (1×1) |      **3**     |
| `100`  | (1×4) + (0×2) + (0×1) |      **4**     |
| `101`  | (1×4) + (0×2) + (1×1) |      **5**     |
| `110`  | (1×4) + (1×2) + (0×1) |      **6**     |
| `111`  | (1×4) + (1×2) + (1×1) |      **7**     |

---

### 5. Bytes (8 Bits)

A **byte** is **8 bits**.

* 8 bits = `2^8 = 256` possible values
* Range is `0` to `255` (because we start counting at 0)

Example:

* `00000000` = 0
* `00000001` = 1
* `00000010` = 2
* …
* `11111111` = 255

### Why Powers of 2 Matter

- Computers love powers of two because everything is stored as bits (on/off).
- 2^8 = 256 → 1 byte (0–255)
- 2^10 = 1024 → 1 KB
- 2^16 = 65,536 → memory sizes, limits, etc.

### Representing Letters with ASCII

- To Handle Letts and Numbers and Symboles computers map them to numbers
- This system is called ASCII
- It uses 7-8 bytes so 2^8 = 256 so 256 possible values
- Enough for english but not langs

A = 65 = Binary: 01000001


---

## Examples

* `011` = **3** → `0×4 + 1×2 + 1×1 = 3`
* `111` = **7** → `1×4 + 1×2 + 1×1 = 7`
* `1000` = **8** → `1×8 + 0×4 + 0×2 + 0×1 = 8`

---

## Commands / Terms

* **Bit** → Binary digit (0 or 1)
* **Byte** → 8 bits (0–255)
* **Base-10** → Decimal numbers
* **Base-2** → Binary numbers
* **Unary** → Base-1 counting system

---

## Questions

* Why do we start counting from `0` instead of `1`?
* Why is `2^n - 1` the highest number for `n` bits?
* How does adding a bit double the range?

---

## To-Do

* [ ] Practice binary → decimal conversions
* [ ] Write numbers 0–15 in binary manually
* [ ] Finish Week 0 lecture
* [ ] Start Scratch project

---


