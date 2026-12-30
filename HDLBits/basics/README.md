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
