
***

# PRACTICA 1
## Practica 1 IF
### Resumen
Este código es un programa que realiza una comparación entre dos números y luego imprime un resultado en la consola. El programa utiliza las instrucciones básicas de ensamblador, como mov, cmp, jz, jnz, e int 0x80, para llevar a cabo estas operaciones.
## Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.
### Introducción
En esta practica se realizo un programa el cual su principal función es el de comparar mediante un if y utilizando saltos condicionales e incondicionales para respetar la estructura que se debe de seguir en ensamblador para evitar problemas en otras palabras permiten controlar el flujo de ejecución de un programa.
## Metodología
![image](https://user-images.githubusercontent.com/111895528/233801599-f3ccbc45-b8e7-42cc-8071-234eec2fbe49.png)

Las primeras dos líneas definen una sección de datos no inicializados (bss) y una variable llamada resultado de un byte de tamaño para almacenar el resultado de la comparación.

Las siguientes líneas definen la sección de texto y declara la etiqueta _start como el punto de entrada del programa.

Los comandos mov eax, 5 y mov ebx, 9 mueven los valores 5 y 9 a las variables eax y ebx, respectivamente.

La línea cmp eax, 6 compara el valor de eax con el valor 6.

Si eax es igual a 6, se salta a la etiqueta funcionif mediante la instrucción jz funcionif. Si no es igual, salta a la etiqueta funcionelse mediante la instrucción jnz funcionelse.

La etiqueta funcionif mueve el valor 1 a la variable ebx.

La etiqueta funcionelse mueve el valor 0 a la variable ebx.

La etiqueta salir agrega 48 al valor de ebx (para convertirlo en el código ASCII correspondiente al número) y mueve el valor de ebx a la variable resultado.

Las siguientes líneas utilizan la llamada al sistema int 0x80 para imprimir el valor de la variable resultado en la consola. Primero, mueven los valores 4 y 1 a eax y ebx, respectivamente (que indican que el sistema operativo debe escribir en la consola). Luego, mueven el valor de resultado a ecx y el valor 1 a edx (que indican la longitud de los datos a escribir y que solo se escribirá 1 byte).

Finalmente, se utiliza la llamada al sistema int 0x80 nuevamente para salir del programa. eax se establece en 1 para indicar que el programa se está cerrando y ebx se establece en 0 para indicar que no se produjo un error.


### Resultado
en este caso al ensamblarlo y ejecutarlo como resultado nos da 0 
![image](https://user-images.githubusercontent.com/111895528/233801727-c1fa9fba-55c0-43c9-a04c-b60d36710d92.png)



### Análisis
Este programa ensamblador utiliza la estructura de control "IF" para comparar dos números y almacenar el resultado en una variable. El programa utiliza instrucciones básicas de ensamblador como mov, cmp, jz, jnz e int 0x80 para realizar estas operaciones.

### conclusión 
En pocas palabras, muestra cómo se puede usar la estructura de control "IF" para tomar decisiones basadas en condiciones y cómo se pueden imprimir los resultados en la consola mediante llamadas al sistema. 


# PRACTICA 2
## Practica 2 FOR
### Resumen
En la presente practica se mostrara el desarrollo de un código que realizara un FOR en el lenguaje ensamblador para realizar operaciones aritméticas y mostrar el resultado en la consola

### Objetivo
 El objetivo principal de esta practica es el analizar el comportamiento que usa el lenguaje ensamblador al momento de agregar código para realizar un  FOR
### Introducción
En esta practica se realizo un programa el cual su principal función es el FOR esto ayudara a conocer y poder aplicar las estructuras de control y son herramientas fundamentales en la programación que permiten controlar el flujo de ejecución de un programa
### Metodología
![image](https://user-images.githubusercontent.com/111895528/233143910-d81cb349-b316-47ad-a31e-7b449828ed04.png)
En primer lugar, el programa define una sección de datos y declara una variable llamada "resultado". Luego, se define una sección de texto y se declara una etiqueta "_start" como el punto de entrada del programa.

El programa comienza moviendo el valor 3 a la variable "ecx". Luego, mueve los valores 0 y 3 a las variables "eax" y "ebx", respectivamente. A continuación, el programa entra en un bucle for, que realiza varias operaciones aritméticas con los valores de "ecx" y "ebx", con el objetivo de sumar solo los números impares (1 y 3).

En cada iteración del bucle, se comprueba si "ecx" y "ebx" tienen algún bit en común utilizando la operación "and", y si es así, se resta 2 de "ebx". Luego, se agrega el valor de "ecx" a "eax", y se utiliza la instrucción "loop" para repetir el bucle hasta que "ecx" se vuelve cero.

Después de salir del bucle, el programa agrega el valor ASCII correspondiente a "eax", lo mueve a la variable "resultado", y lo imprime en la consola utilizando una llamada al sistema "int 0x80". Finalmente, el programa sale mediante otra llamada al sistema "int 0x80".


### Resultados
en este caso al ensamblarlo y ejecutarlo como resultado nos da 3 
![image](https://user-images.githubusercontent.com/111895528/233143550-de1d3832-2413-4420-b91f-9079d0cb72a3.png)

### Análisis
El uso de la estructura de control "for" en lenguaje ensamblador permite una programación más eficiente y controlada. Aunque el código puede resultar difícil de leer y entender para programadores no familiarizados con el lenguaje ensamblador, proporciona un mayor control sobre el hardware y la memoria del sistema, lo que lo hace útil en aplicaciones de bajo nivel y de alto rendimiento.

### Conclusión
En conclusión, la implementación de un programa utilizando la estructura de control "for" en lenguaje ensamblador resulta sencillo una vez se tiene un conocimiento básico del mismo. Este tipo de estructuras son fundamentales en la programación ya que permiten controlar el flujo de ejecución del programa y realizar operaciones aritméticas de manera eficiente. Además, el uso de lenguaje ensamblador proporciona un mayor control sobre el hardware y la memoria

### Referencias
No se utilizaron.

# PRACTICA 3
## Practica 3 PROCEDIMIENTO
### Resumen

En esta práctica se explorará el uso de los procedimientos. Se imprimirá un mensaje para mostrar cómo afectan el flujo de ejecución del código y cómo pueden ayudar a reutilizar el código y evitar la reescritura del código.

### Objetivo
Conocer el funcionamiento de los procesos en el NASM y aplicarlos a la resolución de problemas.

### Introducción
Los procedimientos son bloques de código que realizan una tarea específica y se utilizan para estructurar programas más grandes en partes más manejables y reutilizables. Son útiles para hacer que los programas sean más modulares y mantenibles, ya que pueden definirse una vez y reutilizarse en diferentes partes del programa. Además, los procedimientos facilitan la lectura del código, ya que los bloques de código repetitivos se pueden encapsular en procedimientos
### Metodología

![image](https://user-images.githubusercontent.com/111895528/234076386-aecb90cd-cedc-4e0c-9b90-d622143a7895.png)

En la sección .data, se definen dos mensajes msg1 y msg2.

Cada mensaje está seguido por los caracteres 0xA y 0xD, que representan los caracteres de nueva línea y de retorno de carro respectivamente.

El byte final de cada mensaje se establece en cero (0) para indicar el final del mensaje.

La longitud de cada mensaje se calcula utilizando la directiva equ y la etiqueta $, que representa la dirección actual en la que se encuentra el ensamblador.

En la sección .text, se define la etiqueta "imprime" que contiene la llamada al sistema write para imprimir en la consola. La llamada al sistema write se realiza mediante la interrupción 0x80 del kernel de Linux.

La instrucción "ret" devuelve el control al llamador, es decir, cuando es llamado se ejecuta el bloque de código y regresa justo a donde fue llamado.
En la etiqueta _start, se carga la dirección de msg1 en el registro ecx y la longitud de msg1 en edx.

Luego se llama a la etiqueta imprime para imprimir el mensaje msg1.

Después, se carga el valor 1 en el registro eax, que indica la llamada al sistema exit. Se carga el valor 0 en el registro ebx y se realiza una interrupción 0x80 para salir del programa.

### Resultados
Se logró imprimir un mensaje para demostrar el funcionamiento de los procedimientos en NASM. El resultado final fue el esperado.

![image](https://user-images.githubusercontent.com/111895528/234076197-30444676-9569-460a-add1-dbdcb79cabd8.png)

### Análisis
El uso de procedimientos ofrece muchas ventajas en términos de modularidad, legibilidad y reutilización de código. Los procedimientos le permiten empaquetar bloques de código repetitivos en una sola función con nombres descriptivos, lo que hace que su código sea más fácil de leer y mantener. Además, los procedimientos se pueden definir una vez y reutilizar en diferentes partes del programa, ahorrando tiempo y esfuerzo a la hora de programar.

### Conclusión
Es posible apreciar el uso de procedimientos en lenguaje ensamblador y cómo estos pueden facilitar la escritura de programas más grandes y complejos. Los procedimientos le permiten reutilizar el código, lo que ahorra tiempo y esfuerzo, y hace que su código sea más fácil de leer y comprensible. ### ### ### Referencias
No han sido usados. 
# PRACTICA 4
## Practica 4 MACRO
### Resumen
Este código demuestra cómo imprimir mensajes en la consola mediante llamadas al sistema proporcionadas por el sistema operativo. Las macros definidas por el usuario también se utilizan para simplificar la impresión de mensajes en la consola.

### Objetivo
Conocer y aplicar macros en NASM para facilitar la impresión de mensajes.

### Introducción
Las macros son una característica importante del lenguaje ensamblador que permite definiciones de código reutilizables. Una macro es un conjunto de declaraciones que se pueden definir en una sola línea y se pueden llamar varias veces en diferentes partes del programa. Se pueden usar para encapsular código repetitivo o para definir instrucciones personalizadas que no están incluidas en la lista de instrucciones original.

### Metodología  

![image](https://user-images.githubusercontent.com/111895528/234646909-089819d4-050f-4d87-8595-2833c764b805.png)


La macro toma dos argumentos: el primer argumento es el mensaje que se desea imprimir, y el segundo argumento es la longitud del mensaje.

La macro "imprime" utiliza la misma llamada al sistema "write" que hemos estado usando, pero se han simplificado las instrucciones.

En lugar de tener que escribir las cuatro instrucciones de la llamada al sistema "write" cada vez que se quiere imprimir un mensaje, ahora se puede llamar a la macro "imprime" y pasar los argumentos necesarios.

La sección ".data" define dos mensajes ("msg1" y "msg2") y sus longitudes ("len1" y "len2").

El salto de línea y retorno de carro se indican con los caracteres ASCII 10 y 13 respectivamente, que son códigos para estos caracteres en la tabla ASCII.

En la sección ".text", se utiliza la macro "imprime" dos veces para imprimir los mensajes definidos en la sección ".data". Para ello, se pasan ambos argumentos que son requeridos para que el macro pueda ejecutarse.

Después de imprimir los mensajes, el programa finaliza su ejecución utilizando la llamada al sistema "exit".
### Resultado
Los resultados fueron positivos y se logró el objetivo de la práctica.
![image](https://user-images.githubusercontent.com/111895528/234648212-346fb08a-f4be-4944-b918-e65407b031a0.png)

### Análisis
El uso de la macro "imprimir" simplifica la impresión de mensajes en la consola y hace que su código sea más fácil de leer y mantener.

### Conclusión
Las macros son una herramienta muy útil que le permite simplificar la escritura de su código y aumentar la legibilidad y la capacidad de mantenimiento de su código. Al definir una serie de declaraciones que se pueden llamar varias veces, las macros eliminan la necesidad de escribir código repetitivo y reducen la cantidad de líneas de código que se deben escribir manualmente.

### Referencias
No han sido usados. 


