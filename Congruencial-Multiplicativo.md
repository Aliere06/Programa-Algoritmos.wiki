[< Algoritmos](./Algoritmos)

### Descripción
El algoritmo congruencial multiplicativo es un método
ampliamente utilizado para generar secuencias de números
pseudoaleatorios. Este algoritmo, basado en operaciones
matemáticas simples, juega un papel fundamental en la
simulación de procesos estocásticos y en diversas áreas como
la estadística, la informática y la investigación científica.

El algoritmo se inicia con un valor inicial
conocido como semilla (X0). Se aplica la fórmula
recursiva para generar sucesivos números
pseudoaleatorios. La secuencia generada se
comporta como una serie de números
aleatorios, aunque en realidad son
pseudoaleatorios, ya que se basan en un
proceso determinista. Para asegurar una
distribución uniforme, se utilizan técnicas como
la elección de un módulo grande y un
multiplicador adecuado.

### Fórmula

El algoritmo congruencial multiplicativo se define por la
fórmula:

Xi+1=(a⋅Xi) mod m

Donde:
X0 es la semilla o valor inicial (un número entero que
se selecciona para iniciar la secuencia).
a es el multiplicador, un valor fijo que determina cómo
se generan los siguientes números.
m es el módulo, que define el rango en el que se
generarán los números pseudoaleatorios.
Xn es el número pseudoaleatorio en la n-ésima
iteración.

### Ejemplo

Generar suficientes números entre 0 y 1 con los siguientes parámetros: X = 17, k = 2 y g=5, hasta encontrar el periodo o ciclo de vida.



|   Columna 1           |   Columna 2   |   Columna 3   |
|-----------------------|---------------|---------------|
| X₁=(21*17) mod 32 = 5 | Fila 1, Col 2 | Fila 1, Col 3 |
| X,(215) mod 32 = 9    | Fila 2, Col 2 | Fila 2, Col 3 |
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|
|-----------------------|---------------|---------------|

