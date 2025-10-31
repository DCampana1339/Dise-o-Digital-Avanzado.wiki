Un diagrama ASM (Algorithmic State Machine) proporciona una representación de diagrama de las funciones de transición de estado y de salida de máquinas de estado. Esto simplifica el diseño de una máquina de estados para implementar un algorítmo.

### Construcción
Un diagrama ASM se compone de tres elementos:

> Caja de Estado

> Caja de Decisión

> Caja de Salida Condicional

<img width="745" height="335" alt="image" src="https://github.com/user-attachments/assets/a4ced7d9-2319-4363-8c2a-986ddd0a458d" />

Un Bloque ASM es una unión de elementos de Diagrama ASM que permite un método alternativo para representar una FSM.

<img width="440" height="557" alt="image" src="https://github.com/user-attachments/assets/f7af1931-f52a-45a0-91bd-71570b51a7e3" />

Es posible realizar conversiones entre una FSM a ASM

<img width="502" height="549" alt="image" src="https://github.com/user-attachments/assets/414a54b4-2125-4deb-87d9-aec6e61df864" />

Para describir una ASM se debe considerar lo siguiente:

`<=` representa asignación inmediata.

`←` representa que lo que esta a la izquierda es un registro y lo de la derecha es la(s)señal(es) fuente del registro.

Para divir mejor los estados, se puede realizar una conversión entre los bloques de control de _while_ a _if_:

Bloque while:
``` verilog
while (cond) do
   ...
   acciones while;
   ...
end while
```

Bloque if:
``` verilog
BW:
if !(cond) then
   goto OA;
else
   ...
   acciones while;
   ...
   goto BW;
end if

OA:
```
En un Diagrama ASM no se cuenta con construcciones de bucles, por lo que se debe realizar la conversion descrita previamente para así poder determinar un camino que se asemeje a esta estructura.

Las variables internas y las salidas deben ser registradas para mantener sus respectivos valores.

### ASM Tipo Mealy

### ASM Tipo Moore

En una ASM de tipo Moore, cada estado posee sí o sí una caja de estado. Puede poseer una caja de decisión, pero las salidas de este condicional deben incluirse en un nuevo estado. Es obligatorio la presencia de una caja de estado para que se pueda determinar un estado como tal.

### ASM Tipo Mealy-Moore
