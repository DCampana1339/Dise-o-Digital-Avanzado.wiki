## Introducción
Verilog es un lenguaje de programación orientado a la descripción de Hardware. Es preferido a nivel de industria por encima de VHDL, a pesar de ser muy similares, la complejidad de Verilog es mucho más simple debido a que es menos restrictivo que VHDL. Para el curso, se empleará la versión de 2001 de Verilog.

## Valores de bits
Los valores en bits se representan de la forma:

X'b10_10

Donde:
* X: Longitud de bits
* b: Formato de número
* El subrayadi se ignora
* 1010: Número

### Formatos de número

| Formato | Referencia |
| b | Binario |
| d | Decimal |
| o | Octal |
| h | Hexadecimal |

### Replicar bits:
{5{1'b1}} = 5'b11111 // Formato: Replicar 5 veces el numero 1'b1

### Concatenar bits: 
{3'b0101, 2'b01} = 5'b10101 // Formato: Concatenar los numeros de izquierda a derecha

## Funciones predefinidas
Verilog posee las siguientes compuertas lógicas predefinidas, donde el primer puerto
definido es la salida.

| N-Input | Funcion |
| --- | --- |
| and | and(y, a, b, c, ...) |
| nand | nand(y, a, b, c, ...) |
| or | or(y, a, b, c, ...) |
| nor | nor(y, a, b, c, ...) |
| xor | xor(y, a, b, c, ...) |
| xnor | xnor(y, a, b, c, ...) |

| 1-Input | Funcion |
| --- | --- |
| not | and(y, a) |

## Operadores en Verliog
Existen diversos operadores en verilog utilizados para poder realizar diversas operaciones.

### Operación Aritmética Binaria
| Operación Aritmética Binaria | Operando |
| --- | --- |
| Adición | + |
| Sustracción | - |
| Multiplicación | * |
| Potenciación | ** |
| División | / |
| Resto | % |

### Operación Lógica Binaria y Reducción
| Operación Lógica Binaria y Reducción | Operando |
| --- | --- |
| Negación | ~ |
| AND | & |
| OR | \| |
| XOR | ^ |
| XNOR | ~^ |

### Operación de Relacion
| Operación de Relacion | Operando |
| --- | --- |
| Menor | < |
| Menor igual | <= |
| Igual | ==| |
| Diferente | != |
| Mayor | > |
| Mayor Igual | >= |

### Operación Lógicos (1 bit)
| Operación Lógicos (1 bit) | Operando |
| --- | --- |
| Negación Lógica | ! |
| Y Lógico | & |
| O Lógico | \|\| |

### Operación Lógica Binaria
| Operación Lógica Binaria | Operando |
| --- | --- |
| Desplazamiento Izquierda (Lógico) | << |
| Desplazamiento Derecha (Lógico) | >> |
| Desplazamiento Izquierda (Aritmético) | <<< |
| Desplazamiento Derecha (Aritmético) | >>> |

## Estructuras de Diseño

### Operador condicional
Operador condicional, es el equivalente en Verilog a la sentencia when-else de VHDL.

`(condicion_0) ? (asignacion_0) : (valor_defecto); // Basicamente es un if(condicion) {} else {}`

Esto no está limitado a un solo juego de expresiones

`(condicion_0) ? (asignacion_0) : ((condicion_1) ? (asignacion_1) : (valor_por_defecto));`

### Bloque always
Las señales que son asignadas dentro de un bloque always deben ser definidas del tipo reg. Se pueden emplear las construcciones if y case. Todas las señales que actuen en este bloque deben figurar en la lista de sensibilidad.

``` verilog
always@ (lista de sensibilidad)
begin
   (sentencias)
end
```

### Sentencia if-else

``` verilog
if (condicion_0) begin
   asignaciones_0;
end else if (condicion_1) begin
   asignaciones_1;
end
...
end else begin
   asignacion_por_defecto_n;
end
```

### Sentencia case

``` verilog
case (identificador)
   valor0: begin
              asignaciones_0;
           end
   valor1: begin
              asignaciones_1;
           end
   ...
   default: begin
              asignaciones_por_defecto;
            end
endcase
```

### Sentencia Generate

Permite que una sección del código que representa un subcircuito se repita N veces y que se pueda hacer un mapeo iterativo de los N bloques.

``` verilog
generate
   genvar i;
   for (i=valor_inicial; i<=valor_final; i=i+1)
   begin: [bandera]
      (asignaciones concurrentes);
   end
endgenerate
```

## Diseño de módulos

A continuación se presenta la estructura que debería tener un archivo de diseño.

``` verilog
// Declaracion del módulo y sus entradas
module nombre_modulo (
   // Se usa wire para las entradas y reg para las salidas
   input wire a,
   input wire b,
   ...
   output reg o,
   output reg f
);

   // Bloque always
   always@ (*) // Verilog permite obviar la lista de sensibilidad usando *
   begin
      (sentencias);
   end 

endmodule
```

### Parametrizacion de circuitos
Verilog HDL cuenta con una forma de hacer circuitos parametrizables por medio de una indicación, la misma es parameter acompañada con el símbolo #.

``` verilog
   module nombre_modulo 
      #(parameter N = 4) // Se pueden declarar multiples parametres en un mismo paréntesis, separarlos con comas.
   (
      input wire [N-1:0] a, // La longitud va desde N-1 hasta 0
      input wire [N-1:0] b,
      output reg [N-1:0] s,
      output reg [N-1:0] f

   );
```
Para el testbench en la forma de delcararlo dentro de variables es igual pero el parámetro se declara de la forma:

``` verilog
   module nombre_modulo_tb #(parameter N = 1);
```

## Interconexiones en un modelo estructural

Dentro de un módulo, se puede realizar interconexiones de componentes internamente empleando señales como `wire`

``` verilog
module nombre_modulo (
   // Se usa wire para las entradas y reg para las salidas
   input wire a,
   input wire b,
   ...
   output reg o,
   output reg f
);

   wire senal_internaA;
   wire senal_internaB;
   
   ...
endmodule
```
## Declaración de módulos internos

A continuación se presenta la estructura para acceder a un módulo desde otro en Verilog. Se demuestra el ejemplo codificando un MUX4a1 en base a 3 MUX2a1

``` verilog
// Asumir que el modulo2a1 está declarado

// Inicializar mux4a1
module mux4a1 
   #(parameter N = 4)
   (
      input wire [1:0] sel,
      input wire [N-1:0] a,
      input wire [N-1:0] b,
      input wire [N-1:0] c,
      input wire [N-1:0] d,
      output reg [N-1:0] f
   );

   wire [N-1:0] m [1:0];
   wire [N-1:0] w_in [3:0];

   assign w_in[0] = a;
   assign w_in[1] = b;
   assign w_in[2] = c;
   assign w_in[3] = d;

   generate
      genvar i;
      for (i=0; i<=1; i=i+1)
      begin u_mux2a1
         mux2a1 #(.WIDTH(N))           // Declaracion del modulo
            u_mux2a1_1 (.s(s[0]),      // Definir un nombre para el modulo
                      .a(w_in[2*i]),   // Asignar las señales
                      .b(w_in[2*i+1]),
                      .o(m[i]));
         if (i) begin
            mux2a1 #(.WIDTH(N))
               u_mux2a1_3 (.s(s[i]),
                         .a(m[i-1]),
                         .b(m[i]),
                         .o(m[o]));
         end
      end
   endgenerate
endmodule
```

Para asignar el valor a las señales en Verilog, es importante conocer en que tipo de lógica se va a programar. Existen dos tipos, la lógica combinacional y la lógica secuencial. La diferencia en usar una u otra radica únicamente en la necesidad del circuito de requerir o no memoria. 

### Lógica Combinacional

No requiere memoria. Se usa cuando la salida del circuito depende únicamente de los valores actuales de la entrada. Esta se actualiza inmediatamente tras el tiempo de retardo físico de las compuertas, el cual es mínimo.

Se sugiere usar para operaciones aritméticas directas, transformaciones de datos o ruteo de señales.

### Lógica secuencial

Usado cuando se requiere memoria. Se usa cuando la salida del circuito depende de las entradas actuales y el estado anterior. Usualmente requieren una señal de reloj para actualizarse.

Se sugiere usar para almacenar variables, contar eventos, secuenciar tareas o diseñar lógicas de control.

Para el desarrollo de ello, Verilog entrega dos métodos para declarar los valores de la señales:

### Blocking

* Es empleado para describir circuitos combinacionales
* La asignación es representada por `=`
* La asignación de la sentencia es efectuada inmediatamente

### Nonblocking

* Es empleado para describir circuitos secuenciales
* La asignación es representada por `<=`
* La asignación de la sentencia es efectuada sin bloquear el flujo del bloque (initial,
* always ) pero el valor es actualizado solo al terminar el bloque
