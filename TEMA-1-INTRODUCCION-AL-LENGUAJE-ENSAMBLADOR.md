# 1.1 Importancia del lenguaje ensamblador
primeramente se debe de conocer que es el lenguaje ensamblador el cual es de bajo nivel utilizado para programar directamente en el lenguaje maquina 
La importancia del ensamblador radica principalmente en el hecho de que trabaja directamente con el microprocesador. Por lo tanto, debes conocer su funcionamiento interno. La ventaja es que puede realizar cualquier programa que no sea compatible con el lenguaje de alto nivel. También los programas en lenguaje ensamblador usan menos memoria, contiene un conjunto de memorias que son las instrucciones básicas para computadoras, microprocesadores, microcontroladores y otros circuitos integrados programables. Implementa una representación simbólica de código de máquina binario y otras constantes necesarias para una arquitectura de procesador programable, y es la representación más directa de código de máquina específico de la arquitectura que puede usar un programador. por las ventajas que este lenguaje ofrece todavía es utilizado sin embargo solo para casos específicos por lo cual no es muy comúnmente utilizarlo para programar ya que existen los lenguajes de alto nivel y estos mismos tienen un mejor entendimiento con la maquina y el programador 

El lenguaje ensamblador sigue siendo importante en la industria de la tecnología por varias razones como es la **_optimización de rendimientos_** ya que que este tiene un mejor control mas fino del hardware, también es comúnmente usado en la programación de **_Sistemas embebidos_** donde se requiere de recursos limitados y el tamaño del código es critico, es usado en **_Revisión de ingenierías_** el cual es el proceso de descompilar y analizar el código para comprender su funcionamiento.
 # 1.2 El procesador y sus registros internos
El procesador es un circuito electrónico que funciona a la velocidad de un reloj interno, gracias a un cuarzo que es sometido a una corriente eléctrica y hace que envié pulsos el cual son comúnmente llamados pines.
sus partes se pueden dividir en dos que son partes lógicas (Unidad de control, Unidad de aritmética y Lógica, Registros ) y partes físicas(Encapsulado, Zócalo, Chipset, Memoria Cache).

### **Componentes principales de una computadora**
* Unidad Central de Procesamiento: Es el cerebro de la computadora se encarga de realizar cálculos y ejecutar programas
* Tarjeta Madre: Es el componente principal y conecta todos los componentes
* Memoria RAM: Almacena datos y programas que se están ejecutando
* Disco Duro: Almacena archivos y programas permanentes de la computadora
* Tarjeta de Video: Encargada de generar señal de video para la pantalla
* Fuente de Poder: Proporciona energía a todos los componentes
* Pantalla: Muestra la información  en la computadora
* Teclado y Mouse: dispositivos de entrada
![](https://www.profesionalreview.com/wp-content/uploads/2019/11/Jerarquia_memoria-1.png)

 Un registro es una memoria de alta velocidad y poca capacidad, integrada en el microprocesador
## tipos de registros
Los registros del procesador se dividen o clasifican según la finalidad a la que sirven o las instrucciones a las que están destinados.

**registros de datos:** Almacenan valores de datos numéricos como caracteres en minúsculas o comandos. Los procesadores más antiguos tenían un registro de datos especial: el acumulador, que se usaba para ciertas operaciones.

**Grabación de memoria (MDR):** Este es el que mencionamos anteriormente, este es un registro ubicado en el procesador y conectado al bus de datos. Tiene una pequeña capacidad y alta velocidad para escribir o leer datos de un bus que se dirige a la memoria o un puerto de E/S, es decir, a un dispositivo periférico.

**registros de direcciones:** Almacenan las direcciones utilizadas para acceder a la memoria principal o memoria principal que comúnmente llamamos ROM o RAM. En este sentido podemos ver procesadores con registros que solo se utilizan para almacenar direcciones o valores numéricos.

**Registro de propósito general (GPR):** Estos son registros utilizados para almacenar direcciones o datos generales. Es un tipo de registro mixto sin función específica.

**Registro de propósito especial (SPR):** En este caso, estamos tratando con registros que almacenan datos sobre el estado del sistema, como un registro de estado o un puntero de instrucción. Se pueden combinar con PSW (Palabra de estado del programa).



# 1.3 La memoria principal(RAM)
Como ya se conoce la memoria RAM(Random Access Memory) es La memoria principal en las computadoras las cual usa para retener temporalmente documentos , datos o porciones de programas que el microprocesador o el usuario de la computadora este utilizando en ese momento, cuando se desea utilizar un programa o un archivo de datos las instrucciones y la información se carga previamente en la memoria RAM

La unidad central de proceso es uno de los componentes más importantes en el equipo. Es el lugar donde se realizan diversas tareas y se genera una salida. Cuando el microprocesador completa la ejecución de un conjunto de instrucciones, y está listo para realizar la siguiente tarea, recupera la información que necesita de la memoria RAM

### Partes de la memoria
![](http://3.bp.blogspot.com/-htv9z5800Jc/VG_Mz4e4uFI/AAAAAAAAASU/XAiDMTUkzsk/s1600/DIMM_Original.png)

1. **Tarjeta:** es una placa plástica sobre la cual están soldados los componentes de la memoria
1. **Chips:** Son módulos de memoria volátil
1. **Conector:** base de memoria que se inserta en la ranura especial
1. **Muesca:** indica la posición correcta dentro de la ranura de memoria
1. **Módulos de memoria:** se compone de circuitos integrados soldados sobre un circuito impreso independiente
# 1.4 El concepto de interrupciones

Una interrupción es una instrucción que detiene la ejecución de un programa para darle tiempo de procesador a otro proceso más importante. El utilizar una interrupción en ensamblador permite al procesador llevaimg4r a cabo funciones especiales predefinidas por ensamblador llamadas servicios, las cuales permiten entre otras cosas el desplegar información.
Una interrupción es el rompimiento en la secuencia de un programa para ejecutar un programa especial y las interrupciones se separan en dos tipos, que son de DOS (dependientes del sistema operativo) y de BIOS (dependientes del hardware).

**Interrupciones por Hardware**

Estas son asíncronas a la ejecución del procesador, es decir, se pueden producir en cualquier momento independientemente de lo que esté haciendo el CPU en ese momento

**Interrupciones por Software**

Son aquellas generadas por un programa en ejecución. Para generarlas, existen distintas instrucciones en el código máquina que permiten al programador producir una interrupción.

**Interrupciones de nivel alto** 

Son aquellas con alta prioridad y se maneja de forma inmediata por la CPU

**Interrupciones de nivel bajo**

Son aquellas de baja prioridad y se maneja en el orden en que se reciben

**Interrupciones de servicio**

Proporcionan un servicio especifico a la CPU como la gestión del reloj o de entrada y salida de datos

**Interrupciones de tiempo**

Son generados por un CPU para indicar que ha transcurrido un tiempo especifico


# 1.5 Llamadas a servicios del sistema
Una llamada al sistema es un método o función que puede invocar un proceso para solicitar un cierto servicio al sistema operativo. Dado que el acceso a ciertos recursos del sistema requieren la ejecución de código en modo privilegiado, el sistema operativo ofrece un conjunto de métodos o funciones que el programa puede emplear para acceder a dichos recursos. En otras palabras, el sistema operativo actúa como intermediario, ofreciendo una interfaz de programación (API) que el programa puede usar en cualquier momento para solicitar recursos gestionados por el sistema operativo.

Cuando una llamada al sistema es invocada, la ejecución del programa que invoca es interrumpida y sus datos son guardados, en el bloque de control de proceso o PCB (Process Control Block) para poder continuar ejecutándose posteriormente.

Las categorías de las llamadas a servicios son las siguientes:

_**Comunicaciones:**_

Esta categoría consta de las acciones relacionadas con mensajes, como es crear la conexión, enviar y recibir mensajes, transferir información de estado y eliminar la conexión.

_**Control de proceso:**_

Consta de crear, cargar, ejecutar, abortar y terminar un proceso, así como obtener y establecer atributos, liberar memoria o esperar un suceso.

_**Manipulación de archivos:**_

Esta categoría consiste de crear, abrir, leer, obtener atributos, establecer atributos, cerrar y eliminar archivos.

_**Manipulación de información:**_

Acciones que requieren obtener datos del sistema, como por ejemplo la fecha y hora pertenecen a esta categoría.

_**Manipulación de periféricos:**_

Cualquier acción que requiera utilizar un periférico, como solicitar, escribir, leer, obtener y establecer atributos y liberar periférico pertenece a esta categoría.
Cuando el campo de dirección especifica un registro del procesador, la instrucción se dice que está en el modo de registro

# 1.6 Modos de direccionamiento

Los modos de direccionamiento son las diferentes maneras de especificar un operando dentro de una instrucción en lenguaje ensamblador. Un modo de direccionamiento especifica la forma de calcular la dirección de memoria efectiva de un operando mediante el uso de la información contenida en registros y/o constantes, contenida dentro de una instrucción de la máquina o en otra parte.
### Tipos de direccionamiento

_**Implícito:**_

En este modo de direccionamiento no es necesario poner ninguna dirección de forma explícita, ya que en el propio código de operación se conoce la dirección de el/los operando/s al (a los) que se desea acceder o con el/los que se quiere operar.

**_Inmediato:_**

En la instrucción está incluido directamente el operando.
En este modo el operando es especificado en la instrucción misma. En otras palabras, una instrucción de modo inmediato tiene un campo de operando en vez de un campo de dirección. El campo del operando contiene el operando actual que se debe utilizar en conjunto con la operación especificada en la instrucción. Las instrucciones de modo inmediato son útiles para inicializar los registros en un valor constante.

_**Indirecto:**_

El campo de operando contiene una dirección de memoria, en la que se encuentra la dirección efectiva del operando. Si hace referencia a un registro de la máquina, la dirección de memoria (dirección efectiva) que contiene el dato estará en este registro y hablaremos de direccionamiento indirecto a registro; si hace referencia a una posición de memoria, la dirección de memoria (dirección efectiva) que contiene el dato estará almacenada en esta posición de memoria y hablaremos de direccionamiento indirecto a memoria.

# 1.7 Proceso de ensamblado y ligado

1. El programa utiliza un editor de texto para crear un archivo de texto ASCII, conocido como archivo de código fuente.

2. El ensamblador lee el archivo de código fuete y produce un archivo de código objeto, una traducción del programa a lenguaje máquina. De manera opcional, produce un archivo de listado. Si ocurre un error, el programador debe regresar al paso 1 y corregir el programa.

3. El enlazador lee el archivo de código objeto y verifica si el programa contiene alguna llamada a los procedimientos en una biblioteca de enlace.

4. La herramienta cargadora del sistema operativo lee el archivo ejecutable y lo carga en memoria, y bifurca la CPU hacia la dirección inicial del programa, para que éste empiece a ejecutarse.

 

**Edición**

Los archivos fuente de código ensamblador deben estar en formato ASCII standard. Para esto puede usarse cualquier editor que permita crear archivos sin formato.

 
**Ensamblado**

El ensamblado se lleva a cabo invocando al MASM. Este puede ser invocado, usando una línea de comando, de la siguiente manera: MASM archivo [,[objeto][,[listado][,[cross]]]]][opciones][;] Dónde: Objeto.- Es el nombre para el archivo objeto. Listado. - Nombre del archivo de listado de ensamblado. cross. Es un archivo de referencias cruzadas.  

Objeto. - Es el nombre para el archivo .OBJ Ejecutable. - Nombre del archivo .EXE Mapa. - Nombre del archivo mapa Librería. - Nombre del archivo biblioteca de rutinas

** _Ejecución_**

Para la ejecución del programa simplemente basta teclear su nombre en el prompt de MS-DOS y teclear ENTER. Con esto el programa será cargado en memoria y el sistema procederá a ejecutarlo. 

El proceso de ensamblado es el mismo sin importar el ensamblador que se está utilizando, aunque para las explicaciones se utilizara la sintaxis del ensamblador _Turbo Assembler_ el cual fue desarrollado por _Borland_ y el enlazador _Turbo Linker_.


# 1.8 Desplegado de mensajes en el monitor 
NASM es un acronimo de Netwide assembler es un ensamblador libre y de codigo abierto el cual es usado para crear programas ensamblador en sistemas operativos como Linux y Windows, es compatible con gran variedad de arquitecturasde CPU y secompone de los siguientes componentes

**_Seccionde definicion de seccion:_** se define las secciones de memoria en las que se guarda datos y codigo

**_Seccion de directivas:_** se establecen las directivas que el ensamblador utilizara en el ensamblado

**_Sección de datos:_** se declaran las variables y se definen los valores iniciales de las mismas

**_Sección de códigos:_** se escribe las instrucciones en lenguaje ensamblador

**_Sección de etiquetas:_** Se puede definir las etiquetas que hacen referencia a direcciones especificas en el código de datos


Para poder desplegar un mensaje en el monitor es necesario que el texto a desplegar se escriba en la RAM de visualización de video, para después ser enviado al monitor mediante el controlador de video. El controlador de video es en sí un microprocesador de propósito especial, que libera a la CPU principal del trabajo de controlar el hardware de video.
Para hacer esto se pueden utilizar varios de los servicios con los que cuenta el lenguaje ensamblador, los cuales se describen con detalle en el apéndice A.

Para detener la pantalla y permitir al usuario ver lo que se ha desplegado en la misma se utiliza el servicio 00 de la interrupción 16h.

