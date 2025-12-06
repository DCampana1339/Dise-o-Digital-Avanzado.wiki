Los circuitos basados en Flip Flops (FF) cumplen con ciertos parámetros:
* **tSETUP (tsu):** Es el tiempo en el que se debe encontrar estable la señal D antes del flanco de subida de la señal de reloj. 
* **tHOLD (th):** Es el tiempo en el que se debe encontrar estable la señal D después del flanco de subida de la señal de reloj.

Una falla de sincronización ocurre cuando no se respetan los tiempos tsu y th. Lo cual ocurre comúnmente cuando una señal producida en un dominio de reloj es utilizada por otro dominio de reloj. Si ocurre esto, el valor que registra el FF no estará definido.

Como una solución ante ello, se emplea un método de sincronización llamado double flops.

El tiempo medio entre fallas se calcula de la siguiente forma:

$$
MTBF = e^{-C2*tMET} * C1 * Fc * Fd
$$

Donde:
* **tMET** = Tiempo en el que el circuito sale de la metaestabilidad
* **Fc** = Frecuencia de reloj
* **Fd** = Frecuencia de reloj del dato
* **C1** = Constante que representa la metaestabilidad respecto de la ventana de tiempo
de setup
* **C2** = Constante que representa la velocidad con la que la condición de
metaestabilidad es resuelta

## FIFO
Una FIFO es una memoria en la cual lo primero que se escribe es lo primero que se lee (First In First Out). La FIFO resuelve el problema que existe para sincronizar datos al haber diferente tasa de transmisión y recepción de datos. Si la FIFO posee dos dominios de reloj, se le denomina FIFO asíncrona; de lo contrario, se le denomina FIFO síncrona.

Una FIFO no tiene un buffer infinito. No puede escribir más hasta que el mismo comience a liberarse a través de operaciones de lectura.

El esquema de una FIFO se observa a continuación:
<img width="478" height="302" alt="image" src="https://github.com/user-attachments/assets/bc36167a-c7f6-404a-9f17-5d869bcb0a74" />

### Puntos básicos:
* Los datos guardados están en términos de bytes o palabras.
* El primer dato escrito es el primero en ser leído.
* Al ser un tipo de memoria, necesita dirección para escritura y dirección para lectura.
* Estas direcciones son punteros.
* El puntero de escritura siempre apunta a la próxima dirección de memoria vacía.
* El puntero de lectura apunta a la posición en la que está el dato a leer.

### Regla para escribir en la FIFO
Si la FIFO no está llena, por lo menos hay una posición libre para escribir.
La señal FULL indica si la FIFO está llena o no.

### Regla para leer la FIFO
Si la FIFO no está vacía, por lo menos se tendrá una posición escrita para leer.
La señal EMPTY indica si la FIFO está vacía o no.

Escritura de la FIFO:

<img width="714" height="197" alt="image" src="https://github.com/user-attachments/assets/b6a6d848-7168-4e5c-9b20-092806de2787" />

Si la FIFO está llena:
* El puntero de escritura está en la misma posición que la de lectura
* FULL FLAG en 1

Lectura de la FIFO:

<img width="561" height="166" alt="image" src="https://github.com/user-attachments/assets/966611a5-1d7a-4542-b448-80b49e0c1e8f" />

Si la FIFO está vacía:
* El puntero de lectura está en la misma posición que la de escritura
* EMPTY FLAG en 1

Para saber que condición se ha alcanzado, se debe saber cual fue la última operación.
* Si la última operación fue lectura, y RP está en la misma posición de WP, la FIFO está vacía.
* Si la última operación fue escritura, y RP está en la misma posición de WP, la FIFO está llena.

Para no usar posiciones de memoria, se usa bits de los contadores que representan a los punteros.

Evaluar condiciones:
FULL = 1: Si los 3 bits menos significativos de RP y WP son iguales y el MSB de WP y RP son diferentes.

EMPTY = 1: Si los 3 bits menos significativos de RP y WP son iguales y el MSB de WP y RP son iguales.

<img width="389" height="313" alt="image" src="https://github.com/user-attachments/assets/45a1c1b6-12ed-4aea-9fd4-2140cc0abbdd" />

## Memoria interna
``` verilog
module mem
   #(parameter FIFO_WIDTH = 8,
     parameter ADDR_WIDTH = 3)
   (input clk,
    input w_ena,
    input r_ena,
    input [FIFO_WIDTH-1:0] w_data,
    input [ADDR_WIDTH-1:0] w_addr,
    input [ADDR_WIDTH-1:0] r_addr,
    output reg [FIFO_WIDTH-1:0] r_data);

   reg [FIFO_WIDTH-1:0] MEMORY [0:2 == ADDR_WIDTH-1]

   always @(posedge clk) begin
      if (w_ena)
         MEMORY [w_addr] <= w_data;
   end

   always @(posedge clk) begin
      if (r_ena)
         w_data <= MEMORY [r_addr];
   end
endmodule
```

## FIFO Sincrona
``` verilog
module sync_fifo
   #(parameter FIFO_WIDTH = 8,
     parameter ADDR_WIDTH = 4)
   (input clk,
    input rst_n,
    input wr_ena,
    input [FIFO_WIDTH-1:0] wr_data,
    input rd_ena,
    output [FIFO_WIDTH-1:0] rd_data,
    output full,
    output empty);

   reg [ADDR_WIDTH-1:0] rd_ptr;
   reg [ADDR_WIDTH-1:0] n_rd_ptr;

   reg [ADDR_WIDTH-1:0] wr_ptr;
   reg [ADDR_WIDTH-1:0] n_wr_ptr;

   reg full_reg;
   reg empty_reg;

   wire write_enable;
   wire read_enable;

   assign write_enable = wr_ena & ~full_reg;
   assign write_enable = rd_ena & ~empty_reg;

   assign full = full_reg;
   assign empty = empty_reg;

   mem #(.FIFO_WIDTH(FIFO_WIDTH), .ADDR_WIDTH(ADDR_WIDTH-1)) mem_inst 
      (.clk(clk),
       .w_ena(write_enable),
       .r_ena(read_enable),
       .w_data(wr_data),
       .r_data(rd_data),
       .w_addr(wr_ptr[ADDR_WIDTH-2:0]),
       .r_addr(rd_ptr[ADDR_WIDTH-2:0]),
       .r_data(rd_data));

   // Bloque combinacional
   always @(*) begin
      // Generando Next Read Pointer
      if (rd_ptr == 2**addr_width-1)
         n_rd_ptr = 0;
      else
         n_rd_ptr = rd_ptr + 1;
      // Generando Next Write Pointer
      if (wr_ptr == 2**addr_width-1)
         n_wr_ptr = 0;
      else
         n_wr_ptr = wr_ptr + 1;
   end

   // Generando FULL Flag
   always @(posedge clk, negedge rst_n) begin
      if (rst_n)
         full_reg <= 1'b0;
      else
         if (wr_ena && !rd_ena) begin
            if ((n_wr_ptr[addr_width-2:0] == rd_ptr[addr_width-2:0]) && (n_wr_ptr[addr_width-1] != rd_ptr[addr_width-1]))
               full_reg <= 1'b1;
         else
            if ((n_rd_ptr != wr_ptr) && rd_ena && !wr_ena)
               full_reg <= 1'b0;
   end

   // Generando EMPTY Flag
   always @(posedge clk, negedge rst_n) begin
      if (rst_n)
         empty_reg <= 1'b1;
      else
         if ((n_rd_ptr == wr_ptr) && rd_ena && !wr_ena)
            full_reg <= 1'b0;
         else 
            if ((n_wr_ptr != rd_ptr) && wr_ena && !rd_ena)
               full_reg <= 1'b1;
   end

   // Generando punteros de read y write
   always @(posedge clk, negedge rst_n) begin
      if (!rst_n) begin
         wr_ptr = 0;
         rd_ptr = 0;
      end
      else begin
         if (write_enable)
            wr_ptr <= n_wr_ptr;
         if (write_enable)
            rd_ptr <= n_rd_ptr;
      end
   end

endmodule
```