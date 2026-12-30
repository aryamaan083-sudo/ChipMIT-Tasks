# Module Declaration
module top_module( input in, output out );

## Problem Statement
Create a module with one input and one output that behaves like a wire.

## Solution
module top_module( input in, output out );
    
    assign out=in;

endmodule

<img width="705" height="265" alt="image" src="https://github.com/user-attachments/assets/9bbd157f-63e9-415f-b70f-6da1a5858702" />

# Module Declaration
module top_module( 
    input a,b,c,
    output w,x,y,z );
    
## Problem Statement
Create a module with 3 inputs and 4 outputs that behaves like wires that makes these connections:

a -> w
b -> x
b -> y
c -> z

## Solution
module top_module( 
    input a,b,c,
    output w,x,y,z );
    
    assign w=a;
    assign x=b;
    assign y=b;
    assign z=c;

endmodule

<img width="785" height="251" alt="image" src="https://github.com/user-attachments/assets/7c87b8ca-3689-4787-af8e-68ef894a99fc" />

# Module Decleration
module top_module( input in, output out );

## Problem Statement
Create a module that implements a NOT gate.

## Solution
module top_module( input in, output out );
    
    assign out= ~in;

endmodule

<img width="745" height="270" alt="image" src="https://github.com/user-attachments/assets/e2f441b9-fe50-4b4d-bab8-8f4ec629f6b9" />

# Module Decleration
module top_module( 
    input a, 
    input b, 
    output out );

## Problem Statement
Create a module that implements an AND gate.

## Solution
module top_module( 
    input a, 
    input b, 
    output out );
    
    assign out= a&b;

endmodule

<img width="848" height="257" alt="image" src="https://github.com/user-attachments/assets/ca3ecadf-6088-4280-b10e-389786faf781" />

# Module Decleration
module top_module( 
    input a, 
    input b, 
    output out );

## Problem Statement
Create a module that implements a NOR gate.

## Solution
module top_module( 
    input a, 
    input b, 
    output out );
    
    assign out= ~(a|b);

endmodule

<img width="905" height="308" alt="image" src="https://github.com/user-attachments/assets/dfeadeb3-2842-4d75-a4ad-03863577c746" />

# Module Decleration
module top_module( 
    input a, 
    input b, 
    output out );

## Problem Statement
Create a module that implements an XNOR gate.

## Solution
module top_module( 
    input a, 
    input b, 
    output out );
    
    assign out=~(a^b);

endmodule

<img width="853" height="237" alt="image" src="https://github.com/user-attachments/assets/0e5d58d7-cb47-4bfa-b3b3-9fb86d4486f0" />

# Module Decleration
default_nettype none
module top_module(
    input a,
    input b,
    input c,
    input d,
    output out,
    output out_n   ); 

## Problem Statement
Create two intermediate wires (named anything you want) to connect the AND and OR gates together. Note that the wire that feeds the NOT gate is really wire out, so you do not necessarily need to declare a third wire here. Notice how wires are driven by exactly one source (output of a gate), but can feed multiple inputs.

## Solution
`default_nettype none
module top_module(
    input a,
    input b,
    input c,
    input d,
    output out,
    output out_n   ); 
    
     wire w1, w2;

    assign w1 = a & b;
    assign w2 = c & d;

    assign out = w1 | w2;
    assign out_n = ~out;

endmodule

<img width="858" height="250" alt="image" src="https://github.com/user-attachments/assets/9c443e1d-8bef-4667-8f0f-07937e17663a" />

# Module Decleration
module top_module ( 
    input p1a, p1b, p1c, p1d, p1e, p1f,
    output p1y,
    input p2a, p2b, p2c, p2d,
    output p2y );
    
## Problem Statement
Create a module with the same functionality as the 7458 chip

## Solution
module top_module ( 
    input p1a, p1b, p1c, p1d, p1e, p1f,
    output p1y,
    input p2a, p2b, p2c, p2d,
    output p2y );
    
    assign p1y = (p1a & p1b & p1c) | (p1d & p1e & p1f);
    assign p2y = (p2a & p2b) | (p2c & p2d);


endmodule

<img width="693" height="218" alt="image" src="https://github.com/user-attachments/assets/089d339b-cf91-4d21-933d-8a99c465144b" />




