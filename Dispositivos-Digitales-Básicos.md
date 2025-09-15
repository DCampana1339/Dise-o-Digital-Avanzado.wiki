En esta sección se verán dispositivos lógicos básicos usados en el curso, su programación de forma parametizable y comentada. Se incluye el concepto de este mismo, testbench y simulación. Todo en lenguaje de programación Verilog. Además, se incluye la lógica tras cada componente para repasar y entender mejor cada concepto.

# Multiplexor
## Mux2a1
### Diseño
``` verilog
module mux2a1 (
  input wire s,
  input wire [3:0] a,
  input wire [3:0] b,
  output reg [3:0] o
);
  
   always @(*)
   begin
     case (s)
       0:       o = a;
       default: o = b;
     endcase
   end
endmodule
```
### Testbench

``` verilog
`timescale 1 ns / 1 ns

module mux2a1_tb();
  reg a;
  reg b;
  reg s;
  wire o;
  
  localparam integer PERIOD = 10;
  integer i;
  
  mux2a1 duv(
    .a(a),
    .b(b),
    .o(o),
    .s(s)
  );
  
  initial
    begin
      $dumpfile("dump.vcd");
      $dumpvars(1,mux2a1_tb);   
      $display("Running testbench");
      
      for (i=0; i<=7; i=i+1) begin
        {s, b, a} = i;
        # PERIOD;
      end
      
      $display ("Test passed");
      $stop;
      
    end
endmodule  
```