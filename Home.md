## OpenMp 
OpenMP es una API que permite dotar a los programas escritos en C, C++ y Fortran de concurrencia. La importancia de OpenMP yace en que permite incrementar la eficiencia de programas cuya naturaleza secuencial o iterativa pueda representar un conflicto para la aplicación que se esta persiguiendo.

En el presente se exploran los resultados de emplear openMp (en el lenguaje C) en operaciones con matrices, así como en manipulación de imagenes; todo ello en la Raspberry pi 4 corriendo el sistema operativo Raspbian Buster.

### Instalación
Debido a que Raspbian es un sistema basado en Linux, este ya cuenta con OpenMp en el compilador de C, por lo que ya no es necesario efectuar pasos adicionales para concretar su instalación.

### Uso
A continuación se describen los elementos que son necesarios conocer para hacer uso de la API de OpenMp:

**1. Librerías**
Adicional a las librerias estandar de C (o a las que requiera cualquier aplicación en específico) se debe agregar la siguiente librería:

`#include <omp.h>`

**2. Control de tiempo**
Entre las funciones con las que cuenta OpenMp esta el obtener el tiempo, esto resulta de utilidad para cuantificar el tiempo que le toma ejecutar a cierto segmento del código, para hacer uso de esta función se muestra el ejemplo siguiente:

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

double t1, t2, time;

int main(){
t1 = omp_get_wtime();
//Code to check execution time
t2 = omp_get_wtime();
time = t2 - t1;
return 0;
}
```

Donde la variable `time` almacena el tiempo de ejecución en segundos.

**3. Número de threads**
La principal fortaleza de OpenMp es el dotar a los programas de concurrencia, para ello el primer paso es establecer el número de threads que se van a usar en el programa, para ello se establece una variable que apunte al valor deseado (si el número de threads solicitados excede el número de threads físicos con los que cuenta el equipo, estos se compensaran con threads virtuales), se muestra un ejemplo de aplicación a continuación:

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 10

int main(){
omp_set_num_threads(NUM_THREADS);
//Code
return 0;
}
```

Para el caso mostrado se desarrolla un programa que hace uso de 10 threads.

**4. Constructores**\
`#pragma omp parallel`\
Es el constructor principal de OpenMp, permite la ejecución del código mediante los threads establecidos anteriormente, por si solo permite que el código en su interior sea ejecutado por cada uno de los threads.

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 10

int main(){
omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
{
//Code to be executed by each thread
}
return 0;
}
```

`#pragma omp sections`\
Permite que diferentes threads realicen diferentes trabajos. Permite especificar diferentes regiones de código, las cuales seran ejecutadas por cada uno de los thread. Cada sección debe ser completamente indepente de las otras. Cada bloque se ejecuta una sola vez por thread asignado.

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 10

int main(){
omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
{
 #pragma omp sections
 {
  #pragma omp section
   (void)funcA();
  #pragma omp section
   (void)funcB();
 }
}
return 0;
}
```

`#pragma omp single`\
Se asigna a un sólo thread una actividad única. La intención es inicializar un proceso.

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 10

int main(){
omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
{
 #pragma omp single
 {
  //Code to be executed by a single thread
 }
}
return 0;
}
```

`#pragma omp for`\
Iteraciones distribuidas sobre los threads.


```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 10

int main(){
omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
{
 #pragma omp for
  for(int i = 0; i < n; i++){
   //loop code
  }
}
return 0;
}
```

**5. Claúsulas**
Son atributos que tienen algunas funciones en omp.

_Acceso a variables_\
Permite determinar que secciones del programa son capaces de acceder a las variables dentro de las directivas omp, para estas se emplean las palabras reservadas _shared_ y _private_. Ejemplo:

```C
#pragma omp parallel shared(n,a,b) private(i)
{
 #pragma omp for
 for(i = 0; i < n; i++)
  a[i] = i;

 #pragma omp for
 for(i = 0; i < n; i++)
  b[i] = 2 * a[i];
}
```

Para este caso el programa fuera del constructor `#pragma omp parallel` es capaz de acceder al contenido de las variables `n`, `a` y `b`; pero no a la variable `i`.

_Constructor for_\
*_nowait_
Retira las barreras temporales interpuestas por ciertos atributos de omp.

```C
#pragma omp parallel
{
 #pragma omp for nowait
 for(i = 0; i < n; i++)
  //loop code
}
```

*_schedule_
Indica la forma como se dividen las iteraciones del for entre los threads. Cuenta con la siguiente lista de parámetros:\
**_schedule(**static**, tamaño)
Las iteraciones se dividen según el tamaño, y la asignación se hace estáticamente a los threads. Si no se indica el tamaño se divide por igual entre los threads.\
**_schedule(**dynamic**, tamaño)
Las iteraciones se dividen según el tamaño y se asignan a los threads dinámicamente cuando van acabando su trabajo.\
**_schedule(**guided**, tamaño)
Las iteraciones se asignan dinámicamente a los threads pero con tamaños decrecientes, empezando en tamaño numiter/np y acabando en “tamaño”.\
**_schedule(**runtime**)
Deja la decisión para el tiempo de ejecución, y se obtienen de la variable de entorno OMP_SCHEDULE.\

```C
#pragma omp parallel
{
 #pragma omp for schedule(...)
 for(i = 0; i < n; i++)
 //loop code
}
```

*_ordered_
Si bien esta instrucción también entra en la categoria de constructor, se explora su uso como claúsula. Esta claúsula permite que el código dentro del constructor se ejecute en el orden del `for`.

```C
#pragma omp parallel
{
 #pragma omp for ordered
 for(i = 0; i < n; i++)
 {
  //Code 
  #pragma omp ordered
  {
   //Code in for order
  }
  //Code
 }
}
```

La importancia de esta claúsula radica en que se emplea en segmentos de código donde es importante que su ejecución respete su orden secuencial, por ejemplo la escritura a un archivo, edición de una imágen, entre otros.\

Si bien existen más constructores y claúsulas, solo se muestran las más importantes y cuyo conocimiento es necesario para abordar los ejemplos de operaciones con matrices y transformación de imágenes (los cuales serán abordados más adelante).

**6. Funciones especiales**\
`omp_get_num_threads()`\
`omp_get_thread_num()`\
Permiten identificar el número de threads en el proceso o bien el ID del thread que esta atendiendo la instrucción.

**7. Compilar programa**
Para compilar un programa que emplea a OpenMp se sigue el mismo procedimiento para compilar cualquier programa en C, agregando la instrucción `-fopenmp` antes del nombre del archivo. Se muestra la forma de compilar el archivo _programa.c_:\
`gcc -fopenmp programa.c`\
O para el caso donde se use la librería `math.h`:\
`gcc -fopenmp programa.c -lm`

## Acceso a organización de la memoria
Hasta el momento se ha explorado el uso de openMp como herramienta para eficientar programas, no obstante, otro de los mecanismos que existen para cumplir esta labor es mediante técnicas de acceso a memoria. Es importante recordar que los datos de cómputo son almacenados en la memoria caché y de ahí se almacenan en alguna memoria, si así es requerido. Por lo tanto se debe hacer uso eficiente del acceso a memoria, para arreglos bidimensionales se considera el siguiente ejemplo:

```C
for(int j = 0; j < n; j++)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
```

_Unrolled_

```C
for(int j = 0; j < n; j += 2)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
for(int i = 0; i < n; i++)
a[i][j+1] = b[i][j+1] + 1;
```

_Unrolled and Jammed_

```C
for(int j = 0; j < n; j += 2)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
a[i][j+1] = b[i][j+1] + 1;
```

Si bien las dos técnicas son diferentes entre sí, persiguen el mismo objetivo: evitar que el apuntador recorra toda el arreglo (de manera innecesaria) al editar tanto una locación de memoria como su subsecuente, lo que reduce el tiempo de ejecución.

A continuación se muestran los ejemplos donde se apreciaran los beneficios del uso de OpenMp así como de las técnicas de acceso a memoria:

[[Operaciones con matrices|Operaciones con matrices]] 
[[Transformación de imágenes|Transformación de imágenes]] 