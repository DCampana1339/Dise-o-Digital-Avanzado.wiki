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
