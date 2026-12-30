# Implementation of a Half Adder
A half adder is a combinational logic circuit that adds two binary bits and produces two result one sum and one carry. It does not accept a carry from the previous stage

# Circuit Diagram
<img width="713" height="557" alt="image" src="https://github.com/user-attachments/assets/c0241348-1188-458f-bcb3-110b4df0004d" />

## Half Adder Truth Table

| A | B | Sum (S) | Carry (C) |

| 0 | 0 |    0    |     0     |

| 0 | 1 |    1    |     0     |

| 1 | 0 |    1    |     0     |

| 1 | 1 |    0    |     1     |


## Half Adder Truth Table

| A | B | Sum (S) | Carry (C) |
|---|---|---------|-----------|
| 0 | 0 |    0    |     0     |
| 0 | 1 |    1    |     0     |
| 1 | 0 |    1    |     0     |
| 1 | 1 |    0    |     1     |

### Boolean Expressions

- Sum = A'B + AB'
- Carry = AB

