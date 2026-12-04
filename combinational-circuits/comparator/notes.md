# Magnitude Comparator

## 1. Introduction

A **Magnitude Comparator** is a combinational logic circuit used to compare two binary numbers and determine their relative magnitudes.

It checks whether one binary number is greater than, less than, or equal to another binary number.

A comparator has three outputs:

- **A > B:** Indicates that A is greater than B.
- **A < B:** Indicates that A is less than B.
- **A = B:** Indicates that A is equal to B.

Only one output will be HIGH (1) at a time.

## 2. Types of Comparators

Magnitude comparators are classified into:

1. 1-bit Comparator
2. 2-bit Comparator
3. 4-bit Comparator

## 3. 1-bit Comparator

A 1-bit comparator compares two single-bit binary inputs A and B.

### Truth Table

| A | B | A > B | A < B | A = B |
|---|---|-------|-------|-------|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 |

### Boolean Expressions

**Greater Than (A > B):**

\[
G=A\overline{B}
\]

**Less Than (A < B):**

\[
L=\overline{A}B
\]

**Equal (A = B):**

\[
E=\overline{A}\overline{B}+AB
\]

Using XOR:

\[
E=\overline{A\oplus B}
\]

The equality output can also be implemented using an XNOR gate.

## 4. Block Diagram

```text
       A --------|
                 |
                 |  MAGNITUDE
                 |  COMPARATOR
       B --------|
                 |
           +-----+-----+
           |     |     |
          A>B   A<B   A=B
```

## 5. 2-bit Comparator

A 2-bit comparator compares two 2-bit binary numbers.

Let:

\[
A=A_1A_0
\]

\[
B=B_1B_0
\]

Where:
- A1, B1 = Most Significant Bits (MSB)
- A0, B0 = Least Significant Bits (LSB)

### Truth Table

| A1 | A0 | B1 | B0 | A>B | A<B | A=B |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 1 |

### Boolean Expressions

First, define equality of individual bits:

\[
X_1=A_1\odot B_1
\]

\[
X_0=A_0\odot B_0
\]

Here, \(\odot\) represents the XNOR operation.

**Equality:**

\[
E=X_1X_0
\]

**Greater Than:**

\[
G=A_1\overline{B_1}+X_1A_0\overline{B_0}
\]

**Less Than:**

\[
L=\overline{A_1}B_1+X_1\overline{A_0}B_0
\]

## 6. Working Principle

A magnitude comparator compares binary numbers starting from the Most Significant Bit (MSB).

1. First, compare the MSBs of A and B.
2. If A1 is greater than B1, then A is greater than B.
3. If A1 is less than B1, then A is less than B.
4. If both MSBs are equal, compare the next bits.
5. If all corresponding bits are equal, both numbers are equal.

### Example

Consider:

```text
A = 1010
B = 1001
```

Comparing from MSB:

- First bit: 1 = 1
- Second bit: 0 = 0
- Third bit: 1 > 0

Therefore:

\[
A>B
\]

## 7. Advantages

- Simple combinational logic circuit.
- Provides fast comparison of binary numbers.
- Easy to implement using logic gates.
- Can be extended to compare larger binary numbers.

## 8. Disadvantages

- Circuit complexity increases with the number of bits.
- Larger comparators require more logic gates.
- Propagation delay can increase with comparator size.

## 9. Applications

- Arithmetic Logic Units (ALU).
- Digital computers.
- Microprocessors.
- Sorting circuits.
- Address comparison.
- Control systems.
- Digital decision-making circuits.

## 10. Difference Between Adder and Comparator

| Feature | Adder | Comparator |
|---|---|---|
| Function | Adds binary numbers | Compares binary numbers |
| Output | Sum and Carry | Greater, Less, Equal |
| Circuit Type | Combinational | Combinational |
| Main Components | Half Adders / Full Adders | Logic Gates |
| Application | Arithmetic operations | Magnitude comparison |

## 11. Conclusion

A Magnitude Comparator is an important combinational logic circuit used to compare two binary numbers. It produces three outputs: Greater Than, Less Than and Equal To.

It is widely used in digital systems, processors and arithmetic logic units.
