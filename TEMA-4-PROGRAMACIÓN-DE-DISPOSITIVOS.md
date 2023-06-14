## 4.1 El buffer de video en modo texto
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/f370371a-34a4-4f62-aade-c81542be2beb)

Un buffer es un área de memoria para almacenamiento temporal de información, donde se almacenan datos a la espera de ser procesados. Un ejemplo común es la transmisión en búfer, que permite reproducir audio o video sin descargarlos primero al dispositivo. El uso de un búfer de video es muy importante en estas situaciones, ya que ayuda a evitar interrupciones en la reproducción debido a problemas de ancho de banda.


En el modo de texto, la información se muestra utilizando caracteres en lugar de píxeles individuales. La pantalla se representa como un plano con celdas de caracteres, cada una de las cuales contiene una pantalla. Normalmente, el formato de texto utiliza caracteres ASCII. Los mensajes de texto se hicieron populares en la década de 1970 cuando las terminales de texto basadas en video se convirtieron en la norma.

El uso del modo de texto sobre el modo de gráficos ofrece ventajas como menos memoria, captura de pantalla más rápida y requisitos de ancho de banda más bajos para los usuarios remotos. Sin embargo, la principal limitación del modelo de mensaje es que solo se pueden mostrar caracteres predefinidos, lo que puede ser una limitación importante en algunos casos.

Ensamblador usa el modo de texto para mostrar información en la pantalla. Si bien esto puede ser muy eficiente en términos de administración de recursos, puede generar aplicaciones poco amigables para el usuario. 

## 4.2 Acceso a discos en lenguaje ensamblador
El acceso a discos desde ensamblador es complejo y requiere comprender varios conceptos para utilizarlo de manera efectiva.

El primer concepto importante es que, para leer o escribir en un disco, se deben utilizar bloques de bytes en lugar de un byte a la vez. Esto se debe a que el acceso implica movimientos mecánicos del disco y la información se almacena en sectores. El proceso de acceso a disco no es realizado por la CPU directamente, sino que se envían comandos a la interfaz que maneja la unidad de disco. Esta interfaz se encarga de leer o escribir la información en el área de acceso directo a memoria o DMA (Direct Memory Access), que es un espacio de memoria especial para estos procesos.

El segundo concepto importante es la estructura física de un disco de almacenamiento. Los discos están conformados físicamente por discos llamados "caras", que se dividen en anillos concéntricos conocidos como "pistas" (tracks). Cada pista se divide en un número determinado de "sectores", que son las divisiones más pequeñas.

## 4.3 Programación del puerto serial
En lenguaje ensamblador, se puede utilizar el puerto serial para el intercambio de datos. Para lograrlo, se puede utilizar la interrupción 14H de la ROM-BIOS para configurar, leer, escribir o simplemente conocer el estado del puerto. Cada una de estas opciones es un servicio de la interrupción y se selecciona a través del registro AH, como se muestra en la tabla.

En todos los casos, el registro DX debe contener el número del puerto serie. El primer puerto, COM1, se especifica como 00h.
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/ff3fe456-a009-429f-9737-3c1b069e4825)

## 4.4 Programación del puerto paralelo

Antes de utilizar el puerto paralelo, es importante comprender que está compuesto por los siguientes tipos de pines:

* Pines de estado: Proporcionan información al sistema, al igual que los pines de control.
* Pines de datos: Son los más importantes, ya que transmiten información crucial utilizada para mostrar las salidas de datos.

En lenguaje ensamblador, se puede leer un dato del puerto mediante la instrucción IN, o escribir un dato en el puerto con la instrucción OUT. En ambos casos, el registro AL debe participar activamente en la instrucción, ya sea como fuente (en operaciones de escritura) o como destino (en operaciones de lectura) del dato. A continuación, se presentan los siguientes casos:

OUT DX, AL: Transfiere el contenido del registro AL al puerto DX.
IN AL, DX: Transfiere el contenido del puerto DX al registro AL.
Es importante destacar que el número del puerto sobre el cual se realizará la transferencia de datos debe estar especificado en el registro DX, a excepción de los casos en los que el número del puerto es inferior a 255 (FFh), en los cuales la instrucción de lectura o escritura puede referirse directamente al puerto.

La programación del puerto paralelo en lenguaje ensamblador es la opción más sencilla en comparación con otras alternativas de entrada y salida de datos.

## 4.5 Programación híbrida
La programación híbrida es una técnica que combina el uso de lenguaje ensamblador con lenguajes de alto nivel, permitiendo aprovechar las ventajas y características de cada uno de ellos en un mismo programa. Esta aproximación tiene como objetivo mejorar la velocidad y eficiencia de los programas resultantes.

Un ejemplo común de programación híbrida es la combinación de lenguaje ensamblador con lenguajes como C o C++. En este enfoque, se utilizan el lenguaje de alto nivel para la estructura general del programa y las tareas más complejas, mientras que el lenguaje ensamblador se emplea para optimizar secciones críticas del código.

El lenguaje Turbo Pascal es un ejemplo que permite la programación híbrida de manera sencilla. Este lenguaje permite escribir procedimientos y funciones en código ensamblador y utilizarlos como parte de programas escritos en Pascal. Para indicar que una sección de código está escrita en ensamblador, se utilizan las palabras reservadas Assembler y Asm.
## 