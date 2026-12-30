# We will create a xor gate with help of nand gates


## Mistake identification and correction 


In my initial attempt, I created an XNOR gate instead of an XOR gate using NAND gates. This resulted in the output \(AB+A'B'\), whereas the required output was \(A'B+AB'\).The mistake occurred because I split the inputs too early. Instead, I should have first taken the NAND operation of A and B, The resulting output should then have been given as an input to two separate NAND gates: one with A and the other with B. The outputs of these two NAND gates should then have been connected to a final NAND gate to obtain the correct XOR output.



## Initial Implementation
<img width="897" height="607" alt="xnor gate using nand gate" src="https://github.com/user-attachments/assets/5d777fcf-3239-46ea-b46c-2b01633d6485" />

## Corrected Implementation
<img width="917" height="630" alt="xor gate using nand gate" src="https://github.com/user-attachments/assets/f5127cc6-4847-4abd-9048-ec9506652c90" />


## Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

