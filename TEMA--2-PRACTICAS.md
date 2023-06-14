
***

***
# PRACTICA 1
## Practica 1 Medio sumador en Minecraft
### Resumen
se usó Minecraft para crear un circuito lógico llamado medio sumador que usa operaciones AND, NOT y OR. El objetivo es comprender cómo funcionan estas funciones y cómo se pueden usar para construir puertas lógicas. Para asegurarse de que la puerta funciona correctamente, sus resultados se compararon con una tabla de verdad que mostraba los resultados esperados de cada combinación. 

### Objetivo
Aprender cómo funcionan las compuertas lógicas básicas mediante la creación de un circuito de medio sumador en el videojuego Minecraft.

### Introducción
En este ejemplo, mostraremos cómo funciona el Medio sumador usando el videojuego Minecraft para aplicar los conceptos básicos de las puertas lógicas, que son herramientas de procesamiento de información. En este caso, se utilizarán las puertas AND, NOT y OR, al igual que los interruptores que permiten o no el flujo de corriente. Para comprobar que el Medio Sumador funciona correctamente, los resultados obtenidos se comparan con una tabla de verdad correcta.  
### Metodología

Primero, crearemos un circuito utilizando polvo de redstone, bloques de cualquier tipo, palancas, antorchas de piedra roja y dos pistones para simular el resultado.
A continuación, colocaremos las dos palancas en dos bloques y crearemos un pequeño camino de redstone que salga de cada uno, como se muestra en la siguiente imagen:

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/bf0d72dd-7946-417a-b742-8feb8bb8473f)


Ahora colocaremos dos bloques frente al final del camino de redstone que llevamos, sobre estos bloques colocaremos antorchas, y justo encima de las antorchas colocaremos dos bloques y un bloque de redstone. en la parte superior está a la altura de las antorchas y justo entre ellas Como se muestra en la imagen:

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/4a04a342-8b35-47e9-bca9-5e18ad079251)


En la parte trasera de los bloques que hemos colocado pondremos una antorcha encima del bloque con redstone, también pondremos redstone detrás de las antorchas y algunas antorchas debajo. Como se muestra en la siguiente imagen:

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/d309c35e-acf3-479d-9b7b-af693fa374fa)

Ahora para el portal haremos un pequeño camino de bloques comenzando con un bloque entre las dos antorchas que colocamos anteriormente, y allí haremos las escaleras, pondremos el camino de redstone y lo llevamos a un lado, y finalmente poner el pistón.

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/d9266bba-dd2e-44af-bc1f-fb6307081be3)

Finalmente, con las dos antorchas detrás de los bloques, crearemos un camino que conduce al lado opuesto y quizás coloquemos un pistón que será el pistón que representará la suma. Y es así como tenemos un medio sumador funcionando de la siguiente manera, toma dos bits de entrada representados por las palancas y dependiendo de como se activen da resultados   

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/5f057262-dac3-4068-92bd-fe2b7164cca6)


### Resultados
Aquí se muestra el circuito ya completo 


![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/006f49f7-93de-40ab-8849-48b36df7a6cb)

 usamos puertas lógicas AND, OR y NOT, que permiten nosotros para intercambiar valores de antorchas de redstone y dependiendo de la condición (valor de entrada) las variables de salida mostrarán el resultado. En cualquier caso, una comprensión más clara está en el video sobre las referencias de este método.


### Análisis
La práctica se ha realizado con éxito y se ha comprobado que medio sumador funciona correctamente tanto en la tabla de verdad como en el videojuego Minecraft. Esto muestra que el uso de la puerta lógica es correcto.

### Conclusión
Al implementar el medio sumador en Minecraft, es posible comprender de una manera más realista e interesante cómo funcionan las puertas lógicas básicas como AND, NOT y OR. Esto nos permite reafirmar conocimientos previos y comprender mejor cómo funcionan estas herramientas en la lógica de los circuitos electrónicos. Además, utilizar los videojuegos como herramienta didáctica permite una mayor interacción y motivación de los alumnos, o al menos en mi caso, hace que el proceso de aprendizaje sea más ameno y útil. Con todo, esta experiencia es una forma divertida y efectiva de aprender sobre puertas lógicas y su aplicación en la construcción de circuitos electrónicos.

### Referencias 
 * (2022a, diciembre 12). ▷▷▷ ¿Qué es un medio sumador? (Actualizado 2023). Krypton Solid. https://kryptonsolid.com/que-es-un-medio-sumador/
*  (2023). ¿Qué es un medio sumador? - definición de techopedia. Icy Science. https://es.theastrologypage.com/half-adder

# PRACTICA 2
## Practica 2 Hola Mundo
### Resumen
Basándonos en el código ya echo el cual  imprime la cadena **"hola mundo"** , vamos a investigar cada parte de  este código para ver su funcionamiento y poder observar lo importante da cada palabra y el por que debe de estar presente 
### Objetivo
 El objetivo principal de esta practica es el analizar cada parte del código de **hola mundo** para poder entender de mejor manera su funcionamiento de cada parte
### Introducción
En esta practica se realizo un programa el cual imprime un mensaje *"hola mundo"**  en la consola utilizando el lenguaje ensamblador y de la misma manera conocer cada parte del código
### Metodología

![image](https://user-images.githubusercontent.com/111895528/221331179-77f722d3-5410-4654-a087-3b733a5e966b.png)

La sección .data es el área de la memoria donde se pueden almacenar datos y variables. Al incluir la línea "section.data" en el código, indica que a partir de este momento declarará y almacenará los datos. En el código que se muestra, se declara una cadena denominada "mensaje", que se utilizará más adelante en el programa.

Para indicar que se trata de una cadena, se utiliza la directiva "db", que significa "determinar bytes". Además, se incluyen dos números en la secuencia:
10 y 0. El primero indica una nueva línea y el segundo indica el final de la cadena.

La parte .text es el área de memoria que almacenará las instrucciones del programa. Allí se encuentra el código que será ejecutado por el procesador. En el código presentado, se incluye la línea "section.text" para indicar que el código del programa se escribirá a partir de este punto.

La línea "global _start" es una declaración que se usa para indicar que la etiqueta "_start" es global y, por lo tanto, accesible desde cualquier parte de su código. Esta  sirve como punto de entrada al programa.

En la línea "mov eax, 4", el número 4 se mueve al registro EAX. Este registro se utiliza como acumulador para operaciones aritméticas y lógicas. En este caso, el número 4 indica que se realizará una llamada al sistema para utilizar la función "write".

En la línea "mov ebx, 1", el número 1 se mueve al registro EBX. Este registro se utiliza para almacenar datos que serán utilizados por las funciones del sistema. En este caso, el número 1 indica que se utilizará la salida estándar para imprimir el contenido.

En la línea "mov ecx, mensaje", la dirección de memoria de la cadena "mensaje" se mueve al registro ECX. Esto permite que la función "write" sepa en qué parte de la memoria se imprime la cadena.

La línea "mov edx, 13" se refiere a la longitud de la cadena que se imprimirá. En este caso, el valor es 13, que es el número de caracteres en la cadena "¡Hola mundo!" más saltos de línea.

La línea "int 0x80" es una interrupción de software que llama a una función del sistema para imprimir el mensaje. La función "escribir" toma los valores que se encuentran en los registros EBX, ECX y EDX para determinar la salida estándar, la cadena a imprimir y la cantidad de caracteres a imprimir.

En la línea "mov eax, 1", el número 1 se mueve al registro EAX. Este registro se utiliza como acumulador para operaciones aritméticas y lógicas. En este caso, el número 1 indica que se realizará una llamada al sistema para utilizar la función "salir".

La línea "xor ebx, ebx" establece efectivamente el valor del registro EBX en cero. Esto se utiliza para indicar que el programa se ha ejecutado correctamente y no se han producido errores.

La línea "int 0x80" es otra interrupción de software que llama a una función del sistema para salir del programa. La función "exit" detiene la ejecución del programa y devuelve el control al sistema operativo. Resultado
Y así es como obtuvimos la impresión del tablero del mensaje que definimos, "Hola mundo".



###  Resultados

por otra parte tenemos que compilar y ejecutar el programa el cual se hace mediante la terminal de Linux
Y es así como obtenemos una impresión en consola del mensaje que hemos definido, "Hola Mundo".

![image](https://user-images.githubusercontent.com/111895528/221332015-3f09b932-2457-4001-b8ad-8d8ef42645e3.png)

### Análisis
Al escribir el famoso programa "Hello World" en lenguaje ensamblador, aprende los conceptos básicos de la gestión de registros, la estructura básica del programa, la interacción con el sistema operativo y cómo imprimir texto en la versión de consola.

Es importante entender que el lenguaje ensamblador es un lenguaje de bajo nivel, lo que significa que es muy cercano al lenguaje de máquina que usan las computadoras, por lo que se requiere un conocimiento y comprensión más profundos de los registros y cómo se procesan. También aprenderá la importancia de las partes del programa, como la sección .data para almacenar datos y la sección .text para el código principal.

### Conclusión
En pocas palabras, la implementación del programa “Hello World” nos permite entender de manera sencilla cómo se puede imprimir un mensaje en pantalla en un lenguaje de bajo nivel como NASM, utilizando el sistema de registros y llamadas. Además, aprendimos la estructura básica de un programa NASM, la importancia de las secciones .data y .text, cómo usar comandos para establecer variables y datos, y cómo implementar interrupciones para llamar funciones desde el sistema operativo. Este conocimiento nos será útil en el futuro para desarrollar aún más nuestras habilidades de programación de bajo nivel y comprender cómo funcionan los programas en niveles más profundos. 
### Referencias

Vasquez, J. (2021, 13 diciembre). ¿Ensamblador?, ¿Lenguaje maquina?, Escribiendo un Hola mundo 🔥. Medium. https://jimmyvazz.medium.com/ensamblador-lenguaje-maquina-escribiendo-un-hola-mundo-beafd9848576

Laureano, A. (2019, 30 enero). Tarea 1: Hola Mundo en Lenguaje Ensamblador. https://pythonambrocioisaias.blogspot.com/2019/01/emu8086-turbo-assambler-selecciona-la.html



# PRACTICA 3
## Practica 3  Suma en Ensamblador
### Resumen
La práctica de suma en ensamblador es realizar la operación de suma entre dos números en lenguaje ensamblador y mostrar el resultado en la consola. Se utilizarán instrucciones específicas para realizar la suma y también se mostrará cómo almacenar el resultado en una variable y cómo imprimirlo en la pantalla.

### Objetivo
El objetivo de esta práctica es utilizar instrucciones de suma del ensamblador para sumar dos números y mostrar el resultado en la consola.

### Introducción 
En esta práctica trabajaremos con lenguaje ensamblador para realizar la suma entre dos números. Usaremos las instrucciones básicas del lenguaje para asignar valores a los registros y operarlos, para obtener la suma deseada. La práctica nos dará una comprensión más profunda de cómo funcionan las operaciones aritméticas en lenguaje ensamblador.

### Metodología
![image](https://user-images.githubusercontent.com/111895528/221339433-45d685a9-4cef-48ac-ac2b-b502a3be6e57.png)

La sección .data: aquí se define una variable llamada "resultado" que almacenará el resultado de la suma como un carácter ASCII.

La sección .text: aquí comienza el código ejecutable.

La etiqueta global _start indica el inicio del programa.

Movemos el valor 2 al registro eax.

Movemos el valor 3 al registro ebx.

Sumamos los valores de eax y ebx, que dan como resultado 5.

Sumamos 48 al valor de eax para convertir el valor numérico en su representación ASCII.

Guardamos el valor de eax en la variable resultado.

Movemos el valor 4 al registro eax para indicar que la operación será una "escritura en archivo".

Movemos el valor 1 al registro ebx para indicar que el archivo de destino es la salida estándar.

Movemos el valor de la variable resultado al registro ecx para indicar el mensaje a imprimir.

Movemos el valor 2 al registro edx para indicar la longitud de la cadena a imprimir, incluyendo el carácter de nueva línea.

Llamamos a la interrupción 0x80 para imprimir el resultado por consola.

Movemos el valor 1 al registro eax para indicar que la operación será una "salida de programa".

Movemos el valor 0 al registro ebx para indicar que la salida del programa será exitosa.

Llamamos a la interrupción 0x80 para finalizar el programa.

### Resultados
En esta practica se logro el objetivo de realizar la suma de 2 dígitos y su ejecución se realizo correctamente y sin ninguna complicación

![image](https://user-images.githubusercontent.com/111895528/221339244-e0ac03a5-3997-4647-a167-0e183625b539.png)

### Análisis
La práctica consistió en escribir un programa en ensamblador que sumara dos números y mostrara el resultado en la consola. El programa se dividió en dos secciones: .data, donde se definió la variable resultado para almacenar el resultado de la suma y en .text, donde se escribió el código del programa.

### Conclusiones
En esta práctica aprendimos a realizar una suma en lenguaje ensamblador utilizando las instrucciones mov, add y la conversión de valores numéricos a caracteres ASCII. Además, se utilizó la función int 0x80 para imprimir el resultado en la consola. Es importante destacar que, aunque esta práctica fue muy básica, sentó las bases para poder realizar operaciones más complejas en el futuro.

## Referencias
colaboradores de Wikipedia. (2022, 26 noviembre). Lenguaje ensamblador. Wikipedia, la enciclopedia libre. https://es.wikipedia.org/wiki/Lenguaje_ensamblador

Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos

Suma y resta en lenguaje ensamblador. (2013, 8 junio). Cursos gratis. https://conocimientosweb.net/dcmt/ficha5435.html

# PRACTICA 4
## Practica 4 Resta en Ensamblador
### Resumen
En esta práctica de resta en lenguaje ensamblador, se realizará la resta entre dos números y el resultado se imprimirá en la consola. El registro EAX se utilizará para almacenar el valor del primer número, el registro EBX para almacenar el valor del segundo número y la instrucción "sub" para realizar la resta. Luego, el resultado se convertirá a un carácter ASCII y se imprimirá en la consola.

### Objetivo
Aprenda a realizar operaciones de resta en NASM, use las instrucciones apropiadas y comprenda la lógica detrás de las matemáticas.

### Introducción 
En esta practica de lenguaje ensamblador, buscamos demostrar cómo realizar restas usando lenguaje ensamblador. La resta es una operación aritmética básica que consiste en encontrar la diferencia entre dos números. En esta práctica se utilizarán las instrucciones de sub para realizar la resta de dos números y mostrar el resultado en la consola.
En esta practica se realizo un programa que es la resta de dos numero el cual es el 8 y el 1 como resultado debe de dar 7 

### Metodología

![image](https://user-images.githubusercontent.com/111895528/221366680-54fcdc38-ca90-4966-93c7-a6cec0a2898b.png)

section .data:  define variables globales que se inicializan antes de que se ejecute el programa. En este caso, se define una cadena de caracteres llamada resultado que contiene el mensaje "El resultado es:" y dos caracteres de nueva línea (10) y retorno de carro (13).

section .text: Esta sección contiene el código del programa que se ejecutará.

global _start: Esta línea indica al enlazador que _start es la etiqueta que identifica el punto de inicio del programa.

_start: Esta es la etiqueta que indica el punto de inicio del programa.

mov eax, 8: Se carga el valor 8 en el registro eax.

mov ebx, 5: Se carga el valor 5 en el registro ebx.

sub eax, ebx: Se resta el valor de ebx (5) del valor de eax (8) y se almacena el resultado en eax.

add eax, 48: Se suma 48 al valor de eax. Esto se hace para convertir el resultado de la resta en un carácter ASCII.

mov [resultado],eax: Se mueve el contenido de eax (el resultado de la resta) a la variable resultado.

mov eax, 4: Se carga el valor 4 en el registro eax. Esto indica que se va a llamar al servicio de sistema 4, que es el servicio de escritura en pantalla.

mov ebx, 1: Se carga el valor 1 en el registro ebx, que indica que se va a escribir en la salida estándar.

mov ecx, resultado: Se mueve la dirección de memoria de la variable resultado al registro ecx. Esto indica que se va a escribir en pantalla el contenido de la variable resultado.

mov edx, 1: Se carga el valor 1 en el registro edx, que indica la longitud de la cadena que se va a escribir en pantalla.

int 0x80: Se llama al servicio de sistema 4, que es el servicio de escritura en pantalla.

mov eax, 1: Se carga el valor 1 en el registro eax. Esto indica que se va a llamar al servicio de sistema 1, que es el servicio de terminación del programa.

xor ebx, ebx: Se hace un XOR entre ebx y ebx, lo que establece ebx en cero.

int 0x80: Se llama al servicio de sistema 1, que es el servicio de terminación del programa.

### Resultados
En esta práctica se han restado los valores 8 menos 5 y el resultado se muestra a continuación. Análisis
En general, practicar la resta es un buen ejercicio para familiarizarse con el uso de instrucciones del procesador para realizar operaciones aritméticas y convertir valores numéricos a valores ASCII para imprimir en la pantalla.  

![image](https://user-images.githubusercontent.com/111895528/221366858-4dcf6b99-e283-46c0-8bc2-8b3da22da6f1.png)

### Análisis

SE utilizo el programa para realizar la resta de un 8 menos 1 esto es muy parecido a la practica anterior lo que cambia es la palabra  que se reserva para realizar la operación

### Conclusiones

la resta en lenguaje ensamblador en Linux es un proceso detallado que implica cargar los valores que se van a restar en los registros adecuados, realizar la operación de resta utilizando la instrucción **"sub"**, y guardar el resultado en la dirección de memoria deseada utilizando la instrucción **"mov"**

### Referencias

Ensamblador - restar en ensamblador. (s. f.). https://www.lawebdelprogramador.com/foros/Ensamblador/649100-restar-en-ensamblador.html

suma,resta,multiplica,divide. (s. f.). http://mis-algoritmos.com/ejemplos/asm-284.html



# PRACTICA 5
## Practica 5 Multiplicación
### Resumen
En esta practica se desarrolló un programa para calcular la multiplicación de dos números y mostrar el resultado en la consola. Aunque el programa es similar a los programas anteriores, esta vez la operación se realiza para obtener el producto modificado en lugar de sumar o restar.

### Objetivo
Obtener conocimientos sobre cómo obtener el producto entre dos números y comprenda cómo funciona el comando 'mul' y sus características. De esta manera, será posible obtener una comprensión más profunda del proceso de multiplicación y cómo hacerlo en lenguaje ensamblador.

### Introducción 
La multiplicación es una operación matemática muy común que se usa en muchos contextos y situaciones. En programación, la multiplicación se puede realizar usando instrucciones específicas del lenguaje de programación. En el caso de modismos, la instrucción "mul" se utiliza para multiplicar dos enteros sin signo. Al comprender cómo funciona, puede obtener los resultados de la multiplicación y mejorar su comprensión general de la programación en lenguaje ensamblador. 

### Metodología
 
![image](https://user-images.githubusercontent.com/111895528/221367920-71da548f-f44f-427d-91b5-3f0b5822e008.png)

En la primera línea se define la sección ".bss", que es una sección de memoria dedicada a almacenar datos no inicializados o variables estáticas globales.

La siguiente línea declara la variable "resultado" y le asigna un espacio de memoria de un byte, utilizando la directiva "resb". Esto significa que el programa reservará un byte de memoria para almacenar el resultado de la operación.

La parte ".text" define el código principal del programa.

En la línea "global _start", la variable "_start" se define como el punto de entrada del programa. La palabra clave "global" permite acceder a la etiqueta desde cualquier parte del código.

En la línea siguiente, el valor 3 se mueve al registro "ax". El registro "ax" es uno de los registros dedicados de uso general en x86 que se utiliza para almacenar valores enteros.

En la línea "add ax, 48", se le suma el valor 48 al registro "ax". Esto se hace para convertir el número 3 en su representación ASCII, que es el código numérico que representa a los caracteres en la mayoría de las computadoras.

En la línea "mov [resultado], ax", se mueve el valor del registro "ax" a la dirección de memoria asignada a la variable "resultado".

En la siguiente línea, se realiza una llamada al sistema para imprimir el contenido de la variable "resultado". La función "write" se especifica con el valor 4 almacenado en el registro "eax". Los valores 1, 2, 3 y 4 almacenados en los registros "ebx", "ecx" y "edx", respectivamente, se utilizan para especificar el archivo de salida, el buffer de datos y la cantidad de bytes a escribir.

La siguiente línea mueve el valor 1 al registro "eax", lo que indica que se está realizando una llamada al sistema para salir del programa.

Luego, se establece el registro "ebx" en 0 con la instrucción "xor ebx, 0", lo que indica que el programa se ejecutó sin errores.

Finalmente, se realiza una interrupción para terminar la ejecución del programa con la línea "int 0x80".

### Resultados

Y así podemos establecer los valores que queramos multiplicar y al ejecutar en la consola se muestra el resultado.
![image](https://user-images.githubusercontent.com/111895528/221368441-fb117c89-5563-412b-9025-08216f5446f5.png)

### Análisis
Esta práctica de multiplicación en ensamblador se ha hecho correctamente y aquí es donde estamos aprendiendo cómo funciona la instrucción mul y cómo usarla para multiplicar dos números en el procesador. Además, la instrucción mov se usa para mover los valores de los registros y almacenarlos en memoria, y la instrucción add se usa para sumar 48 al registro ax, para obtener el valor ASCII correspondiente al resultado de multiplicación.

### conclusión 
En definitiva, practicar la multiplicación en ensamblador nos permite entender con más detalle cómo funciona la instrucción 'mul' para realizar operaciones de multiplicación en ensamblador. Además, nos permite consolidar nuestros conocimientos previos sobre la sintaxis y estructura de los programas en ensamblador. 

### Referencias

Multiplicación en lenguaje ensamblador. (2013, 11 julio). Cursos gratis. https://conocimientosweb.net/dcmt/ficha17058.html

Ensamblador - UNA SIMPLE MULTIPLICACION. (s. f.). https://www.lawebdelprogramador.com/foros/Ensamblador/16757-UNA-SIMPLE-MULTIPLICACION.html

J. (s. f.-a). Operaciones Aritméticas en Assembler con emu8086. CodeMyN. https://codemyn.blogspot.com/2017/09/operaciones-aritmeticas-en-assembler.html



# PRACTICA 6
## Practica 6 División
### Resumen
En esta práctica trabajaremos con la división en ensamblador. Se realizará la división entre los dos números y el resultado se mostrará en la consola. Este código también será analizado para entender en detalle cómo funciona.

### Objetivo
El objetivo de esta practica es escribir un programa en lenguaje ensamblador que divida dos números y muestre el resultado en la consola.

### Introducción
En esta practica nos enfocaremos en usar la instrucción DIV para realizar la división entre dos números enteros. La instrucción DIV divide el valor contenido en un registro por el valor de otro y almacena el resultado en dos registros diferentes. 

## Metodología

![image](https://user-images.githubusercontent.com/111895528/221369435-af26f040-a81e-4227-9425-a7be9dea4503.png)

En primer lugar en la "section .bss" estamos definiendo una sección de la memoria para almacenar una variable llamada "resultado", que es una cadena de un byte de longitud.

Ahora se definen la sección del código y el punto de entrada del programa, respectivamente. Y justo después es donde se están inicializando los registros "bx", "dx" y "ax" con los valores 2, 0 y 6, respectivamente.

La instrucción "div" se utiliza para realizar la división entre los valores almacenados en los registros "dx" y "ax" por el valor almacenado en el registro "bx". El resultado de la división se almacena en el registro "ax" y el residuo se almacena en el registro "dx".

En la parte de add se está sumando el valor de "ax" con 48 (que representa el valor ASCII de "0") y luego se está almacenando el resultado en la variable "resultado".

En las últimas líneas imprimen el valor almacenado en la variable "resultado" en la consola utilizando la función de sistema "write" y la interrupción "0x80".

Finalmente, se utiliza la función exit y la interrupción 0x80

## Resultados
Y ahora al imprimir en pantalla tenemos el resultado:

![image](https://user-images.githubusercontent.com/111895528/221369561-8c0327f5-ff4c-4060-b6cb-01485dfb0144.png)

### Análisis
La práctica se hace bien y no hay problema ya que es muy similar a la multiplicación, pero en esta práctica se usa la instrucción "div" para realizar la división entre dos números. La división se realiza entre los valores contenidos en los registros "ax" y "bx", y el resultado se almacena en el registro "ax".

### Conclusión
Aprendimos cómo usar la división en ensamblaje usando la instrucción DIV. Hemos visto cómo este tutorial divide dos números y obtiene el cociente y el resto de la división. Además, podemos observar como convertir los resultados obtenidos en formato ASCII nos permite imprimirlos en la consola. 

## Referencias

Maldonado, G., & Perfil, V. T. M. (s. f.). 1. División en lenguaje ensamblador. https://linterfazgmo.blogspot.com/2019/02/1-division.html

¿Como dividir en lenguaje ensamblador? (2018, 27 diciembre). Stack Overflow en español. https://es.stackoverflow.com/questions/225866/como-dividir-en-lenguaje-ensamblador

# PRACTICA 7
## Practica 7 Desplazamiento a la izquierda
### Resumen 
En esta practica se realizo un desplazar un bit hacia el lado  izquierdo una cantidad determinada esto nos ayuda a visualizar como es su comportamiento al momento de realizar un desplazamiento y muestra el resultado en la consola 

### Introducción
Este programa en lenguaje ensamblador que realiza un desplazamiento hacia la izquierda se puede definir como que se utiliza para desplazar los bits de un registro a una memoria hacia la izquierda

### Metodología

![image](https://user-images.githubusercontent.com/111895528/222917943-001544b8-212a-436a-ae24-aba7ca07b320.png)

En la sección .bss se reserva un byte de memoria para la variable "resultado".

En la sección .text se define la etiqueta global "_start" que indica el inicio del programa.

La instrucción "mov ebx, 2" mueve el valor 2 al registro ebx.

La instrucción "shl ebx, 1" desplaza el valor de ebx una posición a la izquierda, lo que equivale a multiplicarlo por 2. Ahora ebx contiene el valor 4.

La instrucción "add ebx, 48" suma 48 al valor de ebx. El valor 48 corresponde al código ASCII del carácter '0', por lo que se está convirtiendo el número 4 en su representación ASCII.

La instrucción "mov [resultado], ebx" guarda el valor de ebx en la variable "resultado" reservada en la sección .bss.

La instrucción "mov eax, 4" carga el valor 4 en el registro eax, que indica la función del sistema que se va a llamar. En este caso, la función 4 corresponde a "write", que se utiliza para escribir en la salida estándar.

La instrucción "mov ebx, 1" carga el valor 1 en el registro ebx, que indica el descriptor de archivo de la salida estándar.

La instrucción "mov ecx, resultado" carga la dirección de memoria de la variable "resultado" en el registro ecx, que contiene el mensaje que se va a imprimir.

La instrucción "mov edx, 1" carga el valor 1 en el registro edx, que indica la longitud del mensaje que se va a imprimir.

La instrucción "int 0x80" hace una llamada al sistema para ejecutar la función indicada en eax con los parámetros indicados en los registros ebx, ecx y edx.

La instrucción "mov eax, 1" carga el valor 1 en el registro eax, que indica la función del sistema que se va a llamar. En este caso, la función 1 corresponde a "exit", que se utiliza para terminar la ejecución del programa.

La instrucción "mov ebx, 0" carga el valor 0 en el registro ebx, que indica el código de salida del programa.

La instrucción "int 0x80" hace una llamada al sistema para ejecutar la función indicada en eax con los parámetros indicados en ebx. En este caso, la función "exit" se ejecuta con un código de salida de 0, lo que indica que el programa terminó correctamente.


### Resultado
Como se observa el resultado que imprime es el 4 como anteriormente se dejó el desplazamiento a la izq. es una multiplicación el dato inicial es un 2 por lo tanto es correcto su funcionamiento

![image](https://user-images.githubusercontent.com/111895528/222918391-592e251a-34c6-4135-85d3-1f7476e1cd60.png)

### Análisis
En la practica que hemos estado trabajando con la operación de desplazamiento a la izquierda (shl), que se usa para multiplicar un número entero por 2 potencias de n. En este caso, se realiza un desplazamiento a la izquierda de 2 (mov ebx, 2; shl ebx, 1) para obtener el valor 4.

### Conclusión
En esta práctica aprendimos a desplazar un número a la izquierda en lenguaje ensamblador mediante el comando shl. Además, entendimos cómo funciona la manipulación de datos en registros y memoria y cómo imprimir los resultados en la pantalla utilizando la función de escritura del sistema operativo.

Es importante señalar que el desplazamiento a la izquierda es una operación fundamental en la programación de bajo nivel y puede tener muchas aplicaciones en el campo de la programación de sistemas y dispositivos integrados. 

## Referencias
T. (2023, 3 marzo). Operadores de desplazamiento a la izquierda y a la derecha (' ’). https://learn.microsoft.com/es-es/cpp/cpp/left-shift-and-right-shift-operators-input-and-output?view=msvc-170

Instrucciones de Desplazamiento, Rotación y Adeudos. (s. f.). http://hernandez-gonzalez-lenguajes.blogspot.com/2013/10/instrucciones-de-desplazamiento.html

# PRACTICA 8
## Practica 8 Desplazamiento a la derecha
### resumen
 la práctica de desplazamiento a la derecha se busca aprender a utilizar la instrucción "shr" en el ensamblador x86 para desplazar los bits un valor hacia la derecha. se trabajo con valores enteros y realizarás operaciones aritméticas y lógicas con ellos. También aprenderá a usar la salida de texto en la consola para mostrar los resultados de las operaciones. La práctica es útil para comprender cómo funciona la manipulación de bits en ensamblador y su importancia en la programación de sistemas de bajo nivel.

### Objetivo
Realizar un desplazamiento a la derecha utilizando las instrucciones de ensamblaje adecuadas, incluido el uso de registros, la manipulación de bits y la comprensión de la estructura binaria de la palabra desplazada. 

### Introducción
En esta práctica de laboratorio, aprenderá sobre el desplazamiento a la derecha del lenguaje ensamblador, una operación matemática que le muestra cómo puede realizar operaciones aritméticas básicas y convertir valores a caracteres ASCII en lenguaje ensamblador de manera fácil y eficiente. A través de esta práctica, podrá obtener conocimientos sobre cómo realizar el desplazamiento a la derecha en ensamblador, así como comprender cómo se realiza esta operación a bajo nivel.

### Metodología 

 ![image](https://user-images.githubusercontent.com/111895528/222918921-8e133c4b-6f45-4ed5-82f8-86acd4894870.png)

En la sección .data se define la variable ln como un salto de línea y retorno de carro, y se define la constante lonln con un valor de 2.

En la sección .bss se define la variable resultado con un byte de espacio reservado.

En la sección .text, la etiqueta global _start marca el inicio del programa.

El programa comienza con la instrucción mov ebx, 128, que mueve el valor 128 al registro ebx. A continuación, se aplica la instrucción shr ebx, 1 para desplazar el valor de ebx a la derecha un bit. Luego, se agrega 48 al valor de ebx utilizando la instrucción add ebx, 48. El valor resultante se almacena en la variable resultado usando la instrucción mov [resultado], ebx.

El programa continúa con la instrucción mov eax, 4, que carga el número 4 en el registro eax, que se utiliza para especificar la llamada al sistema que se va a realizar. La llamada al sistema se realiza utilizando la instrucción int 0x80.

En este caso, la llamada al sistema es para imprimir en pantalla. La salida de resultado se imprime en pantalla utilizando la instrucción mov ebx, 1 para cargar el descriptor de archivo de la salida estándar en ebx y la instrucción mov ecx, resultado para cargar la dirección de resultado en ecx. El número de bytes a imprimir se carga en edx con la instrucción mov edx, 1.

A continuación, se realiza otra llamada al sistema utilizando la instrucción mov eax, 4 y se imprime en pantalla el salto de línea y el retorno de carro definido en la sección .data utilizando las instrucciones mov ecx, ln y mov edx, lonln.

Finalmente, el programa termina con la instrucción mov eax, 1, que carga el número 1 en el registro eax, indicando que se va a realizar una llamada al sistema para salir del programa. La llamada al sistema se realiza utilizando la instrucción int 0x80.

## Resultados

Este es conocido como shift right como se observo necesita 2 datos para funcionar el cual es el el valor que se desea desplazar y el valor que diga cuantos desplazamientos dará

![image](https://user-images.githubusercontent.com/111895528/222919008-376dd764-4411-4a26-9c10-ec60d18ffb7f.png)

## Análisis
como en la practica pasada se necesita que tenga 2 datos para realizar el desplazamiento a la derecha.
Estos valores era el 8 el cual es el valor que se le va a realizar el desplazamiento y el otro valor es el 1 el cual son los desplazamientos a realizar
como resultado da 4 por que se realiza una división con múltiplo de 2 por lo tanto el resultado es correcto
## Conclusiones
En esta práctica aprendimos cómo utilizar la instrucción de desplazamiento a la derecha en lenguaje ensamblador y cómo se relaciona con el desplazamiento a la izquierda. También aprendimos cómo utilizar la salida estándar del sistema operativo para imprimir caracteres en la consola y cómo almacenar datos en variables en la sección de datos y en la sección de almacenamiento sin inicializar.

## Referencias
T. (2023, 3 marzo). Operadores de desplazamiento a la izquierda y a la derecha (' ’). https://learn.microsoft.com/es-es/cpp/cpp/left-shift-and-right-shift-operators-input-and-output?view=msvc-170

Instrucciones de Desplazamiento, Rotación y Adeudos. (s. f.). http://hernandez-gonzalez-lenguajes.blogspot.com/2013/10/instrucciones-de-desplazamiento.html


# PRACTICA 9
## Practica 9 Rotación a la izquierda 
### resumen
Esta práctica se introduce el concepto de rotación de bits y muestra cómo se puede utilizar para realizar un desplazamiento circular hacia la izquierda (en este caso) o hacia la derecha. También explica la diferencia entre rotación y movimiento lógicos y muestra algunos ejemplos de cómo usar el código ensamblador.

### Objetivo
Aprender a usar las instrucciones del rol de ensamblador para realizar un desplazamiento circular a la izquierda de un byte y así comprender cómo se realizan las operaciones lógicas a nivel de bit.

### Introducción
Específicamente este método consiste en rotar un byte hacia la izquierda, almacenado en un registro de 8 bits, y luego mostrarlo en la pantalla. La rotación a la izquierda implica desplazar bits de un byte a la izquierda, con el bit izquierdo establecido en la posición de bit menos significativa (derecha). Esta operación puede ser útil en diferentes contextos, como en la codificación de datos o en la optimización de ciertas operaciones aritméticas.

### Metodología  
![image](https://user-images.githubusercontent.com/111895528/222919308-bff2dfd3-a11c-4f1d-baae-0b18cfeb66fe.png)

Este código convierte el número 128 a su representación en ASCII, y lo muestra en la pantalla.

En la sección .data, se define la variable "ln" como una secuencia de dos caracteres, el 10 y el 13, que representan el salto de línea y retorno de carro, respectivamente. También se define la constante "lonln" como el número 2, que se utiliza para indicar la longitud de la secuencia de caracteres.

En la sección .bss, se define la variable "resultado" como una cadena de un byte de longitud, que se utilizará para almacenar el número convertido a su representación ASCII.

En la sección .text, se define la etiqueta global "_start" como el punto de entrada del programa.

Primero, se carga el valor decimal 128 en el registro bl. Luego, se realiza una rotación a la izquierda (ROL) en el registro bl para obtener el valor binario 10000000 (que es equivalente a desplazar el bit más significativo a la posición menos significativa). Luego, se agrega el valor decimal 48 al registro bl para convertir el valor binario 10000000 en el código ASCII correspondiente al número 8.

El valor convertido se almacena en la variable "resultado". Luego, se utiliza la llamada al sistema "write" para mostrar el valor convertido en la pantalla. Se utiliza nuevamente la llamada al sistema "write" para mostrar una nueva línea en la pantalla.

Finalmente, el programa sale de forma controlada utilizando la llamada al sistema "exit".
### Resultados
![image](https://user-images.githubusercontent.com/111895528/222919534-afc1ee88-6352-4a5d-99c6-ea75cbe6b2ca.png)
### Análisis
Es importante señalar que la práctica utiliza la guía de rotación a la izquierda, mientras que la práctica anterior utiliza la guía de desplazamiento a la izquierda. Si bien ambas operaciones producen el mismo resultado, las instrucciones de rotación también afectan qué bits se desplazan fuera del registro y se colocan en el otro extremo, mientras que las instrucciones de desplazamiento simplemente desplazan los bits sin cambiar su valor.

### conclusión
Esta práctica es una buena oportunidad para familiarizarse con las operaciones de rotación y lo que significan para los resultados. Puede comprender cómo funciona el código implementado y cómo cada instrucción afecta el valor de los registros y la memoria utilizada.  
## Análisis

El resultado es un poco confuso de explicar como es que llega a ese resultado lo que realiza es convertir el numero a binario en este caso es el 128 y como realiza una rotación a la izquierda el valor cambia de posición hacia el otro lado por lo tanto al convertirlo a decimal el resultado da 1

## Referencias

Instrucciones de desplazamiento, Rotación y adeudos. (s. f.). https://landeroej-lenguajez.blogspot.com/2013/10/instrucciones-de-desplazamiento.html

Cruz, G. S. (2021, 12 marzo). Programación en ensamblador para procesadores 80×86 (página 3). Monografias.com. https://www.monografias.com/trabajos-pdf/programacion-ensamblador-procesadores/programacion-ensamblador-procesadores3



# PRACTICA 10
## Practica 10 Rotación a la derecha
### resumen
El hecho es usar las instrucciones ROR y ROL para rotar los bits a la derecha y a la izquierda respectivamente para crear un programa  realice la rotación y almacene el resultado en una variable, que luego se muestra en la pantalla junto con una cadena de texto. Además, la interrupción 0x80 se usa para ejecutar las llamadas al sistema necesarias para imprimir en la pantalla y finalizar el programa.

### Objetivo
En esta practica es familiarizarnos con las instrucciones de rotación a la derecha y su efecto en los registros, así como practicar la manipulación de los datos en la sección de datos y mostrarlos en la pantalla simultáneamente cuando el sistema solicita ayuda.

### Introducción
En esta práctica trabajaremos con ensamblador x86 y desarrollaremos un programa que realice la rotación a la derecha de un valor numérico, luego se le agregará el valor decimal correspondiente al carácter ASCII “0”, para finalmente imprimir los resultados en la consola . El laboratorio se enfocará en usar comandos de rotación y convertir valores numéricos a valores ASCII para imprimir. 

### Metodología
 
![image](https://user-images.githubusercontent.com/111895528/222920205-1516e4f5-995d-44cd-a522-7967b40aea59.png)
En la sección .data, se definen algunas variables que se usan en el programa:

ln: almacena los caracteres de nueva línea y retorno de carro (equivalente a \n\r en C).
lonln: representa la longitud de la cadena ln.
linea: almacena la cadena de texto "El resultado es: ".
En la sección .bss, se reserva un byte de memoria para almacenar el resultado del programa.

En la sección .text, comienza la ejecución del programa con la etiqueta _start.

El primer comando del programa es mov bl, 128, que mueve el número 128 al registro BL.

A continuación, se aplica una rotación a la derecha al contenido del registro BL mediante el comando ror bl, 1. Esta rotación se hace de forma circular, es decir, el bit más significativo pasa a ser el menos significativo y los demás bits se desplazan una posición hacia la derecha. Por lo tanto, el valor de BL después de la rotación será 64.

Luego se le suma 48 a BL mediante el comando add bl, 48. Este valor se corresponde con el carácter ASCII que representa el dígito 0.

Después, se guarda el contenido de BL en la variable resultado mediante el comando mov [resultado], bl.

A continuación, se utiliza la llamada al sistema write (identificada por el número 4 en el registro EAX) para imprimir la cadena de texto "El resultado es: " en la salida estándar. Esto se hace mediante los comandos mov eax, 4, mov ebx, 1, mov ecx, linea, mov edx, 17 y int 0x80. El parámetro eax se usa para indicar el número de llamada al sistema, ebx se usa para indicar la salida estándar (que en este caso es la consola), ecx se usa para indicar la dirección de memoria donde se encuentra la cadena de texto que se quiere imprimir, edx se usa para indicar la longitud de la cadena.

Luego, se imprime el valor de resultado en la salida estándar mediante otra llamada al sistema write con los comandos mov eax, 4, mov ebx, 1, mov ecx, resultado, mov edx, 1 y int 0x80. En este caso, se imprime solo un byte, que es el que se ha guardado previamente en la variable resultado.

Después, se imprime una nueva línea mediante la llamada al sistema write con los comandos mov eax, 4, mov ebx, 1, mov ecx, ln, mov edx, lonln y int 0x80.

Finalmente, se realiza la llamada al sistema exit (identificada por el número 1 en el registro EAX) para salir del programa mediante los comandos mov eax, 1, mov ebx, 0 e int 0x80. El parámetro ebx se usa para indicar el código de salida que se quiere devolver al sistema operativo (en este caso, 0 indica que el programa final.
## Resultados
![image](https://user-images.githubusercontent.com/111895528/222920268-5cd2beb6-a1e9-4545-8504-58539dbb4aaf.png)

## Análisis
Como en la practica anterior de rotación as la izquierda se usan los mismos valores funciona igual que la rotación anterior sin embargo este lo realiza a la derecha esto hace que el resultado sea p investigando un poco mas se encontró que eso se debe a el **flag de pariedad** lo puede estar afectando 

significa que el resultado de la rotación tiene un número par de unos en su representación binaria. Si el valor de PF está establecido en "I" (impar), significa que el resultado de la rotación tiene un número impar de unos en su representación binaria.

### Conclusión
En esta practica hemos visto cómo rotar un byte a la derecha usando la instrucción ror. Además, esta técnica se utiliza para generar un número aleatorio y mostrarlo en la pantalla. La rotación es una operación muy útil en la programación de bajo nivel y permite modificar fácilmente bits de un registro o memoria. En resumen, esta práctica de laboratorio es una buena oportunidad para aprender más sobre las rotaciones y su aplicación en lenguaje ensamblador.
## Referencias
Cruz, G. S. (2021, 12 marzo). Programación en ensamblador para procesadores 80×86 (página 3). Monografias.com. https://www.monografias.com/trabajos-pdf/programacion-ensamblador-procesadores/programacion-ensamblador-procesadores3

Instrucciones de desplazamiento, Rotación y adeudos. (s. f.-b). https://landeroej-lenguajez.blogspot.com/2013/10/instrucciones-de-desplazamiento.html


# PRACTICA 11
## Practica 11 Recibir y mostrar un número en consola
### Resumen
En esta practica, se solicita al usuario que ingrese un número y el número ingresado se imprime en la pantalla. Para esto se utilizan las llamadas al sistema 4 y 3 que se utilizan para escribir en la pantalla y leer desde la entrada estándar, respectivamente.
## Objetivo
Realizar un programa en ensamblador  que capturar un número ingresado por el usuario y mostrarlo en pantalla con un mensaje antes y después del número.

## Introducción
Este programa utiliza una llamada al sistema para imprimir un mensaje a la consola y capturar el número ingresado por el usuario. Cuando se ejecute el programa, solicita al usuario  un número e imprime el número ingresado en la consola.

## Metodología
 
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/da84c44b-92f2-45a0-8bb9-4dc658a03a30)
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/48e0d3fd-3f5a-4586-88ce-0eba8504ccb0)

Este código es un programa simple pero extenso en lenguaje ensamblador NASM que captura un número ingresado por el usuario y lo muestra en la pantalla. Primero, se definen tres cadenas de caracteres en la sección .data: Msg1, Msg2, y Msg3. Msg1 es una cadena que le pide al usuario que ingrese un número, Msg2 es una cadena que muestra el número ingresado, y Msg3 es una cadena que agrega una línea en blanco después de mostrar el número.

Luego, en la sección .text, se usa la llamada al sistema write para mostrar Msg1 en la pantalla. Después, se usa la llamada al sistema read para capturar un número de dos dígitos ingresado por el usuario y almacenarlo en la variable Numero. Luego, se usa write para mostrar Msg2 en la pantalla, seguido de Numero. Finalmente, se usa write para mostrar Msg3 en la pantalla.

El programa termina con la llamada al sistema exit.

### Resultados
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/47566a43-2a85-45c1-990b-3d485acd1926)

El programa comienza definiendo las secciones de datos, BSS y texto. En la sección de datos se definen las cadenas de texto que se utilizarán en el programa, como "Introduce un número", "El número que ingresaste es:", y una cadena vacía para almacenar el número ingresado. En la sección BSS, no se define nada ya que no se necesita almacenar ninguna variable no inicializada.

En la sección de texto, el programa comienza con la declaración de la etiqueta global _start, que es la entrada principal del programa. Luego se usa la llamada al sistema write para imprimir el mensaje "Introduce un número" en la pantalla.

### Conclusiones
En conclusión, la práctica de ingresar un número en lenguaje ensamblador nos ha permitido aprender cómo realizar la captura y almacenamiento de datos numéricos a través de la interacción con el usuario mediante la utilización de llamadas al sistema y el manejo de registros. Además, se ha demostrado la importancia de la correcta definición de las secciones de datos, bss y texto, así como la correcta definición de variables y constantes para el correcto funcionamiento del programa.

## Referencias
No se uso

# Practica 12
## Practica 12 Saltos
### resumen
El siguiente es un ejemplo del uso de instrucciones de salto en lenguaje ensamblador. Los saltos son la principal herramienta de programación para controlar el flujo del programa y tomar decisiones basadas en ciertas condiciones. En lenguaje ensamblador, las instrucciones de salto se utilizan para controlar el flujo del programa, es decir, para modificar la secuencia de ejecución de las instrucciones.

### Objetivo
Aprenda a controlar el flujo de ejecución del programa con saltos condicionales e incondicionales. Esto implica conocer y comprender las distintas instrucciones de bifurcación, así como las condiciones que se deben cumplir para que se ejecuten.

### Introducción
En esta práctica exploraremos el uso de saltos en ensamblador. Los saltos son declaraciones que le permiten mover el flujo de ejecución del programa a otra parte de su código dependiendo de una condición o incondicionalmente. A través de esta práctica aprenderemos a utilizar diferentes saltos en general.

### Metodología 
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/9bf7d33e-2a06-412c-be7d-7f5e844051a1)


Primero se define la sección .data, donde se almacenan las variables y cadenas que se utilizarán en el programa. En este caso, se definen dos mensajes, msg1 y msg2, con sus longitudes correspondientes (lonmsg1 y lonmsg2).

Luego se define la sección .text, donde se encuentra el código del programa. En la etiqueta _start se salta a la etiqueta etiqueta2 usando la instrucción jmp.

La etiqueta etiqueta1 se utiliza para imprimir el mensaje almacenado en msg1 en la consola. Para ello, se utilizan las instrucciones mov para cargar los valores necesarios en los registros y la instrucción int 0x80 para llamar a la interrupción del sistema para imprimir por pantalla.

La etiqueta etiqueta2 se utiliza para imprimir el mensaje almacenado en msg2 en la consola. Se utilizan las mismas instrucciones que en la etiqueta anterior.

Por último, se utiliza la instrucción mov para cargar los valores necesarios en los registros y la instrucción int 0x80 para llamar a la interrupción del sistema para salir del programa.

En resumen, el programa salta a la etiqueta 2 al principio, imprime "Etiqueta 2" en la consola, luego termina el programa. No se ejecuta la parte de imprimir "Etiqueta 1".

### Resultado

En este caso, necesitamos cambiar a la declaración "Etiqueta 2":

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/917edb3b-70c6-41e1-abb2-05621ffddd0b)

### Análisis
Este código muestra cómo se pueden usar los saltos para cambiar el flujo de ejecución de un programa y saltar a diferentes partes del código en función de una determinada condición. Los saltos son una poderosa herramienta que permite a los programadores controlar el flujo de ejecución de un programa y hacer que su código sea más eficiente y mantenible.

### conclusión
Practicar saltos en lenguaje ensamblador es una herramienta muy útil para poder controlar el flujo de ejecución de un programa. Permite la creación de programas más complejos y estructurados, permitiendo la implementación de estructuras de control como ciclos y condiciones.

### Referencias
No han sido usados. 

# Practica 13 
## Practica 13 saltos condicionales
### resumen
Este código es un programa que realiza la división entre dos números ya escritos del código. Si el divisor es cero, se muestra un mensaje de error en la salida estándar.

### Objetivo
Aprender a realizar operaciones aritméticas básicas en lenguaje ensamblador, especialmente la división, y manejar excepciones mediante saltos como la división por cero.

### Introducción
En esta practica aprenderemos a manejar excepciones en el ensamblador x86. En particular, se discutirá la excepción de "dividir por cero", donde se mostrará un mensaje de error al usuario cuando intente dividir un número por cero. Además, también incluirá una función que verifica si un número es cero y muestra el resultado de la división si es posible. 

### Metodología
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/3b0f0490-814a-42fa-a04e-174b88ba7f2a)
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/c0ba3bb3-5911-4760-ba93-26fe167c1497)

Este código realiza una operación de división con un valor fijo de 2 y muestra el resultado por pantalla. Comienza definiendo la sección de datos, donde se almacenan los mensajes que se van a mostrar en pantalla. En la sección de bss se define una variable llamada "resultado" de un byte de tamaño, que será utilizada para almacenar el resultado de la división.

En la sección de texto, comienza la ejecución del programa en la etiqueta "_start". La primera instrucción "mov eax, 4" se encarga de cargar el número de sistema que indica que se va a mostrar un mensaje en pantalla. Luego se limpia el registro edx con la instrucción "mov edx, 0", ya que no se necesita contar la cantidad de caracteres a mostrar. Se carga el número 2 en el registro ebx con la instrucción "mov ebx, 2", que será el valor utilizado para la operación de división.

A continuación, se realiza la división de 2 entre 2, que siempre será 1. Antes de la división se compara si el valor de ebx es igual a 0, en caso afirmativo se salta a la etiqueta "escero". Si el valor es distinto de 0, se realiza la división con la instrucción "div ebx". Luego se agrega el valor de 48 a ebx para convertir el resultado a su valor ASCII, ya que el valor almacenado en ebx es un valor numérico en su representación interna. El valor ASCII de "0" es 48, por lo que se agrega ese valor para convertir el resultado a un carácter imprimible.

A continuación, se muestra el resultado por pantalla utilizando la interrupción de sistema "int 0x80", que se encarga de mostrar el mensaje en pantalla. Finalmente, se salta a la etiqueta "salir" y se termina la ejecución del programa con las instrucciones "mov eax, 1", "mov ebx, 0" e "int 0x80".

### Resultado

### Análisis
El código que se muestra es un programa escrito en lenguaje ensamblador que lee alguna palabra clave y la divide por un número proporcionado por el usuario. Si el usuario proporciona 0 como divisor, el programa muestra un mensaje de error.

### Conclusión
Este ejercicio nos permitió comprender cómo podemos realizar operaciones matemáticas simples en el ensamblador, en este caso, la división. Además, hemos aprendido a manejar las excepciones en ensamblador, especialmente en el caso de la división por 0. Es importante notar que aunque el código es corto, hace uso de muchas de las funciones y características del compilador ensamblador ensamblador , esto nos ayuda a comprender mejor el lenguaje y su funcionamiento. Referencias
No han sido usados. 

