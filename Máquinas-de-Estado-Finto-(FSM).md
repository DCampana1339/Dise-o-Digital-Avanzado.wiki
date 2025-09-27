Una FSM genérica posee la siguiente estructura:
   Función del estado siguiente: Dada por una función (g) de transformación condicional.
   Estado presente: Provista por una función de memoria.
   Función del salida: Regida por una función (f) de transformación combinacional.

### Construcción en Verilog

Función del estado siguiente: Por medio de una construcción _always_ combinacional.

Estado presente: Por medio de una construcción _always_ secuencial (Registros).

Función del salida: Por medio de una construcción _always_ combinacional.

### Tipos de FSM
**Mealy**: La salida depende de la entrada y el estado actual. z = f(x, y).

**Moore**: La salida depende solamente del estado actual : z = f(y).

Las FSM Mealy presentan un problema de glitches debido a una variación en las entradas se traduce en una variación en las salidas. Se puede resolver registrando las salidas. A pesar de ello, presenta cierta ventaja sobre las FSM tipo Moore al requerir menos estados.

### Codificación de FSM

La codificación preferida en FPGA es de tipo _One Hot_, donde se requiere:
> Número de estados = Número de Flip Flops

``` verilog
module fsm
(
   input reset_n,
   input clk,
   input entrada,
   output salida
)

// Codificacion de estados
// Se asignan los valores de los estados de la FSM
localparam [2:0] st0 = 3'b000;
localparam [2:0] st1 = 3'b000;
localparam [2:0] st2 = 3'b000;
...

// Cantidad de bits segun configuracion de estados
// Definición de señales del tipo estado
reg [2:0] state_next;
reg [2:0] state_reg;

// Logica secuencial
always @(posedge(clk), negedge(reset_n))
begin : FSM_SEQ
   if (!reset_n)
      state_reg <= st0;
   else
      state_reg <= state_next;
end

// Logica combinacional 
// Estado siguiente
always @(state_reg.entrada)
begin: FSM_NEXTSTATE
   case (state_reg)
      st0 : begin
         if (entrada == )
            state_next = st1;
         else
            state_next = st0;
         end
      st1 : begin
         if (entrada == )
            state_next = st2;
         else
            state_next = st1;
         end
      ...
   endcase
end

// Logica combinacional salida
always @(state_reg.entrada)
begin: FSM_OUTPUTS
   case (state_reg)
      st0 : begin
         if (entrada == )
            salida = ;
         else
            salida = ;
         end
      ...
   endcase
end

```