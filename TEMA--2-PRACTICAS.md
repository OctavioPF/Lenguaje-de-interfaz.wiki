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

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/025a0d8d-ff75-4881-bb45-f488fb5dc355)



Ahora colocaremos dos bloques frente al final del camino de redstone que llevamos, sobre estos bloques colocaremos antorchas, y justo encima de las antorchas colocaremos dos bloques y un bloque de redstone. en la parte superior está a la altura de las antorchas y justo entre ellas Como se muestra en la imagen:
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/00c23e44-1688-4a98-8994-b6f6fada7ecf)



En la parte trasera de los bloques que hemos colocado pondremos una antorcha encima del bloque con redstone, también pondremos redstone detrás de las antorchas y algunas antorchas debajo. Como se muestra en la siguiente imagen:

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/a9640040-87de-4671-81f1-18280a72363a)


Ahora para el portal haremos un pequeño camino de bloques comenzando con un bloque entre las dos antorchas que colocamos anteriormente, y allí haremos las escaleras, pondremos el camino de redstone y lo llevamos a un lado, y finalmente poner el pistón.

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/5e1d73b1-760e-4da2-a311-89358f891ea9)


Finalmente, con las dos antorchas detrás de los bloques, crearemos un camino que conduce al lado opuesto y quizás coloquemos un pistón que será el pistón que representará la suma. Y es así como tenemos un medio sumador funcionando de la siguiente manera, toma dos bits de entrada representados por las palancas y dependiendo de como se activen da resultados   
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/52633f73-9eab-45ff-8e42-f1fdd80f3ac3)

### Resultados
Aquí se muestra el circuito ya completo 

![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/84693145-1cec-48b5-8d0a-696b04599d68)

 usamos puertas lógicas AND, OR y NOT, que permiten nosotros para intercambiar valores de antorchas de redstone y dependiendo de la condición (valor de entrada) las variables de salida mostrarán el resultado. En cualquier caso, una comprensión más clara está en el video sobre las referencias de este método.


### Análisis
La práctica se ha realizado con éxito y se ha comprobado que medio sumador funciona correctamente tanto en la tabla de verdad como en el videojuego Minecraft. Esto muestra que el uso de la puerta lógica es correcto.

### Conclusión
Al implementar el medio sumador en Minecraft, es posible comprender de una manera más realista e interesante cómo funcionan las puertas lógicas básicas como AND, NOT y OR. Esto nos permite reafirmar conocimientos previos y comprender mejor cómo funcionan estas herramientas en la lógica de los circuitos electrónicos. Además, utilizar los videojuegos como herramienta didáctica permite una mayor interacción y motivación de los alumnos, o al menos en mi caso, hace que el proceso de aprendizaje sea más ameno y útil. Con todo, esta experiencia es una forma divertida y efectiva de aprender sobre puertas lógicas y su aplicación en la construcción de circuitos electrónicos.

### Referencias 
A. (2022a, diciembre 12). ▷▷▷ ¿Qué es un medio sumador? (Actualizado 2023). Krypton Solid. https://kryptonsolid.com/que-es-un-medio-sumador/
A. (2023). ¿Qué es un medio sumador? - definición de techopedia. Icy Science. https://es.theastrologypage.com/half-adder
# PRACTICA 2
## Resumen
Basándonos en el código ya echo el cual  imprime la cadena **"hola mundo"** , vamos a investigar cada parte de  este código para ver su funcionamiento y poder observar lo importante da cada palabra y el por que debe de estar presente 
## Objetivo
 El objetivo principal de esta practica es el analizar cada parte del código de **hola mundo** para poder entender de mejor manera su funcionamiento de cada parte
## Introducción
En esta practica se realizo un programa el cual imprime un mensaje *"hola mundo"**  en la consola utilizando el lenguaje ensamblador y de la misma manera conocer cada parte del código
## Metodología
### explicación de lo realizado 
En la sección .data del programa, definí una cadena de caracteres llamada mensaje que contiene el mensaje "Hola mundo" seguido de un carácter que da salto de linea pero que esta en numero ASCII y el retorno de carro que también esta en ASCII que corresponden al **10 y 13**

En la sección **.text** del programa, utilicé la etiqueta **_start** este indica el punto de entrada del programa también lo podemos tomar como que aquí comienzan las instrucciones Luego, utilicé instrucciones 
que ayudaron primeramente a llamar la función **write** del sistema lo siguiente fue decirle al sistema que la salida iba a ser estándar, se debe de guardar la dirección del mensaje y después se debe de saber la longitud del mensaje  y se llama al sistema

   ` mov eax, 4 `    
    
   ` mov ebx, 1 `    

`mov ecx, mensaje`

   ` mov edx, 14 `       

`int 0x80`
  
Finalmente, utilicé otras líneas para salir del programa exitosamente  el cual solo corresponde a 3 Líneas de código

`mov eax, `

`xor ebx, ebx`

`int 0x80`

cada una de esta líneas se trato de explicar con puros comentarios que ayuden entender cada parte del código
## Resultados
este es el código realizado con todo sus comentarios que ayuden a su  mejor comprención


![image](https://user-images.githubusercontent.com/111895528/221331179-77f722d3-5410-4654-a087-3b733a5e966b.png)
``


por otra parte tenemos que compilar y ejecutar el programa el cual se hace mediante la terminal de Linux

![image](https://user-images.githubusercontent.com/111895528/221332015-3f09b932-2457-4001-b8ad-8d8ef42645e3.png)

## Análisis
El resultado fue el esperado se comprendio  de manera mejor si nos enfocamos en que cada palabra que se escribe tiene un por que en el lenguaje ensamblador se logro completar el objetivo de la practica

##Conclusiones
En conclusion existe mucha informacion de este lenguaje y se debe de comprender la importancia de cada linea ya que esto puede causar errores si llegamos a utilizar otras palabras el cual se desconoce su objetivo en este lenguaje 
## Referencias

Vasquez, J. (2021, 13 diciembre). ¿Ensamblador?, ¿Lenguaje maquina?, Escribiendo un Hola mundo 🔥. Medium. https://jimmyvazz.medium.com/ensamblador-lenguaje-maquina-escribiendo-un-hola-mundo-beafd9848576

Laureano, A. (2019, 30 enero). Tarea 1: Hola Mundo en Lenguaje Ensamblador. https://pythonambrocioisaias.blogspot.com/2019/01/emu8086-turbo-assambler-selecciona-la.html

# PRACTICA 3
## Resumen
en esta practica se realizo un programa que se encargara de hacer una  suma de dos dígitos en lenguaje ensamblador 
## Objetivo
Realizar la suma de 2 números analizando el código para entender el comportamiento del programa y como interactúa con los recursos de la pc
En esta practica se desarrollo el programa con la ayuda del profesor siguiendo instrucción por instrucción y saber como se comportaba y lo que hace cada palabra reservada que se utilizaron 
## Metodología
iniciamos en la sección de datos el cual se definió una variable que se llama **resultado **y tiene un 0 de valor y con un salto de linea 

Nos pasamos en la sección de **.text** en esta es donde se le dice al sistema que aquí va a empezar el programa, empezamos por guardar los valores de la suma y convertimos el resultado a un valor ASCII sumando 48  (el código ASCII para el carácter '0') y se guarda en la variable 'resultado'.

se llama al sistema la función **write** para imprimir el valor resultante y ya por ultimo tenemos que poner el bloque de código para salir del sistema

![image](https://user-images.githubusercontent.com/111895528/221339433-45d685a9-4cef-48ac-ac2b-b502a3be6e57.png)


## Resultados
En esta practica se logro el objetivo de realizar la suma de 2 dígitos y su ejecución se realizo correctamente y sin ninguna complicación

![image](https://user-images.githubusercontent.com/111895528/221339244-e0ac03a5-3997-4647-a167-0e183625b539.png)

## Análisis
Al momento de ir analizando cada parte del código se facilito su entendimiento y como es su funcionamiento al realizar una suma

## Conclusiones
En conclusión la practica es fácil sin embargo es necesario para ir entendiendo poco a poco las funciones que se estén ocupando para realizar estas practicas
## Referencias
colaboradores de Wikipedia. (2022, 26 noviembre). Lenguaje ensamblador. Wikipedia, la enciclopedia libre. https://es.wikipedia.org/wiki/Lenguaje_ensamblador

Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos

Suma y resta en lenguaje ensamblador. (2013, 8 junio). Cursos gratis. https://conocimientosweb.net/dcmt/ficha5435.html


# PRACTICA 4
## Resumen
En esta practica se realizo un programa que es la resta de dos numero el cual es el 8 y el 1 como resultado debe de dar 7 
## Objetivo
 Realizar la resta que de como resultado un valor  e imprimirlo en pantalla
## Introducción
En esta practica se realiza una resta de dos números estos se encuentran 
## Metodología

La carga de valores en los registros se realiza mediante la instrucción "mov", que significa "mover", se cargan los valores que se encuentran en las direcciones de memoria "A" y "B" en los registros "eax" y "ebx".

Una vez que se han cargado los valores en los registros adecuados, podemos realizar la operación de resta. La instrucción para restar es "sub", que significa "restar".

se resta el valor en el registro "ebx" del valor en el registro "eax" y se almacena el resultado en el registro "eax".

Finalmente, se guarda el resultado en la dirección de memoria deseada mediante la instrucción "mov". Es importante mencionar que la dirección de memoria debe estar correctamente alineada para el tamaño de los datos que se van a almacenar.
Para entender mucho mejor el código se agregaron comentarios para su entendimiento

![image](https://user-images.githubusercontent.com/111895528/221366680-54fcdc38-ca90-4966-93c7-a6cec0a2898b.png)

## Resultados
Los Resultados obtenidos son los que se esperaron al compilar y ejecutar el programa se obtiene el valor  que se esperaba obtener 

![image](https://user-images.githubusercontent.com/111895528/221366858-4dcf6b99-e283-46c0-8bc2-8b3da22da6f1.png)

## Análisis

SE utilizo el programa para realizar la resta de un 8 menos 1 esto es muy parecido a la practica anterior lo que cambia es la palabra  que se reserva para realizar la operación

## Conclusiones

la resta en lenguaje ensamblador en Linux es un proceso detallado que implica cargar los valores que se van a restar en los registros adecuados, realizar la operación de resta utilizando la instrucción **"sub"**, y guardar el resultado en la dirección de memoria deseada utilizando la instrucción **"mov"**

## Referencias

Ensamblador - restar en ensamblador. (s. f.). https://www.lawebdelprogramador.com/foros/Ensamblador/649100-restar-en-ensamblador.html

suma,resta,multiplica,divide. (s. f.). http://mis-algoritmos.com/ejemplos/asm-284.html

# PRACTICA 5
## Resumen
En esta practica se realiza la multiplicación entre dos números, obteniendo de esta forma el resultado en la consola. Es un programa similar a las prácticas de suma y resta, sin embargo  la multiplicación se realiza utilizando la instrucción **mul**, que multiplica dos valores y almacena el resultado en un registro 
## Objetivo
Realizar una multiplicación de 2 números en lenguaje ensamblador en Linux 
## Introducción
En esta practica la cual es parecida a las anteriores se debe de hacer una operación que es la multiplicación de 2 números se debe de tener en cuenta que se puede  realizar una multiplicación en ensamblador utilizando la instrucción mul. 

## Metodología
 La sección ".bss" se utiliza para definir variables no inicializadas aqui definimos una región de memoria reservada para almacenar una variable llamada "resultado", con un tamaño de 1 byte

En la seccion **.text** como ya se sabe es donde inician las instrucciones como en practicas anteriores se toma los dos valores y se guardan

 después se realiza la multiplicación entre los valores almacenados en los registros AX y CX. El resultado se almacena en los registros

lo siguiente a realizar es agregar el valor ASCII de '0' al resultado en el registro AX para convertirlo en un carácter. El valor ASCII de '0' es 48 en decimaly se debe de mover el valor del registro AX al byte reservado en la sección BSS llamado "resultado". 
y ya por ultimo debemos de escribir el bloque de codigo para imprimir 
y le decimos al sistema que la salida sea correcta del programa 

![image](https://user-images.githubusercontent.com/111895528/221367920-71da548f-f44f-427d-91b5-3f0b5822e008.png)

## Resultados
al compilar y ejecutar esta practica no ase mostraron errores y se llego al resultado que se quería llegar  

![image](https://user-images.githubusercontent.com/111895528/221368441-fb117c89-5563-412b-9025-08216f5446f5.png)

## Análisis
se realiza la multiplicación de dos valores, 3 y 2, y se muestra el resultado por pantalla.
el programa realiza una simple operación de multiplicación en ensamblador, convierte el resultado en un carácter ASCII y lo muestra en la salida estándar. Finalmente, el programa sale sin errores.

## Conclusiones

En conclusión, este programa muestra cómo realizar una operación de multiplicación simple, cómo convertir el resultado en un carácter ASCII y cómo imprimirlo en la salida estándar. Además, también muestra cómo salir correctamente del programa. Es un buen ejemplo para entender los conceptos básicos de la programación en ensamblador y su relación con el sistema operativo.
## Referencias

Multiplicación en lenguaje ensamblador. (2013, 11 julio). Cursos gratis. https://conocimientosweb.net/dcmt/ficha17058.html

Ensamblador - UNA SIMPLE MULTIPLICACION. (s. f.). https://www.lawebdelprogramador.com/foros/Ensamblador/16757-UNA-SIMPLE-MULTIPLICACION.html

J. (s. f.-a). Operaciones Aritméticas en Assembler con emu8086. CodeMyN. https://codemyn.blogspot.com/2017/09/operaciones-aritmeticas-en-assembler.html

# PRACTICA 6
## Resumen
El código primero reserva un byte en la sección ".bss" para almacenar el resultado de la división. Luego, en la sección ".text", los valores se cargan en los registros necesarios antes de realizar la división. El resultado se convierte a ASCII y se almacena en la variable "resultado". Luego se imprime el resultado en la pantalla usando la llamada al sistema "write". Finalmente, el programa sale usando la llamada al sistema para salir


## Objetivo
Realizar un programa en ensamblador  que realice la división de 2 números e imprima el resultado 

## Introducción
programa en lenguaje ensamblador que divide dos números y muestra el resultado en la pantalla. Este programa utiliza las instrucciones básicas de ensamblador, como cargar valores en los registros, realizar operaciones aritméticas y realizar llamadas al sistema para imprimir en pantalla y salir del programa.

## Metodología
 La sección ".bss" se utiliza para definir variables no inicializadas aquí definimos una región de memoria reservada para almacenar una variable llamada "resultado", con un tamaño de 1 byte

En la sección **.text** como ya se sabe es donde inician las instrucciones como en practicas anteriores se toma los dos valores y se guardan

 después se realiza la división entre los valores almacenados en los registros. El resultado se almacena en los registros

lo siguiente a realizar es agregar el valor ASCII de '0' al resultado en el registro AX para convertirlo en un carácter. El valor ASCII de '0' es 48 en decimal se debe de mover el valor del registro AX al byte reservado en la sección BSS llamado "resultado". 
y ya por ultimo debemos de escribir el bloque de código para imprimir 
y le decimos al sistema que la salida sea correcta del programa 

![image](https://user-images.githubusercontent.com/111895528/221369435-af26f040-a81e-4227-9425-a7be9dea4503.png)


## Resultados
Como se espero los resultados que se obtuvieron son los correctos ya que se realizo la división de 2 números que era 2 entre 8 y debe de dar 4 

![image](https://user-images.githubusercontent.com/111895528/221369561-8c0327f5-ff4c-4060-b6cb-01485dfb0144.png)

## Análisis
Este código es un ejemplo simple de cómo trabajar con operaciones aritméticas básicas en este caso es la división  en ensamblador y cómo imprimir valores en la pantalla utilizando llamadas al sistema.


## Conclusiones
En conclusión, este programa muestra cómo realizar una operación de división simple, cómo convertir el resultado en un carácter ASCII y cómo imprimirlo en la salida estándar. Además, también muestra cómo salir correctamente del programa. Es un buen ejemplo para entender los conceptos básicos de la programación en ensamblador 
## Referencias

Maldonado, G., & Perfil, V. T. M. (s. f.). 1. División en lenguaje ensamblador. https://linterfazgmo.blogspot.com/2019/02/1-division.html

¿Como dividir en lenguaje ensamblador? (2018, 27 diciembre). Stack Overflow en español. https://es.stackoverflow.com/questions/225866/como-dividir-en-lenguaje-ensamblador


*************************************************************************************************************************************

# PRACTICA 7
## Resumen
En esta practica se realizo un desplazar un bit hacia el lado  izquierdo una cantidad determinada esto nos ayuda a visualizar como es su comportamiento al momento de realizar un desplazamiento y muestra el resultado en la consola 

## Introducción
Este programa en lenguaje ensamblador que realiza un desplazamiento hacia la izquierda se puede definir como que se utiliza para desplazar los bits de un registro a una memoria hacia la izquierda

## Metodología
 
Las palabra reservada la cual es para realizar el desplazamiento a ala izquierda es **shl** el cual se debe debe de aclarar  que esta es una multiplicación por 10 en binario se multiplica por 2 un ejemplo el cual fue el que se utilizo es el valor 1010 el cual al realizar el desplazamiento hacia la izquierda da como resultado el valor de 10100


mediante el código que fue realizado se tuvo que guardar el valor de 2 que se guardo en ebx después en este mismo registro se utiliza ola palabra  que hace el desplazamiento a la izq. y lo ultimo que se debe de hacer es realizar una impresión del valor y salir correctamente del programa
![image](https://user-images.githubusercontent.com/111895528/222917943-001544b8-212a-436a-ae24-aba7ca07b320.png)
## Resultado
Como se observa el resultado que imprime es el 4 como anteriormente se deijo el desplazamiento a la izq. es una multiplicacion el dato inicial es un 2 por lo tanto es correcto su funcionamiento

![image](https://user-images.githubusercontent.com/111895528/222918391-592e251a-34c6-4135-85d3-1f7476e1cd60.png)


## Análisis
Este es conocido como **_shift left_** como se observo necesita 2 datos para funcionar el cual es el el valor que se desea desplazar y el valor que diga cuantos desplazamientos dará

## Conclusiones
este es de gran ayuda en varias aplicaciones como la división y multiplicación por potencias de 2 

## Referencias
T. (2023, 3 marzo). Operadores de desplazamiento a la izquierda y a la derecha (' ’). https://learn.microsoft.com/es-es/cpp/cpp/left-shift-and-right-shift-operators-input-and-output?view=msvc-170

Instrucciones de Desplazamiento, Rotación y Adeudos. (s. f.). http://hernandez-gonzalez-lenguajes.blogspot.com/2013/10/instrucciones-de-desplazamiento.html


# PRACTICA 8
## Resumen
En esta practica re realizo eñl desplazamiento a la derecha el cualñ sirvio para ver como es su funcionamiento de igual manera se nos enseño que podemos realizar el salto de linea y retorno con una secuencia de comandos 

## Objetivo
Realizar un programa en ensamblador  que realice **Desplazamiento** a la derecha

## Introducción
programa en lenguaje ensamblador que realiza un desplazamiento hacia la derecha . Este programa utiliza la instruccion básicas shr para realizar el desplazamiento pra que funcione se necesita de 2 datos los cuales son el nuemro y cuantos salto se rewaliozaran


## Metodología
En la seccion de .data se uso 2 comandos los cuales sirven para mas adelante realizar el salto de linea automatico
sequido de esto se realizo por guardar los 2 datos que  se necesitan para realiozar el desplazamiento los cuales son el 8 y el 1 

El 8 es el numero al quye se le realizara el desplazamiento a la derecha y se guarda en "ebx"

De igual manera el 1 es el numero que se usa con la etiqueta "shl" 
y por ultimo con la secuencia de comandos se imnprime el valor ya con el desplazamiento, tam,bien se realiza la impresion del salto de linea y el retorno

 ![image](https://user-images.githubusercontent.com/111895528/222918921-8e133c4b-6f45-4ed5-82f8-86acd4894870.png)
## Resultados

Este es conocido como shift right como se observo necesita 2 datos para funcionar el cual es el el valor que se desea desplazar y el valor que diga cuantos desplazamientos dará

![image](https://user-images.githubusercontent.com/111895528/222919008-376dd764-4411-4a26-9c10-ec60d18ffb7f.png)

## Análisis
como en la practica pasada se necesita que tenga 2 datos para realizar el desplazamiento a la derecha.
Estos valores era el 8 el cual es el valor que se le va a realizar el desplazamiento y el otro valor es el 1 el cual son los desplazamientos a realizar
como resultado da 4 por que se realiza una división con múltiplo de 2 por lo tanto el resultado es correcto
## Conclusiones

## Referencias
T. (2023, 3 marzo). Operadores de desplazamiento a la izquierda y a la derecha (' ’). https://learn.microsoft.com/es-es/cpp/cpp/left-shift-and-right-shift-operators-input-and-output?view=msvc-170

Instrucciones de Desplazamiento, Rotación y Adeudos. (s. f.). http://hernandez-gonzalez-lenguajes.blogspot.com/2013/10/instrucciones-de-desplazamiento.html


# PRACTICA 9
## Resumen

## Objetivo
Realizar un programa en ensamblador  que realice **Rotacion** a la izquierda

## Introducción
programa en lenguaje ensamblador que realiza un rotacion hacia la izquierda. Este programa utiliza la instruccion básica rol
## Metodología
 
![image](https://user-images.githubusercontent.com/111895528/222919308-bff2dfd3-a11c-4f1d-baae-0b18cfeb66fe.png)

## Resultados
![image](https://user-images.githubusercontent.com/111895528/222919534-afc1ee88-6352-4a5d-99c6-ea75cbe6b2ca.png)

## Análisis

El resultado es un poco confuso de explicar como es que llega a ese resultado lo que realiza es convertir el numero a binario en este caso es el 128 y como realiza una rotación a la izquierda el valor cambia de posición hacia el otro lado por lo tanto al convertirlo a decimal el resultado da 1
## Conclusiones

## Referencias


# PRACTICA 10
## Resumen

## Objetivo
Realizar un programa en ensamblador  que realice **Rotacion** a la derecha

## Introducción
programa en lenguaje ensamblador que realiza un rotación hacia la izquierda. Este programa utiliza la instrucción básica
## Metodología
 
![image](https://user-images.githubusercontent.com/111895528/222920205-1516e4f5-995d-44cd-a522-7967b40aea59.png)

## Resultados
![image](https://user-images.githubusercontent.com/111895528/222920268-5cd2beb6-a1e9-4545-8504-58539dbb4aaf.png)

## Análisis
Como en la practica anterior de rotación as la izquierda se usan los mismos valores funciona igual que la rotación anterior sin embargo este lo realiza a la derecha esto hace que el resultado sea p investigando un poco mas se encontró que eso se debe a el **flag de pariedad** lo puede estar afectando 

significa que el resultado de la rotación tiene un número par de unos en su representación binaria. Si el valor de PF está establecido en "I" (impar), significa que el resultado de la rotación tiene un número impar de unos en su representación binaria.

## Conclusiones

## Referencias


# PRACTICA 11
## Resumen
En esta practica, se solicita al usuario que ingrese un número y el número ingresado se imprime en la pantalla. Para esto se utilizan las llamadas al sistema 4 y 3 que se utilizan para escribir en la pantalla y leer desde la entrada estándar, respectivamente.
## Objetivo
Realizar un programa en ensamblador  que capturar un número ingresado por el usuario y mostrarlo en pantalla con un mensaje antes y después del número.

## Introducción
Este programa utiliza una llamada al sistema para imprimir un mensaje a la consola y capturar el número ingresado por el usuario. Cuando se ejecute el programa, solicita al usuario  un número e imprime el número ingresado en la consola.


## Metodología
 
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/da84c44b-92f2-45a0-8bb9-4dc658a03a30)
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/48e0d3fd-3f5a-4586-88ce-0eba8504ccb0)

 Se deben definir tres cadenas  en la sección .data: Msg1, Msg2 y Msg3. Msg1 es una cadena que solicita al usuario que ingrese un número, Msg2 es una cadena que muestra el número ingresado y Msg3 es una cadena que agrega una línea en blanco después de que se muestra el número. 
 En la sección .text se usa la llamada del sistemapara mostrar Msg1 en la pantalla, despues de esto se usa la llamada al sistema de lectura para capturar el número de dos dígitos ingresado por el usuario y lo almacena en una variable de número y se usa write para mostrar Msg2 en la pantalla seguido de un número y finaliza el sistema
## Resultados
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/47566a43-2a85-45c1-990b-3d485acd1926)


## Análisis
Como se observa el funcionamiento del programa cumple satisfactoriamente la funcion del programa nos mnda un mesaje pidiendo un numero e imprime los mismo

## Conclusiones
Este es un ejemplo que nos ayudara a realizar programas mas completos que nos pidan un dato
## Referencias
No se ocupo


