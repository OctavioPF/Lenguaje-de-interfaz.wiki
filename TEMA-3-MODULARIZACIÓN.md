## 3.1 Procedimientos
Los procedimientos son una herramienta importante en la programación para realizar tareas específicas. En esta sección, explicaremos cómo usar procedimientos en lenguaje ensamblador.

### ¿Qué es un procedimiento?
Un procedimiento es una secuencia de instrucciones que juntas realizan una tarea específica. Es una pieza de código que se puede llamar desde cualquier parte del programa, y ​​cuando se completa la ejecución, el control vuelve a la siguiente línea después de llamar al procedimiento. Los procedimientos son útiles para agrupar instrucciones que deben ejecutarse varias veces en un programa sin tener que volver a escribir el código cada vez.

### Declaración del procedimiento
En ensamblador, el procedimiento consta de tres partes:
declaración de procedimiento, código de procedimiento y directiva de regreso. La declaración del procedimiento se realiza de acuerdo con la siguiente sintaxis:


nombre del procedimiento proc [far/near]

Donde "procedure_name" es el nombre que le damos al proceso, y "far" o "near" es opcional, dependiendo de si el proceso está cerca o lejos.



### Tipos de procedimientos
En ensamblador hay dos tipos de procedimientos:

Interno y externo.

### procedimientos internos
Los procedimientos internos, también conocidos como procedimientos locales, son aquellos que se declaran en el mismo archivo de programa donde serán llamados. Para usarlos, debe escribir la palabra clave call seguida del nombre del procedimiento a usar. procedimiento externo
Los procedimientos externos se declaran igual que los procedimientos internos, pero están en archivos separados del programa que los llama. Para utilizar un procedimiento externo, se requieren las siguientes instrucciones:


PUBLIC:
se utiliza para declarar el procedimiento a utilizar de forma pública, permitiendo el acceso al procedimiento desde otro programa.
EXTRN:
le permite abrir procedimientos desde otro programa, incluso si no están directamente vinculados.
INCLUDE:
vincula el programa que llama al procedimiento con su programa contenedor, lo que permite usarlo como si fuera su propio procedimiento. 

### 3.2 Macros

En el lenguaje de programación ensamblador, una macro es un conjunto de instrucciones que se pueden invocar con un solo nombre y se ejecutan como una sola instrucción. Una macro se define mediante un identificador o nombre de macro y puede incluir parámetros formales que permiten su reutilización en diferentes partes del programa.

### Ventajas de las macros
La utilización de macros en un programa ofrece varias ventajas, entre las que se incluyen:


* La capacidad de reducir la cantidad de código repetitivo y, por tanto, la posibilidad de errores.

* La facilidad de mantenimiento, ya que si es necesario realizar un cambio en la macro, solo hay que hacerlo en un lugar y no en todas las partes del programa donde se utiliza la macro.

* La posibilidad de utilizar parámetros, lo que permite que una misma macro pueda adaptarse a diferentes situaciones. Modo macro

 Una macro tiene tres partes:


Declaración
Una declaración de macro comienza con su nombre seguido de la palabra clave MACRO y puede incluir parámetros.

Cuerpo
El cuerpo de una macro es el conjunto de instrucciones que se ejecutan cuando se llama a la macro.

Fin
Cada macro debe terminar con la palabra clave ENDM para indicar el final de la macro.

### Tipos de macro
Existen dos tipos de macros en ensamblador: internas y externas.

 Las macros internas se definen y utilizan en el mismo programa, mientras que las macros externas se almacenan en un archivo de texto y se incluyen en el programa mediante la palabra reservada INCLUDE. 