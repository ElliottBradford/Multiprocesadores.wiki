Entre las operaciones que existen con matrices se reconocen la suma, resta, matriz inversa y la multiplicación de matrices; con la finalidad de indagar en las ventajas de la paralelización y las estrategias de acceso a memoria se elige la operación de multiplicación de matrices (debido a sus altos costos computacionales). Primeramente se describirán los requerimientos del algoritmo, posteriormente se dará descripción detallada de cada una de las variantes del programa, finalmente se empleará el tiempo de ejecución como el parámetro de comparación entre los programas; todo con la finalidad de determinar cual de las opciones resulta ser la más eficiente para resolver la tarea en el sistema que se esta empleando (Raspberry pi 4).

# Algoritmo
1. Se tienen dos matrices como entrada, cuyas dimensiones son m x n y r x p respectivamente.
2. Para que la operación pueda efectuarse n debe ser igual a r.
3. La matriz resultante cuenta con dimensiones m x p.
4. El pseudocódigo de la operación se muestra a continuación:

```
//Multiplicación de matrices
para i = 0 hasta m hacer
 para z = 0 hasta p hacer
  s <- 0
  para j = 0 hasta n hacer
   s <- A[i][j]*B[j][z] + s
   fin para
   C[i][z] <- z
  fin para
fin para
```

# Código

Si bien las matrices tienden a trabajarse como arreglos bidimensionales, con la finalidad de acceder más rápido a los arreglos estos se trabajaran de manera unidimensional mediante la siguiente equivalencia:

```
A[i][j] = A[(i * columnas) + j]
```

## Sin paralelización ni técnicas de acceso a memoria

Se importan las librerías necesarias para la operación del programa:

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
```

Se definen las variables de operación del programa, las cuales incluyen el archivo de texto (donde se escribiran los resultados de la operación), las variables para el control de tiempos, así como las dimensiones de las matrices (las cuales se definen en el máximo valor posible admitido por el sistemas, con la finalidad de maximizar el tiempo de cómputo):\
***NOTA:** Se asumen matrices que trabajen de acuerdo a la restricción dimensional del algoritmo.

```C
FILE* fptr;
fptr = fopen("matrix_result.txt", "w");
double t1, t2, time;
int m, n, p;
m = 100;
n = 100;
p = 100;
double A[m*n], B[n*p], C[m*p];
```

Se llenan las matrices con valores arbitrarios, para este caso se elige el valor de la columna y de la fila para cada matriz:

```C
for(int i = 0; i < m; i++){
	for(int j = 0; j < n; j++){
		A[(i*n)+j] = (double)j;
	}
}
for(int i = 0; i < n; i++){
	for(int j = 0; j < p; j++){
		B[(i*p)+j] = (double)i;
	}
}
```

Partiendo del pseudocódigo se genera una función que efectúe la multiplicación de matrices:

```C
void matrix_multiplication(int m, int n, int p, double A[m*n], double B[n*p], double C[m*p]){
	for(int i = 0; i < m; i++){
		for(int j = 0; j < p; j++){
			C[(i*p)+j] = 0;
			for(int k = 0; k < n; k++){
				C[(i*p)+j] += (A[(i*n)+k]*B[(k*p)+j]);
			}
		}
	}
}
```

Se mide el tiempo de ejecución de la operación de multiplicación (pasando como parámtros las dimensiones y las matrices previamente llenadas, así como la matriz que almacenará el resultado):

```C
t1 = omp_get_wtime();
matrix_multiplication(m, n, p, A, B, C);
t2 = omp_get_wtime();
time = t2 - t1;
printf("Time = %f\n",time);
```

Se prepara una función para la escritura de los valores en el archivo:

```C
void write_file(FILE* fptr, int m, int p, double A[m*p]){
	for(int i = 0; i < m; i++){
		for(int j = 0; j < p; j++){
			fprintf(fptr, "%f ", A[(i*p)+j]);
		}
		fprintf(fptr, "\n");
	}
}
```

Finalmente, se escribe la matriz resultante en el archivo (pasando como parámetros el file de salida así como los descriptores de la matriz resultante), y este se cierra:

```C
write_file(fptr, m, p, C);
fclose(fptr);
```
***NOTA:** El código completo se puede consultar en la sección de `Code` bajo el nombre de `matrix_mul.c`.

## Sin paralelización, con técnicas de acceso a memoria

Para esta sección solo se edita la función de multiplicación de matrices, por lo que será la única que reciba explicación.

### Unrolled

Se aplica la técnica de unrolled sobre la variable j (ya que no se encuentra sometida a una multiplicación, lo que facilita los cálculos):

```C
void matrix_multiplication(int m, int n, int p, double A[m*n], double B[n*p], double C[m*p]){
	for(int j = 0; j < p; j+=2){
		for(int i = 0; i < m; i++){
			C[(i*p)+j] = 0;
			for(int k = 0; k < n; k++){
				C[(i*p)+j] += (A[(i*n)+k]*B[(k*p)+j]);
			}
		}
		for(int i = 0; i < m; i++){
			C[(i*p)+j+1] = 0;
			for(int k = 0; k < n; k++){
				C[(i*p)+j+1] += (A[(i*n)+k]*B[(k*p)+j+1]);
			}
		}
	}
}
```

***NOTA:** El código completo se puede consultar en la sección de `Code` bajo el nombre de `matrix_mul_u.c`.

### Unrolled and Jammed

Se aplica la técnica de unrolled and Jammed sobre la variable j (ya que no se encuentra sometida a una multiplicación, lo que facilita los cálculos):

```C
void matrix_multiplication(int m, int n, int p, double A[m*n], double B[n*p], double C[m*p]){
	for(int j = 0; j < p; j+=2){
		for(int i = 0; i < m; i++){
			C[(i*p)+j] = 0;
			C[(i*p)+j+1] = 0;
			for(int k = 0; k < n; k++){
				C[(i*p)+j] += (A[(i*n)+k]*B[(k*p)+j]);
				C[(i*p)+j+1] += (A[(i*n)+k]*B[(k*p)+j+1]);
			}
		}
	}
}
```

***NOTA:** El código completo se puede consultar en la sección de `Code` bajo el nombre de `matrix_mul_uj.c`.

## Con paralelización, sin técnicas de acceso a memoria

Se define el número de threads a utilizar por el programa (despúes de pruebas heurísticas se obtuvo que la mayor eficiencia es con el valor de 6):

```C
#define NUM_THREADS 6
```

La declaración de variables se reestructura del siguiente modo:

```C
omp_set_num_threads(NUM_THREADS);
FILE* fptr;
fptr = fopen("matrix_result.txt", "w");
double t1, t2, time;
int m, n, p;
m = 100;
n = 100;
p = 100;
double A[m*n], B[n*p], C[m*p];
```

Con la finalidad de paralelizar el proceso se le asigna a los thread una fila la cual operar, para ello se define la función siguiente (la cual reemplaza a `matrix_multiplication`):

```C
void row_matrix_multiplication(int i, int m, int n, int p, double A[m*n], double B[n*p], double C[m*p]){
	for(int j = 0; j < p; j++){
		C[(i*p)+j] = 0;
		for(int k = 0; k < n; k++){
			C[(i*p)+j] += (A[(i*n)+k]*B[(k*p)+j]);
		}
	}
}
```

Como se puede observar desaparece el for de la variable i debido a que esta ya estará dada por el thread.

Se hace llamado a la función empleando las directivas de OpenMp, a su vez se evalua su tiempo de ejecución:

```C
t1 = omp_get_wtime();
#pragma omp parallel
{
	#pragma omp for
	for(int i = 0; i < m; i++)
		row_matrix_multiplication(i, m, n, p, A, B, C);
		
}
t2 = omp_get_wtime();
time = t2 - t1;
printf("Time = %f\n",time);
```

***NOTA:** El código completo se puede consultar en la sección de `Code` bajo el nombre de `matrix_mul_p.c`. Los elementos del programa original que no se mencionaron (escritura de archivos, librerías) permanecen sin cambios.

## Con paralelización, con técnicas de acceso a memoria

Para esta sección solo se edita la función de multiplicación de matrices, por lo que será la única que reciba explicación.

### Unrolled

Como se carece del for sobre la variable i esta operación no es realizable.

### Unrolled and Jammed

Se aplica la técnica de unrolled and Jammed sobre la variable j (ya que aún cuenta con un ciclo for de control):

```C
void row_matrix_multiplication(int i, int m, int n, int p, double A[m*n], double B[n*p], double C[m*p]){
	for(int j = 0; j < p; j+=2){
		C[(i*p)+j] = 0;
		C[(i*p)+j+1] = 0;
		for(int k = 0; k < n; k++){
			C[(i*p)+j] += (A[(i*n)+k]*B[(k*p)+j]);
			C[(i*p)+j+1] += (A[(i*n)+k]*B[(k*p)+j+1]);
		}
	}
}
```

***NOTA:** El código completo se puede consultar en la sección de `Code` bajo el nombre de `matrix_mul_p_uj.c`.

# Resultados

Despúes de compilar y ejecutar cada una de las variantes, se obtuvieron los siguientes tiempos:

1.Normal: 0.034700 s\
2.Unrolled: 0.035750 s\
3.Unrolled and Jammed: 0.031170 s\
4.Paralelizado con 6 threads: 0.029329 s\
5.Unrolled and Jammed con 6 threads: 0.020094 s

Se puede observar que el menor tiempo de ejecución de la operación de multiplicación lo tiene la variante de Unrolled and Jammed con 6 threats, por lo que resulta la opción más viable para ser implementada (para el caso del sistema que se esta usando, los resultados pueden variar dependiendo del sistema operativo, características y tareas en ejecución del equipo que se esta empleando). Se puede apreciar como no todas las herramientas de paralelización y acceso a memoria garantizan un tiempo de ejecución menor, por lo que es necesario seleccionar la que mejores resultados presente para la tarea que se pretende resolver.

[[Home|Home]]\
[[Transformación de imágenes|Transformación de imágenes]] 