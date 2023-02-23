
# 2.1 Ensamblador (y ligador) a utilizar

El término ensamblador se refiere a un tipo de programa informático que se encarga de traducir un fichero fuente escrito en un lenguaje ensamblador, a un fichero objeto que contiene código máquina, ejecutable directamente por el microprocesador

El programa lee el fichero escrito en lenguaje ensamblador y sustituye cada uno de los códigos nemotécnicos(sistema sencillo para recordar secuencia de datos, nombre, números etc.) que aparecen por su código de operación correspondiente en sistema binario para La plataforma que se eligió como destino en las opciones específicas del ensamblador.

Aunque todos los ensambladores realizan básicamente las mismas tareas,
podemos clasificarlos de acuerdo a características.

Así podemos clasificarlos en:

**Ensambladores Cruzados (Cross-Assembler)**
Se denominan así los ensambladores que se utilizan en una computadora que posee un procesador diferente al que tendrán las computadoras donde va a ejecutarse el programa objeto producido, permite aprovechar el soporte de medios físicos (discos, impresoras, pantallas, etc.), y de programación que ofrecen las máquinas potentes para desarrollar programas

**Ensambladores Residentes.**
Permanecen en la memoria principal de la computadora y cargan, para su ejecución, al programa objeto producido, tiene la ventaja de que se puede comprobar inmediatamente el programa sin necesidad de transportarlo de un lugar a otro, como se hacía en cross-assembler, Sin embargo, puede presentar problemas de espacio de memoria, ya que el traductor ocupa espacio que no puede ser utilizado por el programador

**Microensambladores**
El programa que indica al intérprete de instrucciones de la UCP cómo debe actuar
se denomina microprograma. El programa que ayuda a realizar esta
microprograma se llama microensamblador. Existen procesadores que permiten la
modificación de sus microprogramas, para lo cual se utilizan microensambladores.

**Ensambladores de una fase**
Estos ensambladores leen una línea del programa fuente y la traducen
directamente para producir una instrucción en lenguaje máquina o la ejecuta si se
trata de una pseudoinstrucción. También va construyendo la tabla de símbolos a
medida que van apareciendo las definiciones de variables, etiquetas, etc

**Ensambladores de dos fases**
Los ensambladores de dos fases se denominan así debido a que realizan la
traducción en dos etapas. En la primera fase, leen el programa fuente y
construyen una tabla de símbolos; de esta manera, en la segunda fase, vuelven a
leer el programa fuente y pueden ir traduciendo totalmente, puesto que conocen la
totalidad de los símbolos utilizados y las posiciones que se les ha asignado. Estos
ensambladores son los más utilizados en la actualidad.





# 2.2 Ciclos numéricos

La arquitectura de los procesadores x86 obliga al uso de segmentos de memoria
para manejar la información, el tamaño de estos segmentos es de 64kb.

La razón de ser de estos segmentos es que, considerando que el tamaño máximo
de un número que puede manejar el procesador esta dado por una palabra de 16
bits o registro, no sería posible accesar a más de 65536 localidades de memoria
utilizando uno solo de estos registros, ahora, si se divide la memoria de la pc en
grupos o segmentos, cada uno de 65536 localidades, y utilizamos una dirección
en un registro exclusivo para localizar cada segmento, y entonces cada dirección
de una casilla específica la formamos con dos registros, nos es posible accesar a
una cantidad de 4294967296 bytes de memoria, lo cual es, en la actualidad, más
memoria de la que veremos instalada en una PC.

Para que el ensamblador pueda manejar los datos es necesario que cada dato o
instrucción se encuentren localizados en el área que corresponde a sus
respectivos segmentos. El ensamblador accesa a esta información tomando en
cuenta la localización del segmento, dada por los registros DS, ES, SS y CS, y
dentro de dicho registro la dirección del dato específico

# 2.3 Captura básica de cadenas

Dentro del lenguaje ensamblador no existe el tipo de dato cadena (string en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.

El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:

**MOVSB:**
Mueve un byte desde una localidad de memoria hasta otra.

**MOVSW:**
Mueve una palabra desde una localidad de memoria hasta otra.

**LODSB:**
Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.

**LODSW:**
Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.

Ejemplo:

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/captura.png?w=347&h=532)

****
# 2.4 Comparación y prueba
La comparación y prueba son instrucciones especiales con las que cuenta el microprocesador, estas son CMP y TEST respectivamente.

**Comparación (CMP):**
Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.

**Ejemplo:**
`CMP ah,10h:` Compara el valor almacenado en el registro ah con el valor 10 hexadecimal.

**Prueba (TEST):**
Verifica que los valores que se le introduzcan como parámetros sean iguales realizando la operación lógica AND, no almacena ningún resultado pero modifica banderas según sea necesario.


TEST al, 1: Verifica que el valor almacenado en al sea 1.

![](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/958ca-captura.png?w=660)

# 2.5 Saltos

Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: condicionales e incondicionales.
**Saltos Incondicionales:**
Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

También se puede contar como un salto incondicional la instrucción CALL, la cual llama una procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inicio la llamada a procedimiento

**_Ejemplo:_**
* Salto: Etiqueta a la que se hará referencia para el salto incondicional.
* JMP Salto: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto.

**Saltos Condicionales:**
Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto, los saltos condicionales son los siguientes:

**_JA (Jump if Above):_**
Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).

_**JAE (Jump if Above or Equal):**_
Salta cuando el valor es superior o igual, su condición es equivalente al salto JNB (Jump if Not Below).

_**JB (Jump if Below):**_
Salta cuando el valor es menor, su condición es equivalente al salto JNAE (Jump if Not Above or Equal).

_**JBE (Jump if Below or Equal):**_
Salta cuando el valor es menor o igual, su condición es equivalente al salto JNA (Jump if Not Above).

_**JE (Jump if Equal):**_
Salta cuando el valor es igual.

_**JZ (Jump if Zero):**_
Salta cuando el valor es cero.

_**JNE (Jump if Not Equal):**_
Salta cuando el valor no es igual.

_**JNZ (Jump if Not Zero):**_
Salta cuando el valor no es cero.

_**JG (Jump if Greater):**_
Salta cuando el valor es mayor, su condición es equivalente al salto JNLE (Jump if Not Less or Equal).

_**JGE (Jump if Greater or Equal):**_
Salta cuando el valor es mayor o igual, su condición es equivalente al salto JNL (Jump if Not Less).

**_JL (Jump if Less):_**
Salta cuando el valor es menor, su condición es equivalente al salto JNGE (Jump if Not Greater or Equal).

_**JLE (Jump if Less or Equal):**_
Salta cuando el valor es menor o igual, su condición es equivalente al salto JNG (Jump if Not Greater).

**_Ejemplo:_**

Salto:  Etiqueta a la que se hará referencia para el salto condicional.
CMP al, bl: Comparación entre el valor almacenado en al y el almacenado en bl.
JG Salto: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto si el valor de al es mayor al de bl.

# 2.6 Ciclos condicionales

Dentro de la programación existen ocasiones en la que es necesario ejecutar una misma instrucción un cierto número de veces, el cual no siempre es conocido por el programador o puede cambiar durante la ejecución del programa, para lo que existen los ciclos condicionales, los cuales una vez se cumpla la condición que tienen establecida, dejaran de ejecutarse como ciclo y permitirán que el programa continúe con su flujo normal.

En ensamblador no existen de forma predefinida estos ciclos, pero pueden crearse haciendo uso de los saltos incondicionales, generando ciclos que se repetirán hasta que se cumpla la condición definida por el programador.

_**Ejemplo:**_

* **mov al, 0:**Asigna el valor cero al registro al.
* **ciclo:** Etiqueta a la que se hará referencia para el ciclo condicional.
* **INC al:** Aumenta en 1 el valor del registro al.
* **CMP al, bl :** Comparación entre el valor almacenado en al y el almacenado en bl.
* **JL ciclo:** Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta ciclo si el valor de al es menor al de bl.

# 2.7 Incremento y decremento

En ensamblador existen dos instrucciones que cumplen con el propósito de aumentar o reducir el valor contenido dentro de un registro.

_**INC:**_
Incrementa en uno el valor contenido dentro del registro que se le dé como parámetro.

_**INC al: **_Aumenta en 1 el valor del registro al.

_**DEC:**_
Reduce en uno el valor contenido dentro del registro que se le dé como parámetro.

_**DEC al:**_ Reduce en 1 el valor del registro al.

# 2.8 Captura de cadenas con formato

El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones son las siguientes:

* _**MOVC:**_
Esta instrucción permite transferir un carácter de una cadena.

* _**MOVW:**_
Esta instrucción permite transferir una palabra de una cadena.

* _**CMPC:**_
Este comando es utilizado para comparar un carácter de una cadena.

* _**CMPW:**_
Esta instrucción es utilizada para comparar una palabra de una cadena.

* _**SCAC:**_
Esta instrucción permite buscar un carácter de una cadena.

* _**SCAW:**_
Esta instrucción se utiliza para buscar una palabra de una cadena.

* _**LODC:**_
Esta instrucción permite cargar un carácter de una cadena.

* _**LODW:**_
Esta instrucción es utilizada para cargar una palabra de una cadena.

* _**STOC:**_
Esta instrucción permite guardar un carácter de una cadena.

* _**STOW:**_
Esta instrucción es utilizada para guardar  una palabra de una cadena.

# 2.9 Instrucciones aritméticas

Dentro de ensamblador se pueden llevar a cabo las 4 instrucciones aritméticas básicas, cada una de ellas cuenta con su propia función:

_**Instrucción de Suma ADD:**_

Suma los operandos que se le dan y guarda el resultado en el primer operando.

**Ejemplo**

_**ADD al, bl:**_ Suma los valores guardados en los registros al y bl, almacenando el resultado en al.

_**Instrucción de Resta SUB:**_
Resta el primer operando al segundo y almacena el resultado en el primero.

**Ejemplo:**

**_SUB al, bl:_** Resta el valor de AL al de BL y almacena el resultado en AL.
Instrucción de multiplicación MUL:

Multiplica el contenido del acumulador por el operando, a diferencia de los métodos anteriores, solo es necesario indicar el valor por el que se multiplicará, ya que el resultado siempre es almacenado en el registro AX.

**Ejemplo:**
_**MUL DX:**_ Multiplica el valor del registro acumulador (AX) por el de DX.
Instrucción de división DIV:

Divide un numero contenido en el acumulador entre el operando fuente, el cociente se guarda en _AL_ o _AX_ y el resto en _AH _ o _DX_ según el operando sea byte o palabra respectivamente. Es necesario que _DX_ o _AH_ sean cero antes de la operación por lo que es necesario utilizar el ajuste de división antes del la instrucción DIV.



# 2.10 Manipulación de la pila


# 2.11 Obtención de cadena con representación decimal
# 2.12 Instrucciones lógicas
# 2.13  Desplazamiento y rotación
# 2.14 Obtención de una cadena con la representación hexadecimal
# 2.15 Captura y almacenamiento de datos numéricos
# 2.16 Operaciones básicas sobre archivos de disco
