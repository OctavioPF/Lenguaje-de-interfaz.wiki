# PRACTICA 1
## Practica 1 Pantalla
### Resumen
El programa en ensamblador tiene como objetivo principal imprimir texto en la salida estándar, aplicando formatos y colores específicos en la terminal. Utiliza una macro llamada "imprime" para configurar los registros necesarios y realizar las llamadas al sistema correspondientes a fin de imprimir el texto en pantalla. Además, se definen datos como cadenas de texto y códigos de control de escape, que se utilizan para personalizar la apariencia del texto impreso.

### Objetivo
Realizar impresiones en la salida estándar, aplicando formatos y colores específicos en la terminal.

### Introducción
El programa se enfoca en imprimir texto en la salida estándar de manera personalizada, aprovechando los códigos de control de escape para aplicar formatos y colores específicos en la terminal. Usando una combinación de comandos y macros, el programa crea los registros necesarios y ejecuta llamadas al sistema para lograr el resultado deseado. 

### Metodología
Descripción paso a paso del desarrollo de la práctica.

`%macro imprime 2`
    `mov eax, 4`
    `mov ebx, 1`
    `mov ecx, %1`
    `mov edx, %2`
    `int 0x80`
`%endmacro`

`section .data`
    `texto db "----------texto----------"`
    `lontexto equ $-texto`

    `codigo db 0x1b, "[33;40m", 0x1b, "[2j", 0x1b, "[5;20f"`
    `loncodigo equ $-codigo`

    `codigo2 db 0x1b, "33;43m"`
    `loncodigo2 equ $-codigo2`

`section .text`
    `global _start`

`_start:`

`imprime codigo, loncodigo`
`imprime texto, lontexto`
`imprime codigo2, loncodigo`
`imprime texto, lontexto`

`mov eax, 1`
`mov ebx, 0`
`int 0x80`
### Resultados

### Análisis
El programa imprime texto con formatos y colores personalizados, creando una presentación visualmente atractiva en la terminal de manera correcta.

### Conclusiones
En conclusión, el programa presentado demuestra la capacidad de personalización y control que se puede lograr al imprimir texto en la terminal utilizando códigos de control de escape. Mediante el uso de macros y llamadas al sistema, el programa permite cambiar el formato y el color del texto impreso, brindando una experiencia visualmente atractiva. Este enfoque directo en la programación de bajo nivel ofrece un nivel de precisión y flexibilidad que puede resultar útil en una variedad de aplicaciones, como interfaces de usuario basadas en la terminal, presentaciones gráficas y aplicaciones de visualización de datos.