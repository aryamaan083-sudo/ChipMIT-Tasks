# Module Decleration
module top_module ( input a, input b, output out );

## Problem Statement
In this exercise, create one instance of module mod_a, then connect the module's three pins (in1, in2, and out) to your top-level module's three ports (wires a, b, and out). The module mod_a is provided for you — you must instantiate it.

## Solution
module top_module ( input a, input b, output out );
    
    mod_a instance1 ( 
        .in1(a), 
        .in2(b), 
        .out(out) 
    );

endmodule

<img width="898" height="245" alt="image" src="https://github.com/user-attachments/assets/1d85601f-b8b9-4f26-908c-36ae464cd4a7" />

# Module Decleration
module top_module ( 
    input a, 
    input b, 
    input c,
    input d,
    output out1,
    output out2
);

## Problem Statement
You are given a module named mod_a that has 2 outputs and 4 inputs, in that order. You must connect the 6 ports by position to your top-level module's ports out1, out2, a, b, c, and d, in that order.

You are given the following module:

module mod_a ( output, output, input, input, input, input );

## Solution
module top_module ( 
    input a, 
    input b, 
    input c,
    input d,
    output out1,
    output out2
);
    
    mod_a instance1 ( out1, out2, a, b, c, d );

endmodule

<img width="843" height="221" alt="image" src="https://github.com/user-attachments/assets/d9d81808-720d-40a5-ac43-de4dc95bc48f" />

# Module Decleration
module top_module ( 
    input a, 
    input b, 
    input c,
    input d,
    output out1,
    output out2
);

## Problem Statement
You are given a module named mod_a that has 2 outputs and 4 inputs, in some order. You must connect the 6 ports by name to your top-level module's ports:

Port in mod_a	Port in top_module
output out1	out1
output out2	out2
input in1	a
input in2	b
input in3	c
input in4	d
You are given the following module:

module mod_a ( output out1, output out2, input in1, input in2, input in3, input in4);

## Solution
module top_module ( 
    input a, 
    input b, 
    input c,
    input d,
    output out1,
    output out2
);
    
    mod_a instance1 (.out1(out1),
        .out2(out2),
        .in1(a),
        .in2(b),
        .in3(c),
        .in4(d));

endmodule

<img width="1031" height="217" alt="image" src="https://github.com/user-attachments/assets/1a2d0762-b997-4582-b990-43a8cecbbdb5" />

# Module Decleration
module top_module ( input clk, input d, output q );

## Problem Statement
You are given a module my_dff with two inputs and one output (that implements a D flip-flop). Instantiate three of them, then chain them together to make a shift register of length 3. The clk port needs to be connected to all instances.

The module provided to you is: module my_dff ( input clk, input d, output q );

## Solution
module top_module ( input clk, input d, output q );
    
    wire q1, q2;
    my_dff dff1 ( .clk(clk), .d(d),  .q(q1) );
    my_dff dff2 ( .clk(clk), .d(q1), .q(q2) );
    my_dff dff3 ( .clk(clk), .d(q2), .q(q)  );

endmodule

<img width="872" height="235" alt="image" src="https://github.com/user-attachments/assets/e965fba5-6908-41d7-a2f5-4ed7e3c44467" />

# Module Decleration
module top_module ( 
    input clk, 
    input [7:0] d, 
    input [1:0] sel, 
    output [7:0] q 
);

## Problem Statement
You are given a module my_dff8 with two inputs and one output (that implements a set of 8 D flip-flops). Instantiate three of them, then chain them together to make a 8-bit wide shift register of length 3. In addition, create a 4-to-1 multiplexer (not provided) that chooses what to output depending on sel[1:0]: The value at the input d, after the first, after the second, or after the third D flip-flop. (Essentially, sel selects how many cycles to delay the input, from zero to three clock cycles.)

The module provided to you is: module my_dff8 ( input clk, input [7:0] d, output [7:0] q );

## Solution
module top_module ( 
    input clk, 
    input [7:0] d, 
    input [1:0] sel, 
    output [7:0] q 
);
   
        wire [7:0] q1, q2, q3;

    my_dff8 dff1 ( .clk(clk), .d(d),  .q(q1) );
    my_dff8 dff2 ( .clk(clk), .d(q1), .q(q2) );
    my_dff8 dff3 ( .clk(clk), .d(q2), .q(q3) );

    always @(*) begin
        case (sel)
            2'b00: q = d;
            2'b01: q = q1;
            2'b10: q = q2;
            2'b11: q = q3;
            default: q = 8'b0;
        endcase
    end

endmodule

<img width="938" height="222" alt="image" src="https://github.com/user-attachments/assets/8caa928e-3eea-43d6-89e5-81131a9b9c16" />

# Module Decleration
module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);

## Problem Statement
You are given a module add16 that performs a 16-bit addition. Instantiate two of them to create a 32-bit adder. One add16 module computes the lower 16 bits of the addition result, while the second add16 module computes the upper 16 bits of the result, after receiving the carry-out from the first adder. Your 32-bit adder does not need to handle carry-in (assume 0) or carry-out (ignored), but the internal modules need to in order to function correctly. (In other words, the add16 module performs 16-bit a + b + cin, while your module performs 32-bit a + b).

Connect the modules together as shown in the diagram below. The provided module add16 has the following declaration:

module add16 ( input[15:0] a, input[15:0] b, input cin, output[15:0] sum, output cout );

## Solution
module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);
    
    wire cout_low;

    add16 low_adder (
        .a(a[15:0]),
        .b(b[15:0]),
        .cin(1'b0),
        .sum(sum[15:0]),
        .cout(cout_low)
    );

    add16 high_adder (
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(cout_low),
        .sum(sum[31:16]),
        .cout()
    );

endmodule

<img width="841" height="240" alt="image" src="https://github.com/user-attachments/assets/0488842a-d3dc-495e-8472-d4c5dccc2481" />

# Module Decleration
module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);

## Problem Statement
ou are given a module add16 that performs a 16-bit addition. You must instantiate two of them to create a 32-bit adder. One add16 module computes the lower 16 bits of the addition result, while the second add16 module computes the upper 16 bits of the result. Your 32-bit adder does not need to handle carry-in (assume 0) or carry-out (ignored).

Connect the add16 modules together as shown in the diagram below. The provided module add16 has the following declaration:

module add16 ( input[15:0] a, input[15:0] b, input cin, output[15:0] sum, output cout );

Within each add16, 16 full adders (module add1, not provided) are instantiated to actually perform the addition. You must write the full adder module that has the following declaration:

module add1 ( input a, input b, input cin, output sum, output cout );

## Solution
module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);
    
     wire cout_low;

    add16 low_adder (
        .a(a[15:0]),
        .b(b[15:0]),
        .cin(1'b0),
        .sum(sum[15:0]),
        .cout(cout_low)
    );

    add16 high_adder (
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(cout_low),
        .sum(sum[31:16]),
        .cout()
    );

endmodule

module add1 ( input a, input b, input cin,   output sum, output cout );
    
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (a & cin) | (b & cin);
    


endmodule

<img width="1013" height="232" alt="image" src="https://github.com/user-attachments/assets/4f2799ad-8b2e-4074-b9d5-15a884cb1d82" />

# Module Decleration
module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);

## Problem Statement
In this exercise, you are provided with the same module add16 as the previous exercise, which adds two 16-bit numbers with carry-in and produces a carry-out and 16-bit sum. You must instantiate three of these to build the carry-select adder, using your own 16-bit 2-to-1 multiplexer.

Connect the modules together as shown in the diagram below. The provided module add16 has the following declaration:

module add16 ( input[15:0] a, input[15:0] b, input cin, output[15:0] sum, output cout );

## Solution
module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);
    
    wire        cout0;
    wire [15:0] sum_c0;
    wire [15:0] sum_c1;

    add16 low_adder (
        .a(a[15:0]),
        .b(b[15:0]),
        .cin(1'b0),
        .sum(sum[15:0]),
        .cout(cout0)
    );

    add16 high_adder_c0 (
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(1'b0),
        .sum(sum_c0),
        .cout()
    );

    add16 high_adder_c1 (
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(1'b1),
        .sum(sum_c1),
        .cout()
    );

    assign sum[31:16] = cout0 ? sum_c1 : sum_c0;

endmodule

<img width="1006" height="241" alt="image" src="https://github.com/user-attachments/assets/b2dd7507-7e8e-41aa-afd3-e09938346f38" />

# Module Decleration
module top_module(
    input [31:0] a,
    input [31:0] b,
    input sub,
    output [31:0] sum
);

## Problem Statement
You are provided with a 16-bit adder module, which you need to instantiate twice:

module add16 ( input[15:0] a, input[15:0] b, input cin, output[15:0] sum, output cout );

Use a 32-bit wide XOR gate to invert the b input whenever sub is 1. (This can also be viewed as b[31:0] XORed with sub replicated 32 times. See replication operator.). Also connect the sub input to the carry-in of the adder.

## Solution
module top_module(
    input [31:0] a,
    input [31:0] b,
    input sub,
    output [31:0] sum
);
    
    wire [31:0] b_xor;
    wire        cout_low;

    assign b_xor = b ^ {32{sub}};

    add16 low_adder (
        .a(a[15:0]),
        .b(b_xor[15:0]),
        .cin(sub),
        .sum(sum[15:0]),
        .cout(cout_low)
    );

    add16 high_adder (
        .a(a[31:16]),
        .b(b_xor[31:16]),
        .cin(cout_low),
        .sum(sum[31:16]),
        .cout()
    );

endmodule

<img width="925" height="222" alt="image" src="https://github.com/user-attachments/assets/0abe7c52-6b1f-494b-a1ee-fcf7c4007615" />




   
   
