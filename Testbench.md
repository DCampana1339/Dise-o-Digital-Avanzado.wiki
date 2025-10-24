Es un Ambiente de Verificación sencillo que se basa en la inspección visual de la respuesta del DUV ante estímulos.

<img width="1219" height="368" alt="image" src="https://github.com/user-attachments/assets/b26ba56b-d7be-4aaf-b178-97e9a2f54b8c" />

La estructura para programar un testbench se presenta a continuación:

``` verilog
`timescale 1ns / 1ns // Linea obligatoria y muy importante al inicio del TB

module nombre_modulo_tb(); // El testbench no requiere declarar puertos, dado que es simulación computacional 

   localparam integer PERIOD = 10; // Esto equivale a un periodo de 10 ns, para tener un tiempo de paso entre los estímulos

   reg a_tb;  // Señales a ser conectadas al circuito a verificar (DUV: Design Under Verification)
   reg b_tb;  // En este caso es al reves que en el design
   ...
   wire s_tb; // Se usa reg para las entradas y
   wire f_tb; // wire para las salidas

   nombre_modulo duv( // Forma de mapear  el circuito a las señales generadas por el testbench
      .a (a_tb),      // También se conecta las salidas del circuito (S_TB y C_TB) para validar su comportamiento.
      .b (b_tb),
      ...
      .s (s_tb),
      .f (f_tb)
   );

   initial
   begin

      $dumpfile("dump.vcd");                                                   // Crear archivo dump para visualizar señales
      $dumpvars(0, mux16a1_tb, nombre_modulo_tb, a_tb, b_tb, ..., s_tb, f_tb); // Asignar las señales al archivo
      $display("Running testbench");                                           // Imprimir en terminal

      (indicaciones_para_simulacion)

      $display("TEST PASSED");  // Imprimir en terminal
      $stop;                    // Parar simulación
   end
endmodule
```

Cabe resaltar, que en vez de el comando `$stop` se puede usar `$finish`. La diferencia radica en que `$stop` no cierra el ModelSIM al final, mientras que `$finish` si lo intenta.

## Verificacion de Circuitos

Para poder verificar el correcto funcionamiento de los circuitos formados, se hará uso de módulos que permitan realizar este proceso. Estos módulos pueden ser declarados en archivos aparte y ser declarados en el Testbench.

### Task
Una tarea es un módulo que puede tener muchos argumentos, pero no retorna ningún valor. Sin ebmargo, puede tener múltiples argumentos de salida. Se presenta su estructura:

``` verilog
task TASK_NAME(inputs, outputs);
   begin
      // actions
   end
endtask
```

### Function 
Una función es un módulo que puede tener muchos argumentos de entrada, pero un único valor de salida. Retorna un valor. Se presenta su estructura:

``` verilog
function (type function output) FUNCTION_NAME(inputs);
   begin
      // actions
   end
endfunction
```