# PRACTICA 1
## Practica 1 Pantalla
### Resumen
El programa en ensamblador tiene como objetivo principal imprimir texto en la salida estándar, aplicando formatos y colores específicos en la terminal. Utiliza una macro llamada "imprime" para configurar los registros necesarios y realizar las llamadas al sistema correspondientes a fin de imprimir el texto en pantalla. Además, se definen datos como cadenas de texto y códigos de control de escape, que se utilizan para personalizar la apariencia del texto impreso.

### Objetivo
Realizar impresiones en la salida estándar, aplicando formatos y colores específicos en la terminal.

### Introducción
El programa se enfoca en imprimir texto en la salida estándar de manera personalizada, aprovechando los códigos de control de escape para aplicar formatos y colores específicos en la terminal. Usando una combinación de comandos y macros, el programa crea los registros necesarios y ejecuta llamadas al sistema para lograr el resultado deseado. 

### Metodología
![image](https://github.com/OctavioPF/Lenguaje-de-interfaz/assets/111895528/f88c6737-17ef-4f47-b80f-9c9628d72943)

codigo db 0x1b, "[33;40m", 0x1b, "[2j", 0x1b, "[5;20f": Esta secuencia de bytes contiene tres códigos de escape ANSI consecutivos. Cada código de escape ANSI comienza con el byte 0x1b, que es un carácter de escape. A continuación, se especifica una serie de caracteres que representan comandos de control y parámetros.
[33;40m: Este comando de escape ANSI establece el estilo de color de la pantalla. El código "33" representa el color de primer plano, en este caso, el color de la fuente se establece en amarillo. El código "40" representa el color de fondo, en este caso, el color de fondo se establece en negro.

[2j: Este comando de escape ANSI se utiliza para limpiar la pantalla. El código "2" indica que se debe borrar la pantalla completa.

[5;20f: Este comando de escape ANSI coloca el cursor en una posición específica en la pantalla. El código "5" indica que se debe mover el cursor a una posición absoluta. Los números "5" y "20" representan las coordenadas X e Y respectivamente. En este caso, el cursor se coloca en la fila 5 y la columna 20.

codigo2 db 0x1b, "33;43m": Esta secuencia de bytes también utiliza un código de escape ANSI para cambiar el color de fondo en la pantalla.
33;43m: Este comando de escape ANSI establece el estilo de color de la pantalla. El código "33" representa el color de primer plano, en este caso, el color de la fuente se mantiene sin cambios. El código "43" representa el color de fondo, en este caso, el color de fondo se establece en amarillo. En resumen, las secuencias de bytes mencionadas utilizan códigos de escape ANSI para cambiar el color de fondo, limpiar la pantalla y colocar el cursor en una posición específica. Estos códigos permiten controlar el aspecto visual de la salida en la pantalla.

### Resultados

### Análisis
El programa imprime texto con formatos y colores personalizados, creando una presentación visualmente atractiva en la terminal de manera correcta.
### Conclusión

El programa presentado demuestra la capacidad de personalización y control que se puede lograr al imprimir texto en la terminal utilizando códigos de control de escape. Mediante el uso de macros y llamadas al sistema, el programa permite cambiar el formato y el color del texto impreso, brindando una experiencia visualmente atractiva. Este enfoque directo en la programación de bajo nivel ofrece un nivel de precisión y flexibilidad que puede resultar útil en una variedad de aplicaciones, como interfaces de usuario basadas en la terminal, presentaciones gráficas y aplicaciones de visualización de datos.