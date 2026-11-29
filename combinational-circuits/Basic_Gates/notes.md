# Basic Logic Gates – Digital Electronics

## 1. Introduction

Logic gates are the basic building blocks of digital electronics. They are used to perform logical operations on binary inputs.

A logic gate takes one or more binary inputs (0 or 1) and produces a single binary output.

There are three basic logic gates:

1. AND Gate
2. OR Gate
3. NOT Gate

Other commonly used logic gates are:

4. NAND Gate
5. NOR Gate
6. XOR Gate
7. XNOR Gate

---

## 2. AND Gate

**Definition:**

An AND gate produces output 1 only when all the inputs are 1. Otherwise, the output is 0.

**Boolean Expression:**

`Y = A . B`

**Truth Table:**

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**Example:**

If A = 1 and B = 1, then Y = 1.

---

## 3. OR Gate

**Definition:**

An OR gate produces output 1 when at least one input is 1. The output is 0 only when all inputs are 0.

**Boolean Expression:**

`Y = A + B`

**Truth Table:**

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

---

## 4. NOT Gate

**Definition:**

A NOT gate is also called an inverter. It produces the opposite of the input.

**Boolean Expression:**

`Y = A'`

**Truth Table:**

| A | Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

---

## 5. NAND Gate

**Definition:**

A NAND gate is a combination of AND and NOT gates. It produces the opposite output of an AND gate.

**Boolean Expression:**

`Y = (A . B)'`

**Truth Table:**

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

---

## 6. NOR Gate

**Definition:**

A NOR gate is a combination of OR and NOT gates. It produces the opposite output of an OR gate.

**Boolean Expression:**

`Y = (A + B)'`

**Truth Table:**

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

---

## 7. XOR Gate (Exclusive OR)

**Definition:**

An XOR gate produces output 1 when both inputs are different. If both inputs are the same, the output is 0.

**Boolean Expression:**

`Y = A ⊕ B`

**Truth Table:**

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

---

## 8. XNOR Gate (Exclusive NOR)

**Definition:**

An XNOR gate produces output 1 when both inputs are the same. If the inputs are different, the output is 0.

**Boolean Expression:**

`Y = (A ⊕ B)'`

**Truth Table:**

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

---

## 9. Comparison of Logic Gates

| Gate | Boolean Expression | Function |
|---|---|---|
| AND | A.B | Output 1 when all inputs are 1 |
| OR | A+B | Output 1 when any input is 1 |
| NOT | A' | Inverts the input |
| NAND | (A.B)' | Opposite of AND |
| NOR | (A+B)' | Opposite of OR |
| XOR | A⊕B | Output 1 when inputs differ |
| XNOR | (A⊕B)' | Output 1 when inputs are same |

---

## 10. Applications of Logic Gates

- Used in computers and processors.
- Used in arithmetic circuits.
- Used in memory circuits.
- Used in digital communication systems.
- Used in control systems.
- Used in calculators and digital devices.

## 11. Conclusion

Logic gates are the fundamental components of digital electronics. Understanding their Boolean expressions and truth tables is important for learning combinational circuits, sequential circuits, adders, subtractors, multiplexers and digital system design.
