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

    

## Problem Statement    




