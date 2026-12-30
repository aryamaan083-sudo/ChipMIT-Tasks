# Module Decleration
module top_module ( 
    input wire [2:0] vec,
    output wire [2:0] outv,
    output wire o2,
    output wire o1,
    output wire o0  ); 

## Problem Statement    
Build a circuit that has one 3-bit input, then outputs the same vector, and also splits it into three separate 1-bit outputs. Connect output o0 to the input vector's position 0, o1 to position 1, etc.

## Solution
module top_module ( 
    input wire [2:0] vec,
    output wire [2:0] outv,
    output wire o2,
    output wire o1,
    output wire o0  );
    
    assign outv = vec;
    assign o2 = vec[2];
    assign o1 = vec[1];
    assign o0 = vec[0];

endmodule

<img width="762" height="213" alt="image" src="https://github.com/user-attachments/assets/d9290437-415d-4d99-9577-98361e37e263" />

# Module Deceleration
default_nettype none     // Disable implicit nets. Reduces some types of bugs.
module top_module( 
    input wire [15:0] in,
    output wire [7:0] out_hi,
    output wire [7:0] out_lo );
    
## Problem Statement 
Build a combinational circuit that splits an input half-word (16 bits, [15:0] ) into lower [7:0] and upper [15:8] bytes.

## Solution
`default_nettype none    
module top_module( 
    input wire [15:0] in,
    output wire [7:0] out_hi,
    output wire [7:0] out_lo );
    
    assign out_hi = in[15:8];
    assign out_lo = in[7:0];

endmodule

<img width="760" height="232" alt="image" src="https://github.com/user-attachments/assets/98c0a31e-13b8-4d7e-b0cd-99b05582dcf7" />

# Module Decleration
module top_module( 
    input [31:0] in,
    output [31:0] out );
    
## Problem Statement
Build a circuit that will reverse the byte ordering of the 4-byte word.

AaaaaaaaBbbbbbbbCcccccccDddddddd => DdddddddCcccccccBbbbbbbbAaaaaaaa

## Solution
module top_module( 
    input [31:0] in,
    output [31:0] out );//

    assign out[31:24] = in[7:0];
    assign out[23:16] = in[15:8];
    assign out[15:8]  = in[23:16];
    assign out[7:0]   = in[31:24];

endmodule

<img width="830" height="242" alt="image" src="https://github.com/user-attachments/assets/f3dbdf59-1938-43ed-8b39-e1185c5a44e9" />

# Module Decleration
module top_module( 
    input [2:0] a,
    input [2:0] b,
    output [2:0] out_or_bitwise,
    output out_or_logical,
    output [5:0] out_not
);

## Problem Statement
Build a circuit that has two 3-bit inputs that computes the bitwise-OR of the two vectors, the logical-OR of the two vectors, and the inverse (NOT) of both vectors. Place the inverse of b in the upper half of out_not (i.e., bits [5:3]), and the inverse of a in the lower half.

## Solution
module top_module( 
    input [2:0] a,
    input [2:0] b,
    output [2:0] out_or_bitwise,
    output out_or_logical,
    output [5:0] out_not
);
    
    assign out_or_bitwise = a | b;
    assign out_or_logical = a || b;
    assign out_not = {~b, ~a};

endmodule

<img width="910" height="222" alt="image" src="https://github.com/user-attachments/assets/5409ca76-a5c8-492b-a12f-7da1dac9cdd7" />

# Module Decleration
module top_module( 
    input [3:0] in,
    output out_and,
    output out_or,
    output out_xor
);

## Problem Statement
Build a combinational circuit with four inputs, in[3:0].

There are 3 outputs:

out_and: output of a 4-input AND gate.
out_or: output of a 4-input OR gate.
out_xor: output of a 4-input XOR gate.

## Solution
module top_module( 
    input [3:0] in,
    output out_and,
    output out_or,
    output out_xor
);
    
    assign out_and = &in;
    assign out_or  = |in;
    assign out_xor = ^in;

endmodule

<img width="742" height="250" alt="image" src="https://github.com/user-attachments/assets/9b71bcc9-f13a-4eea-bf0e-a86ad2d77928" />

# Module Decleration
module top_module (
    input [4:0] a, b, c, d, e, f,
    output [7:0] w, x, y, z );
    
## Problem Statement
Given several input vectors, concatenate them together then split them up into several output vectors. There are six 5-bit input vectors: a, b, c, d, e, and f, for a total of 30 bits of input. There are four 8-bit output vectors: w, x, y, and z, for 32 bits of output. The output should be a concatenation of the input vectors followed by two 1 bits:

## Solution
module top_module (
    input [4:0] a, b, c, d, e, f,
    output [7:0] w, x, y, z );//

    assign {w, x, y, z} = {a, b, c, d, e, f, 2'b11};

endmodule

<img width="810" height="230" alt="image" src="https://github.com/user-attachments/assets/1772f6ee-975a-45bf-85fd-fa1007b51013" />

# Module Decleration
module top_module( 
    input [7:0] in,
    output [7:0] out
);

## Problem Statement
Given an 8-bit input vector [7:0], reverse its bit ordering.

## Solution
module top_module( 
    input [7:0] in,
    output [7:0] out
);
    
    assign out = {in[0], in[1], in[2], in[3], in[4], in[5], in[6], in[7]};

endmodule

<img width="767" height="226" alt="image" src="https://github.com/user-attachments/assets/81f50fae-1b72-4550-bf5f-86b79056e17a" />

# Module Decleration
module top_module (
    input [7:0] in,
    output [31:0] out );
    
## Problem Statement
Build a circuit that sign-extends an 8-bit number to 32 bits. This requires a concatenation of 24 copies of the sign bit (i.e., replicate bit[7] 24 times) followed by the 8-bit number itself.

## Solution
module top_module (
    input [7:0] in,
    output [31:0] out );//

    assign out = { {24{in[7]}}, in };

endmodule

<img width="937" height="241" alt="image" src="https://github.com/user-attachments/assets/992a6661-60a3-4cd0-b3c2-d3456340301f" />

# Module Decleration
module top_module (
    input a, b, c, d, e,
    output [24:0] out );
    
## Problem Statement
Given five 1-bit signals (a, b, c, d, and e), compute all 25 pairwise one-bit comparisons in the 25-bit output vector. The output should be 1 if the two bits being compared are equal.

## Solution
module top_module (
    input a, b, c, d, e,
    output [24:0] out );

    assign out = ~{ {5{a}}, {5{b}}, {5{c}}, {5{d}}, {5{e}} } ^ { 5{a, b, c, d, e} };

endmodule

<img width="772" height="235" alt="image" src="https://github.com/user-attachments/assets/f963da6c-f428-4107-8a82-27696ffcdd48" />


