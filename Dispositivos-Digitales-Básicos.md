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

## Mux16a1

Elaborado a partir de 5 MUX4a1. Se ve el codigo a continuación.

### Diseño

``` verilog

module mux4a1
  #(parameter N = 5)
 (
   input wire [1:0] sel, // Selector
   input wire [N-1:0] a,
   input wire [N-1:0] b,
   input wire [N-1:0] c,
   input wire [N-1:0] d,
   output reg [N-1:0] f  // Salida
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

module mux16a1
  #(parameter N = 5)
(
   input [3:0] sel, // Selector
   // Entradas
  input [N-1:0] a, b, c, d,
  input [N-1:0] e, f, g, h,
  input [N-1:0] i, j, k ,l,
  input [N-1:0] m, n, o, p,
  output reg [N-1:0] f_out  // Salida
);
  
  // Variables intermedias
  // Representan las salidas de los mux0, 1, 2, 3
  wire [N-1:0] out_0, out_1, out_2, out_3;
  
  mux4a1 #(.WIDTH(N)) mux0 (
    // Selector
    .sel (sel[1:0]),
    // Entadas
    .a (a), .b (b), .c (c), .d (d),
    // Salidas
    .f (out_0)
  );
  
  mux4a1 #(.WIDTH(N)) mux1 (
    // Selector
    .sel (sel[1:0]),
    // Entadas
    .a (e), .b (f), .c (g), .d (h),
    // Salidas
    .f (out_1)
  );
  
  mux4a1 #(.WIDTH(N)) mux2 (
    // Selector
    .sel (sel[1:0]),
    // Entadas
    .a (i), .b (j), .c (k), .d (l),
    // Salidas
    .f (out_2)
  );
  
  mux4a1 #(.WIDTH(N)) mux3 (
    // Selector
    .sel (sel[1:0]),
    // Entadas
    .a (m), .b (n), .c (o), .d (p),
    // Salidas
    .f (out_3)
  );
  
  mux4a1 #(.WIDTH(N)) muxO (
    // Selector
    .sel (sel[3:2]),
    // Entadas
    .a (out_0), .b (out_1), .c (out_2), .d (out_3),
    // Salidas
    .f (f_out)
  );
  
endmodule
```

### Testbench
``` verilog
`timescale 1ns / 1ns

module mux16a1_tb
  #(parameter N=5);
  
  localparam PERIOD = 10;
  integer i, j;
  
  // Selector
  reg [3:0] sel_tb;
  // Entradas
  reg [N-1:0] a_tb, b_tb, c_tb, d_tb;
  reg [N-1:0] e_tb, f_tb, g_tb, h_tb;
  reg [N-1:0] i_tb, j_tb, k_tb, l_tb;
  reg [N-1:0] m_tb, n_tb, o_tb, p_tb;
  // Salida
  wire [N-1:0] f_out_tb;
  
  mux16a1 #(.WIDTH(N)) duv (
    .sel (sel_tb),
    .a (a_tb), .b (b_tb), .c (c_tb), .d (d_tb),
    .e (e_tb), .f (f_tb), .g (g_tb), .h (h_tb),
    .i (i_tb), .j (j_tb), .k (k_tb), .l (l_tb),
    .m (m_tb), .n (n_tb), .o (o_tb), .p (p_tb),
    .f_out (f_out_tb)
  );
  
 // Iniciar simulacion
initial begin
  $dumpfile("dump.vcd");
  $dumpvars(0, mux16a1_tb, sel_tb, a_tb, b_tb, c_tb, d_tb, e_tb, f_tb, g_tb, h_tb, 
           i_tb, j_tb, k_tb, l_tb, m_tb, n_tb, o_tb, p_tb, f_out_tb);
  $display("Running testbench");

  for (i = 0; i <= 5; i = i + 1) begin
    a_tb = $random();
    b_tb = $random();
    c_tb = $random();
    d_tb = $random();
    e_tb = $random();
    f_tb = $random();
    g_tb = $random();
    h_tb = $random();
    i_tb = $random();
    j_tb = $random();
    k_tb = $random();
    l_tb = $random();
    m_tb = $random();
    n_tb = $random();
    o_tb = $random();
    p_tb = $random();

    // Mostrar valores
    $display("i = %d, sel = %b, a = %b, f_out = %b", i_tb, sel_tb, a_tb, f_out_tb);

    for (j = 0; j <= 15; j = j + 1) begin
      sel_tb = j;
      #PERIOD;
    end
  end
  $stop;
 end
endmodule
```

# Adder y Fulladder

Un Fulladder o Sumador Completo, es un circuito encargado de realizar una suma entre dos entradas de un bit A y B, y un acarreo de alguna suma anterior (Usualmente si es el primero se inicia en 0). Y da como resultado la suma entre A y B más el acarreo resultante, que puede ser uno o cero.

<img width="500" height="177" alt="image" src="https://github.com/user-attachments/assets/52388c11-4d23-4646-82ea-8e1034479772" />

<table>
  <thead>
    <tr>
      <th colspan="3" align="center">entradas</th>
      <th align="center">Acarreo</th>
      <th align="center">Suma</th>
    </tr>
    <tr>
      <th align="center">Cin</th>
      <th align="center">A</th>
      <th align="center">B</th>
      <th align="center">Cout</th>
      <th align="center">S</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">0</td></tr>
    <tr><td align="center">0</td><td align="center">0</td><td align="center">1</td><td align="center">0</td><td align="center">1</td></tr>
    <tr><td align="center">0</td><td align="center">1</td><td align="center">0</td><td align="center">0</td><td align="center">1</td></tr>
    <tr><td align="center">0</td><td align="center">1</td><td align="center">1</td><td align="center">1</td><td align="center">0</td></tr>
    <tr><td align="center">1</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">1</td></tr>
    <tr><td align="center">1</td><td align="center">0</td><td align="center">1</td><td align="center">1</td><td align="center">0</td></tr>
    <tr><td align="center">1</td><td align="center">1</td><td align="center">0</td><td align="center">1</td><td align="center">0</td></tr>
    <tr><td align="center">1</td><td align="center">1</td><td align="center">1</td><td align="center">1</td><td align="center">1</td></tr>
  </tbody>
</table>

Si se desease hacer sumas de un número de más de un bit, lo ideal es que se usen múltiples fulladders según la cantidad de bits solicitada. A este nuevo circuito se le conoce como adder.

<img width="716" height="198" alt="image" src="https://github.com/user-attachments/assets/3520603e-f4d0-4f8d-b386-112d37b1e479" />

## Fulladder básico

Es el concepto básico del fulladder, se usan las entradas a, b, c_in, y las salidas c_out y s. 

### Diseño
``` verilog
module fulladder (
	input a,
	input b,
	input c_in,
	output sum,
	output c_out
);

	assign sum = (a ^ b) ^ c_in; // (a xor b) xor c_in
	assign c_out = (a & b) | (a & c_in) | (b & c_in); // (a and b) or (a and c_in) or (b and c_in)

endmodule
```
### Testbench
``` verilog
`timescale 1 ns / 1 ns

module fulladder_tb();
	localparam integer PERIOD = 10;
	
	reg a_tb;
	reg b_tb;
	reg c_in_tb;
	wire sum_tb;
	wire c_out_tb;
	
	integer i;
	
	fulladder duv(
		.a(a_tb),
		.b(b_tb),
		.c_in(c_in_tb),
		.sum(sum_tb),
		.c_out(c_out_tb)
	);
	
	initial
	begin
		$display("Initiating Test Bench...");
		for (i=0; i<=7; i=i+1) begin
			{c_in_tb, a_tb, b_tb} = i;
			# PERIOD;
		end
		$display("Test finish");
		$stop;
	end
	
endmodule
```

## Adder 4 bits

Circuito el cual combina multiples fulladders para poder sumar un número de 4 bits.

<img width="731" height="157" alt="image" src="https://github.com/user-attachments/assets/87ade31a-473a-4015-81a7-4a1b9b439ffa" />

### Diseño
``` verilog
module adder_gen (
	input c_in,
	input [3:0] a,
	input [3:0] b,
	output [3:0] sum,
	output c_out
);

	wire [4:0] c_int;
	
	assign c_int[0] = c_in;
	assign c_out = c_int[4];
	
	generate
		genvar i;
		for (i=0; i<=3; i=i+1)
		begin: fa
			fulladder u0_fa(
				.c_in(c_int[i]), .a(a[i]), .b(b[i]),
				.sum(sum[i]), .c_out(c_int[i+1])
			);
		end
	endgenerate
endmodule
```

### Testbench
``` verilog
`timescale 1 ns/1 ns

module adder_tb();

	localparam PERIOD = 10;
	
	reg c_in_tb;
	reg [3:0] a_tb;
	reg [3:0] b_tb;
	
	wire [3:0] sum_tb;
	wire c_out_tb;
	
	adder duv(
		.c_in(c_in_tb),
		.a(a_tb),
		.b(b_tb),
		.sum(sum_tb),
		.c_out(c_out_tb)
	);
	
	initial begin
	
		// First operation
		// 6 + 7 + 0
		a_tb = 4'b0110;
		b_tb = 4'b0111;
		c_in_tb = 1'b0;
		
		# (5*PERIOD);
		
		// Second operation
		// 3 + 2 + 1
		a_tb = 3;
		b_tb = 2;
		c_in_tb = 1;
		
		# (5*PERIOD);
		
		// Two random operations
		a_tb = $random();
		b_tb = $random();
		c_in_tb = $random();
		
		# (5*PERIOD);
		
		a_tb = $random();
		b_tb = $random();
		c_in_tb = $random();
		
		# (5*PERIOD);
		
		$stop();
	
	end
	
endmodule
```

# Flip Flop

Un Flip Flop es un circuito el cual es capaz de guardar un bit de memoria a partir del cambio de un ciclo de reloj. Se puede decidir si ocurre en la subida o en la bajada de este mismo. El Flip Flop guardará el bit del dato que se encuentre en la entrada. 

Para este circuito se poseen las entradas:
* **reset_n:** Entrada que permite borrar la memoria, si en algún momento esta se activa, la salida pasa automáticamente a valer 0.
* **set_n:** Entrada que enciende el Flip Flop y permite que se guarde el bit que se encuentre en la entrada.
* **clk:** Reloj del Flip Flop, que permite que el Flip Flop funcione cuando detecte un flanco de subida.
* **D:** Bit que contiene el valor para que guarde el Flip Flop.

Y las siguientes salidas:
* **Q:** Salida principal. Representa el valor que el Flip Flop tiene guardado. Esta corresponde al valor de la señal D al momento de la subida del último ciclo de reloj.
* **QN:** Salida invertida. Representa el valor negado que el Flip Flop tiene guardado. Esta corresponde al valor de la señal D al momento de la subida del último ciclo de reloj.

### Diseño
``` verilog
module ff_d (
	input reset_n,
	input set_n,
	input clk,
	input d,
	output reg q,
	output reg qn
);

always @(posedge(clk), negedge(reset_n), negedge(set_n))

	begin
		if (!reset_n) begin
			q <= 0;
			qn <= 1;
		end else if (!set_n) begin
			q <= 1;
			qn <= 0;
		end else begin
			q <= d;
			qn <= ~d; 
		end
	end

endmodule
```

### Testbench
``` verilog
`timescale 1 ns / 1 ns

module ff_d_tb ();

	localparam integer PERIOD = 10;

	reg reset_n_tb;
	reg set_n_tb;
	reg clk_tb;
	reg d_tb;
	wire q_tb;
	wire qn_tb;
	
	ff_d duv(
		.reset_n(reset_n_tb),
		.set_n(set_n_tb),
		.clk(clk_tb),
		.d(d_tb),
		.q(q_tb),
		.qn(qn_tb)
	);
	
	initial begin
		clk_tb = 0;
		forever #(PERIOD/2) clk_tb = ~clk_tb;
	end
	
	initial begin
		// Initialize inputs
		reset_n_tb = 0;
		set_n_tb = 0;
		d_tb = 1;
		
		# (2*PERIOD);
		
		reset_n_tb = 1;
		set_n_tb = 0;
		d_tb = 0;
		
		# (2*PERIOD);
		
		reset_n_tb = 0;
		set_n_tb = 1;
		d_tb = 1;
		
		# (2*PERIOD);
		
		reset_n_tb = 1;
		set_n_tb = 1;
		d_tb = 0;
		
		# (2*PERIOD);
		
		d_tb = 1;
		
		# (2*PERIOD);
		
		d_tb = 0;
		
		# (2*PERIOD);
		
		$stop;
	end
	
endmodule
```

# Registros Tipo D
Un registro tipo D es un conjunto de Flip Flops capaces de almacenar entradas de n_bits.

### Diseño
``` verilog
module reg_d 
#(parameter WIDTH = 5)
(
	input reset_n,
	input set_n,
	input clk,
	input [WIDTH-1:0] d,
	output reg [WIDTH-1:0] q,
	output reg [WIDTH-1:0] q_n
	
);

	always @(posedge(clk), negedge(reset_n), negedge(set_n))
	begin
		if (!reset_n) begin
			q <= 0;
			q_n <= 1;
		end else if (!set_n) begin
			q <= 1;
			q_n <= 0;
		end else begin
			q <= d;
			q_n <= ~d;
		end
	end

endmodule
```

### Testbench
``` verilog
`timescale 1 ns / 1 ns

module reg_d_tb #(parameter WIDTH = 5);
	
	localparam integer PERIOD = 10;
	
	reg clk_tb;
	reg reset_n_tb;
	reg set_n_tb;
	reg [WIDTH-1:0] d_tb;
	wire [WIDTH-1:0] q_tb;
	wire [WIDTH-1:0] q_n_tb;
	
	integer i;
	
	reg_d #(.WIDTH(WIDTH)) duv
	(
		.clk(clk_tb),
		.reset_n(reset_n_tb),
		.set_n(set_n_tb),
		.d(d_tb),
		.q(q_tb),
		.q_n(q_n_tb)
	);
	
	initial begin
		clk_tb = 0;
		forever #(PERIOD/2) clk_tb = ~clk_tb;
	end
	
	initial begin
		reset_n_tb = 0;
		set_n_tb = 0;
		d_tb = 0;
		i = 0;
		#(2*PERIOD);
		
		reset_n_tb = 1;
		set_n_tb = 0;
		#(2*PERIOD);
		
		reset_n_tb = 0;
		set_n_tb = 1;
		#(2*PERIOD);
		
		reset_n_tb = 1;
		set_n_tb = 1;
		
		
		for (i=0; i<=7; i=i+1)
		begin
			d_tb = 1+($random()%30);
			#(PERIOD);
		end
		
		$stop();
		
	end
endmodule
```

Es importante resaltar que tanto los Flip Flops como los registros ayudan mucho para la lógica combinacional. Estos circuitos permiten que se pueda fijar los retardos presentes entre diferentes etapas combinacionales, permitiendo que se registren salidas y se accedan de forma individual por cada etapa. En cada flanco de reloj, las salidas resultantes de un bloque combinacional se guardan (registran) físicamente en estos componentes. Al retener esta información, la siguiente etapa combinacional recibe datos estables y aislados para procesarlos durante el próximo ciclo de reloj, mientras la etapa anterior ya está recibiendo un nuevo conjunto de datos