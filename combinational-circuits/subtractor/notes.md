# Half Subtractor and Full Subtractor

## 1. Introduction

A subtractor is a combinational logic circuit used to perform binary subtraction.

There are two types of subtractors:

1. Half Subtractor
2. Full Subtractor

---

# 2. Half Subtractor

## Definition

A Half Subtractor is a combinational logic circuit used to subtract two single-bit binary numbers.

It has:
- 2 Inputs: A and B
- 2 Outputs: Difference (D) and Borrow (Bo)

### Inputs and Outputs

| Symbol | Description |
|---|---|
| A | Minuend |
| B | Subtrahend |
| D | Difference |
| Bo | Borrow |

### Truth Table

| A | B | Difference (D) | Borrow (Bo) |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

### Boolean Expressions

**Difference:**

D = A XOR B

D = A ⊕ B

**Borrow:**

Bo = A' AND B

Bo = A'B

### Logic Gates Required

A Half Subtractor uses:

1. 1 XOR gate
2. 1 NOT gate
3. 1 AND gate

### Working Principle

- When A = 0 and B = 0, Difference = 0 and Borrow = 0.
- When A = 0 and B = 1, Difference = 1 and Borrow = 1.
- When A = 1 and B = 0, Difference = 1 and Borrow = 0.
- When A = 1 and B = 1, Difference = 0 and Borrow = 0.

### Logic Gate Connections

**Difference Circuit:**
- Connect A and B to the XOR gate.
- Output is Difference (D).

**Borrow Circuit:**
- Connect A to the NOT gate.
- Connect NOT output and B to the AND gate.
- Output is Borrow (Bo).

### Verilog Code (Dataflow Modeling)

```verilog
module half_subtractor(
    input A, B,
    output D, Bo
);

assign D = A ^ B;
assign Bo = (~A) & B;

endmodule
```

---

# 3. Full Subtractor

## Definition

A Full Subtractor is a combinational logic circuit used to subtract two binary bits along with the borrow input from the previous stage.

It has:
- 3 Inputs: A, B and Bin
- 2 Outputs: Difference (D) and Borrow (Bout)

### Inputs and Outputs

| Symbol | Description |
|---|---|
| A | Minuend |
| B | Subtrahend |
| Bin | Borrow Input |
| D | Difference |
| Bout | Borrow Output |

### Truth Table

| A | B | Bin | Difference (D) | Borrow (Bout) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

### Boolean Expressions

**Difference:**

D = A XOR B XOR Bin

D = A ⊕ B ⊕ Bin

**Borrow:**

Bout = A'B + A'Bin + BBin

### Logic Gates Required

A Full Subtractor can be implemented using:

1. 2 XOR gates
2. 1 NOT gate
3. 3 AND gates
4. 1 OR gate (3-input)

### Working Principle

- When A = 0, B = 0 and Bin = 0, Difference = 0 and Borrow = 0.
- When A = 0, B = 0 and Bin = 1, Difference = 1 and Borrow = 1.
- When A = 0, B = 1 and Bin = 0, Difference = 1 and Borrow = 1.
- When A = 0, B = 1 and Bin = 1, Difference = 0 and Borrow = 1.
- When A = 1, B = 0 and Bin = 0, Difference = 1 and Borrow = 0.
- When A = 1, B = 0 and Bin = 1, Difference = 0 and Borrow = 0.
- When A = 1, B = 1 and Bin = 0, Difference = 0 and Borrow = 0.
- When A = 1, B = 1 and Bin = 1, Difference = 1 and Borrow = 1.

---

# 4. Full Subtractor Using Two Half Subtractors

A Full Subtractor can be constructed using:

- 2 Half Subtractors
- 1 OR gate

### Step 1: First Half Subtractor

Inputs: A and B

D1 = A ⊕ B

B1 = A'B

### Step 2: Second Half Subtractor

Inputs: D1 and Bin

D = D1 ⊕ Bin

B2 = D1'Bin

### Step 3: OR Gate

Bout = B1 + B2

Final Equations:

D = A ⊕ B ⊕ Bin

Bout = A'B + (A ⊕ B)'Bin

---

# 5. Difference Between Half Subtractor and Full Subtractor

| Half Subtractor | Full Subtractor |
|---|---|
| Subtracts two binary bits | Subtracts two bits and borrow input |
| Has 2 inputs | Has 3 inputs |
| Has 2 outputs | Has 2 outputs |
| No borrow input | Has borrow input |
| Uses XOR, NOT and AND gates | Uses XOR, NOT, AND and OR gates |
| Simple circuit | Comparatively complex circuit |

---

# 6. Applications of Subtractors

1. Arithmetic Logic Unit (ALU).
2. Digital calculators.
3. Microprocessors.
4. Binary arithmetic circuits.
5. Digital computers.
6. Mathematical processing circuits.

---

# 7. Important Points

| Parameter | Half Subtractor | Full Subtractor |
|---|---|---|
| Number of inputs | 2 | 3 |
| Number of outputs | 2 | 2 |
| Difference | A ⊕ B | A ⊕ B ⊕ Bin |
| Borrow | A'B | A'B + A'Bin + BBin |
| Circuit implementation | Basic logic gates | Two Half Subtractors + OR gate |

---

# 8. Conclusion

Half Subtractor and Full Subtractor are important combinational logic circuits used in digital electronics.

- Half Subtractor performs subtraction of two single-bit binary numbers.
- Full Subtractor performs subtraction of two bits along with the borrow input.
- Both circuits are important building blocks in digital arithmetic and processor design.
