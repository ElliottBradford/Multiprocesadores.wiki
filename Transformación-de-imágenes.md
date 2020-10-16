Una imágen de dimensiones mxn se entiende como una matriz de n filas por m columnas, donde cada uno de los elementos de la matriz es llamado pixel. Cada pixel contiene información de la intensidad de color rojo, verde y azul (RGB por sus siglas en inglés); las imagenes que se manipularán en esta sección se encuentran en formato BMP, con la finalidad de facilitar su uso en un archivo C.

Un archivo BMP consta de 54 bytes que componen su encabezado, el resto de los bytes del archivo contienen la información de la imágen (agrupadas por filas y columnas). Un requerimiento importante de este archivo es que las localidades de memoria de la información de la imagen deben ser multiplos de 4, por lo que, si al multiplicar las columnas por 3 (debido a los tres colores del formato RGB) no se obtiene un múltiplo de 4, se debe compensar la diferencia añadiendo los bytes necesarios (en valor cero). **Ejemplo:** Si la imagen consta de 3 columnas, el número de bytes por columna es 3*3 = 9, debido a que 9 no es múltiplo de 4 se deben añadir tres 0's. Finalmente, es importante mencionar que la escritura de la imagen empieza desde la esquina inferior izquierda, por lo que el primer byte de color que se lee corresponde al B (seguido por G y al último por R).

Con la finalidad de apreciar las ventajas del uso de threads en la transformación de imagenes se muestra un código que transforma una imágen de color a blanco y negro. Se comparan los resultados obtenidos usando, y sin usar, malloc para almacenar la imágen.

La imagen a emplear es la siguiente:

![](https://github.com/ElliottBradford/Multiprocesadores/blob/main/sample.bmp)

Se puede encontrar en la sección `Code` bajo el nombre de `sample.bmp`

# Sin usar malloc

La escritura al archivo se efectua conforme se va haciendo la lectura del mismo.

## Sin paralelizar

Se importan las librerías:

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
```

Se declaran las variables del programa:

```C
FILE *image, *outputImage, *lecturas;
image = fopen("sample.bmp","rb");          //Imagen original a transformar
outputImage = fopen("img3_dd.bmp","wb");    //Imagen transformada
long ancho;
long alto;
unsigned char r, g, b;               //Pixel
double t1, t2, time;
int pivot = 0;
unsigned char xx[54];
```

El arreglo `xx` almacenará la información del encabezado de la imagen, `pivot` almacenará el número necesario para lograr que las direcciones de memoria sean multiplos de 4.

Se lee el encabezado, a su vez se escribe en la imagen de salida:

```C
for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```

Se calcula ancho y alto de la imágen con base en información del encabezado:

```C
ancho = (long)xx[21]*(long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
```

Se calcula el número de columnas adicionales a agregar para obtener el múltiplo de 4 más cercano:

```C
while(((ancho*3)+pivot)%4 != 0){
        pivot++;
    }
```

Se efectua la transformación de la imagen, esta se hace mediante la ponderación propuesta (basada en la intensidad de cada color), el valor resultante se escribe tres veces debido a que se deben editar los tres valores RGB; finalmente, se completa con ceros (los cuales ya se encontraban en la imagen previamente, por ello solo son leidos) la columna para lograr la divisibilidad entre 4:

```C
int count = 0;
t1 = omp_get_wtime();
for(int i = 0; i < ((ancho*3)+pivot)*alto; i+=3){
 b = fgetc(image);
 g = fgetc(image);
 r = fgetc(image);
 unsigned char pixel = 0.21*r+0.72*g+0.07*b;
 fputc(pixel, outputImage);
 fputc(pixel, outputImage);
 fputc(pixel, outputImage);
            
 count += 3;
 if(count == ancho*3){
  for(int j = 0; j < pivot; j++){
   fputc(fgetc(image), outputImage);
  }
  i+=pivot;
  count = 0;
 }
}
    
t2 = omp_get_wtime();
time = t2 - t1;
printf("Time = %f\n",time);
```

Como paso final se cierran los archivos de ambas imágenes:

```C
fclose(image);
fclose(outputImage);
```

***Nota:** El código completo se encuentra en la sección de `Code` bajo el nombre de `image_transform_sm_sp.c`.

La imagen obtenida a la salida es la siguiente:

![](https://github.com/ElliottBradford/Multiprocesadores/blob/main/results1.bmp)

El tiempo de ejecución de la transformación fue de `0.122553 s` para el sistema que se esta empleando. Con base en los resultados se concluye que la transformación fue correcta.

## Con paralelización

Se define el número de threads a utilizar por el programa (despúes de pruebas heurísticas se obtuvo que la mayor eficiencia es con el valor de 6):

```C
#define NUM_THREADS 6
```

Se reestrcutura la definición de variables para asignar el número de threads:

```C
omp_set_num_threads(NUM_THREADS);
FILE *image, *outputImage, *lecturas;
image = fopen("sample.bmp","rb");          //Imagen original a transformar
outputImage = fopen("img3_dd.bmp","wb");    //Imagen transformada
long ancho;
long alto;
unsigned char r, g, b;               //Pixel
double t1, t2, time;
int pivot = 0;
unsigned char xx[54];
```

Empleando las directivas de openMp se encapsula la operación:

```C
int count = 0;
t1 = omp_get_wtime();
#pragma omp parallel
{
 #pragma omp for
 for(int i = 0; i < ((ancho*3)+pivot)*alto; i+=3){
  b = fgetc(image);
  g = fgetc(image);
  r = fgetc(image);
  unsigned char pixel = 0.21*r+0.72*g+0.07*b;
  fputc(pixel, outputImage);
  fputc(pixel, outputImage);
  fputc(pixel, outputImage);		
  count += 3;
  if(count == ancho*3){
   for(int j = 0; j < pivot; j++){
    fputc(fgetc(image), outputImage);
   }
   i+=pivot;
   count = 0;
  }
 }
}
t2 = omp_get_wtime();
time = t2 - t1;
printf("Time = %f\n",time);
```

***Nota:** El código completo se encuentra en la sección de `Code` bajo el nombre de `image_transform_sm_p.c`.

La imagen obtenida a la salida es la siguiente:

![](https://github.com/ElliottBradford/Multiprocesadores/blob/main/results2.bmp)

El tiempo de ejecución de la transformación fue de `0.783187 s` para el sistema que se esta empleando. Se puede observar que el resultado no es correcto, esto debido a que los threads no entran de forma ordenada, lo que se traduce en que leen información que no corresponde al respectivo pixel del for; por otro lado, el tiempo incrementa debido a que tienen un archivo como recurso compartido, por lo que deben esperar a que este disponible para usarlo. Se podría resolver los problemas mediante la directiva ordered, pero ello implicaría encapsular todo el interior del for en ella, lo que vuelve inútil la paralelización.

# Usando malloc

Se almacenan los valores leídos del archivo en dos arreglos, uno que contiene a la imagen de entrada y otro que alberga la imagen de salida.

## Sin paralelizar

Se importan las librerías:

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
```

Se declaran las variables del programa:

```C
FILE *image, *outputImage, *lecturas;
image = fopen("sample.bmp","rb");          //Imagen original a transformar
outputImage = fopen("img3_dd.bmp","wb");    //Imagen transformada
long ancho;
long alto;
unsigned char r, g, b;               //Pixel
double t1, t2, time;
int pivot = 0;
unsigned char xx[54];
```

El arreglo `xx` almacenará la información del encabezado de la imagen, `pivot` almacenará el número necesario para lograr que las direcciones de memoria sean multiplos de 4.

Se lee el encabezado, a su vez se escribe en la imagen de salida:

```C
for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```

Se calcula ancho y alto de la imágen con base en información del encabezado:

```C
ancho = (long)xx[21]*(long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
```

Se calcula el número de columnas adicionales a agregar para obtener el múltiplo de 4 más cercano:

```C
while(((ancho*3)+pivot)%4 != 0){
        pivot++;
    }
```

Se declaran los arreglos para las imágenes, a su vez, estos son llenados (la importancia del arreglo de salido radica en que almacena los valores adicionales que permiten la divisibilidad entre 4):

```C
unsigned char* arr_in = (unsigned char*)malloc(((ancho*3)+pivot)*alto*sizeof(unsigned char));
unsigned char* arr_out = (unsigned char*)malloc(((ancho*3)+pivot)*alto*sizeof(unsigned char));
    
for(int i = 0; i < ((ancho*3)+pivot)*alto; i++){
 *(arr_in + i) = fgetc(image);
 *(arr_out + i) = *(arr_in + i);
}
```

Se efectua la transformación de la imagen, ahora tomando lso valores del arreglo de entrada y escribiendo los resultados en el arreglo de salida (las consideraciones dimencionales y de divisibilidad mencionadas anteriormente se continuan aplicando):

```C
int count = 0;
t1 = omp_get_wtime();
for(int i = 0; i < ((ancho*3)+pivot)*alto; i+=3){
 b = *(arr_in + i);
 g = *(arr_in + i + 1);
 r = *(arr_in + i + 2);
 unsigned char pixel = 0.21*r+0.72*g+0.07*b;
 *(arr_out + i) = pixel;
 *(arr_out + i + 1) = pixel;
 *(arr_out + i + 2) = pixel;
				
 count += 3;
 if(count == ancho*3){
  i+=pivot;
  count = 0;
 }
}
t2 = omp_get_wtime();
time = t2 - t1;
printf("Time = %f\n",time);
```

Se escriben los valores resultantes en el archivo de salida, a su vez se cierran los archivos y se libera la memoria:

```C
for(int i = 0; i < ((ancho*3)+pivot)*alto; i++){
        fputc(*(arr_out + i), outputImage);}
    
fclose(image);
fclose(outputImage);
```

***Nota:** El código completo se encuentra en la sección de `Code` bajo el nombre de `image_transform_m_sp.c`.

La imagen obtenida a la salida es la siguiente:

![](https://github.com/ElliottBradford/Multiprocesadores/blob/main/results3.bmp)

El tiempo de ejecución de la transformación fue de `0.034909 s` para el sistema que se esta empleando. Con base en los resultados se concluye que la transformación fue correcta.

## Con paralelización

Se define el número de threads a utilizar por el programa (despúes de pruebas heurísticas se obtuvo que la mayor eficiencia es con el valor de 6):

```C
#define NUM_THREADS 6
```

Se reestrcutura la definición de variables para asignar el número de threads:

```C
omp_set_num_threads(NUM_THREADS);
FILE *image, *outputImage, *lecturas;
image = fopen("sample.bmp","rb");          //Imagen original a transformar
outputImage = fopen("img3_dd.bmp","wb");    //Imagen transformada
long ancho;
long alto;
unsigned char r, g, b;               //Pixel
double t1, t2, time;
int pivot = 0;
unsigned char xx[54];
```

Empleando las directivas de openMp se encapsula la operación:

```C
int count = 0;
    t1 = omp_get_wtime();
    #pragma omp parallel
    {
		#pragma omp for ordered
		for(int i = 0; i < ((ancho*3)+pivot)*alto; i+=3){
				b = *(arr_in + i);
				g = *(arr_in + i + 1);
				r = *(arr_in + i + 2);
				unsigned char pixel = 0.21*r+0.72*g+0.07*b;
				*(arr_out + i) = pixel;
				*(arr_out + i + 1) = pixel;
				*(arr_out + i + 2) = pixel;
				
				#pragma omp ordered
				{
				count += 3;
				if(count == ancho*3){
					i+=pivot;
					count = 0;
				}
			}
		}
	}
    t2 = omp_get_wtime();
    time = t2 - t1;
	printf("Time = %f\n",time);
```

***Nota:** El código completo se encuentra en la sección de `Code` bajo el nombre de `image_transform_m_p.c`.

La imagen obtenida a la salida es la siguiente:

![](https://github.com/ElliottBradford/Multiprocesadores/blob/main/results4.bmp)

El tiempo de ejecución de la transformación fue de `0.069498 s` para el sistema que se esta empleando.

# Resultados

Se puede observar que para esta operación de transformación la solución más viable es el uso de malloc sin paralelización. Debido a la sencillez de esta operación los threads no resultaron ser una opción viable, no obstante conforme aumente la complejidad la paralelización puede ofrecer mejores resultados.

[[Home|Home]]\
[[Operaciones con matrices|Operaciones con matrices]]