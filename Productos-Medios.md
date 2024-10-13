[< Algoritmos](./Algoritmos)

### Descripción
Este algoritmo requiere de dos semillas; ambas con D dígitos; además de elevarlas al cuadrado, las semillas se multiplican y del
producto resultante se seleccionan los D dígitos del centro, los cuales formarán el primer número de D
dígitos. Después se elimina una semilla y la otra se multiplica por el primer número de D dígitos, para
luego seleccionar del producto los D dígitos que conforman un segundo número ri. Entonces se elimina la
segunda semilla, y se multiplica el primer número de los D dígitos por el segundo número de los D
dígitos; del producto se obtiene el tercer número de ri. Siempre se irá eliminando el número más antiguo y
el procedimiento se repetirá hasta generar los n números pseudo aleatorios.

### Fórmula

1. Seleccionar una semilla (X0) con D dígitos (D>3)
2. Seleccionar una semilla (X0) con D dígitos (D>3)
3. Sea Y0 = X0 * X1; sea X2 = los D dígitos del centro, y sea ri = 0. D dígitos del centro.
4. Sea Yi = X1 * Xi+1; sea Xi+2 = los D dígitos del centro, y sea ri+1 = 0. D dígitos del centro para toda i= 1, 2, 3,…, n. 
Paso final 
5. Repetir el paso 4 hasta obtener los n números ri deseados.

### Ejemplo
|n| $X_1$ | $X_2$ | $X_1*X_2$ | $X_{n+1}$ |  $R_i$ |
|-|-------|-------|-----------|-----------|--------|
|1|  5015 |  5734 |  28756010 |     7560  | 0.7560 |
|2|  5734 |  7560 |  43349040 |     3490  | 0.3490 |
|3|  7560 |  3490 |  26384400 |     3844  | 0.3844 |
|4|  3490 |  3844 |  13415560 |     4155  | 0.4155 |
|5|  3844 |  4155 |  15971820 |     9718  | 0.9718 |



[^ Arriba](#descripción)
