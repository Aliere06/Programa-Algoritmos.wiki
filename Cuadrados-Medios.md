[< Algoritmos](./Algoritmos)

### Descripción
El **algoritmo de cuadrados medios** es un método utilizado para generar números pseudoaleatorios. Fue propuesto por John von Neumann en 1946. El concepto es bastante simple: consiste en tomar un número semilla (un valor inicial), elevarlo al cuadrado y luego extraer los dígitos centrales de este resultado para obtener un nuevo número. Este nuevo número se utiliza como la semilla para la siguiente iteración, repitiendo el proceso para generar una secuencia de números.
### Fórmula
1.  Toma Xn​ como semilla.
2.  Calcula Y=Xn^2
3.  Si Y tiene 2d dígitos, selecciona los d dígitos centrales para obtener Xn+1
### Ejemplo

|n| Xn |  Xn^2  |Xn+1|  Ri  |
|-|----|--------|----|------|
|1|1234| 1522756|5227|0.5227|
|2|5227|27321229|3212|0.3212|
|3|3212|10316944|3169|0.3169|
|4|3169|10039661|0396|0.0396|
|5|0396| 0156816|5681|0.5681|

[^ Arriba](#descripción)
