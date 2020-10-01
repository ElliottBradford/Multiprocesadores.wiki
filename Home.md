## OpenMp 
OpenMP es una API que permite dotar a los programas escritos en C, C++ y Fortran de concurrencia. La importancia de OpenMP yace en que permite incrementar la eficiencia de programas cuya naturaleza secuencial o iterativa pueda representar un conflicto para la aplicación que se esta persiguiendo.

En el presente se exploran los resultados de emplear openMp (en el lenguaje C) en operaciones con matrices, así como en manipulación de imagenes; todo ello en la Raspberry pi 4 corriendo el sistema operativo Raspbian Buster.

### Instalación
Debido a que Raspbian es un sistema basado en Linux, este ya cuenta con OpenMp en el compilador de C, por lo que ya no es necesario efectuar pasos adicionales para concretar su instlación.

### Uso
A continuación se describen los elementos que son necesarios conocer para hacer uso de la API de OpenMp:

**1. Librerías**
Adicional a las librerias estandar de C (o a las que requiera cualquier aplicación en específico) se debe agregar la siguiente librería:

`#include <omp.h>`