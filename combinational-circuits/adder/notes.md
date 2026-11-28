# Half Adder and Full Adder Using Logisim

## 1. Introduction

Adders are combinational logic circuits used in digital electronics to perform binary addition.

There are two basic types of adders:

1. Half Adder
2. Full Adder

In this project, both circuits are designed and implemented using Logisim software.

## 2. Half Adder

### Definition

A Half Adder is a combinational logic circuit that adds two single-bit binary inputs and produces two outputs: Sum and Carry.

### Inputs
- A – First binary input.
- B – Second binary input.

### Outputs
- Sum (S)
- Carry (C)

### Block Diagram

```text
       A ─────┐
              │
              ▼
         HALF ADDER ───── Sum
              │
       B ─────┘      ───── Carry
```

### Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

### Boolean Expressions

**Sum:**

S = A ⊕ B

**Carry:**

C = A · B

### Logic Gates Required

- One XOR Gate
- One AND Gate

### Working Principle

1. The XOR gate generates the Sum output.
2. The AND gate generates the Carry output.
3. When both inputs are 1, the Sum becomes 0 and Carry becomes 1.

## 3. Full Adder

### Definition

A Full Adder is a combinational logic circuit that adds three single-bit binary inputs and produces two outputs: Sum and Carry.

### Inputs
- A – First binary input.
- B – Second binary input.
- Cin – Carry input.

### Outputs
- Sum (S)
- Cout – Carry output.

### Block Diagram

```text
       A ─────┐
              │
       B ─────┤ FULL ADDER ───── Sum
              │
      Cin ────┘           ───── Cout
```

### Truth Table

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

### Boolean Expressions

**Sum:**

S = A ⊕ B ⊕ Cin

**Carry:**

Cout = AB + BCin + ACin

### Logic Gates Required

- Two XOR Gates
- Three AND Gates
- One OR Gate

### Working Principle

1. The first XOR gate performs the XOR operation between A and B.
2. The second XOR gate combines the result with Cin to generate Sum.
3. Three AND gates generate the carry conditions.
4. The OR gate combines the carry conditions to generate Cout.

## 4. Implementation Using Logisim

### Software Used

- Logisim (Digital Logic Circuit Simulator)

### Half Adder Implementation

1. Open Logisim.
2. Create a new circuit.
3. Add two input pins named A and B.
4. Connect the inputs to an XOR gate.
5. Connect the same inputs to an AND gate.
6. Add two output pins named Sum and Carry.
7. Connect the gates to their respective outputs.
8. Test the circuit using different input combinations.

### Full Adder Implementation

1. Create another circuit in Logisim.
2. Add three input pins: A, B and Cin.
3. Connect A and B to the first XOR gate.
4. Connect the first XOR output and Cin to the second XOR gate.
5. Use three AND gates to generate carry conditions.
6. Connect the AND gate outputs to an OR gate.
7. Connect the final XOR output to Sum.
8. Connect the OR gate output to Cout.
9. Test all eight input combinations.

## 5. Difference Between Half Adder and Full Adder

| Half Adder | Full Adder |
|---|---|
| Adds two binary bits. | Adds three binary bits. |
| Has two inputs. | Has three inputs. |
| Does not have carry input. | Has carry input. |
| Uses XOR and AND gates. | Uses XOR, AND and OR gates. |
| Produces Sum and Carry. | Produces Sum and Carry. |

## 6. Applications

1. Binary arithmetic operations.
2. Arithmetic Logic Units (ALU).
3. Microprocessors.
4. Digital calculators.
5. Binary multiplication circuits.
6. Computer processor design.

## 7. Result

The Half Adder and Full Adder circuits were successfully designed and implemented using Logisim.

The outputs were verified using their respective truth tables for all possible input combinations.

## 8. Conclusion

Half Adders and Full Adders are fundamental building blocks of digital electronics.

A Half Adder performs the addition of two binary bits, whereas a Full Adder performs the addition of three binary bits, including the carry input.

These circuits are widely used in digital systems, processors and arithmetic circuits.
