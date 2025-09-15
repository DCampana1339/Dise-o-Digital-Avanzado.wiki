En esta sección se verán dispositivos lógicos básicos usados en el curso, su programación de forma parametizable y comentada. Se incluye el concepto de este mismo, testbench y simulación. Todo en lenguaje de programación Verilog. Además, se incluye la lógica tras cada componente para repasar y entender mejor cada concepto.

# Multiplexor
Un multiplexor es un circuito que selecciona señales que serán transmitidas a la salida. El circuito posee 2^n entradas y un selector de n bits (entradas) que permite seleccionar cual de las entradas será transmitida a la salida.

<img width="1626" height="525" alt="image" src="https://github.com/user-attachments/assets/33c7270f-0029-42b1-b182-4cb94e6e13ab" />

Se pueden diseñar multiplexores mayores a 2 variables usando multiplexores de pequeñas variables de la siguiente forma:

<img width="558" height="400" alt="image" src="https://github.com/user-attachments/assets/d676d86d-2813-4871-bd92-7d654785201f" />

Esto se puede usar para evitar hacer una programación compleja o pesada con condicionales de múltiples casos, lo que puede ser pesado para el programa.

## Mux2a1

Es el multiplexor más básico, solo posee dos entradas, una salida y se puede diseñar fácilmente con una sentencia if-else o case. 
IMPORTANTE: Declarar siempre el default. De lo contrario se generarán latches.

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

## Mux4a1

### Diseño
``` verilog
module mux4a1
  #(parameter WIDTH = 4)
 (
  input [1:0] sel, // Selector
  input [WIDTH-1:0] a,
  input [WIDTH-1:0] b,
  input [WIDTH-1:0] c,
  input [WIDTH-1:0] d,
  output reg [WIDTH-1:0] f  // Salida
);
  
  always @(*)
    begin
      case(sel)
        0:       f = a;
        1:       f = b;
        2:       f = c;
        default: f = d;
      endcase
    end
endmodule
```

### Testbench
``` verilog
`timescale 1 ns / 1 ns

module mux4a1_tb
  #(parameter WIDTH = 4);
  reg [1:0] sel_tb;
  reg [WIDTH-1:0] a_tb;
  reg [WIDTH-1:0] b_tb;
  reg [WIDTH-1:0] c_tb;
  reg [WIDTH-1:0] d_tb;
  wire [WIDTH-1:0] f_tb;
  
  localparam integer PERIOD = 10;
  integer i;
  
  mux4a1 duv(
    .a (a_tb),
    .b (b_tb),
    .c (c_tb),
    .d (d_tb),
    .sel (sel_tb),
    .f (f_tb)
  );
  
  initial
    begin
      a_tb = 5;
      b_tb = 7;
      c_tb = 9;
      d_tb = 11;
      $dumpfile("dump.vcd");
      $dumpvars(1,mux4a1_tb);    
      $display("Running testbench");
      
      for (i=0; i<=3; i=i+1) begin
        sel_tb = i;
        # PERIOD;
      end
      
      $display("TEST PASSED");
      $stop;
    end
endmodule
```