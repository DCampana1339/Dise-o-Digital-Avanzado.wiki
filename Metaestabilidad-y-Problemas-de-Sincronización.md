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
> **tMET** = Tiempo en el que el circuito sale de la metaestabilidad
> **Fc** = Frecuencia de reloj
> **Fd** = Frecuencia de reloj del dato
> **C1** = Constante que representa la metaestabilidad respecto de la ventana de tiempo
de setup
> **C2** = Constante que representa la velocidad con la que la condición de
metaestabilidad es resuelta

