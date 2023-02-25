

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
## Resultados
## Análisis
## Conclusiones
## Referencias

# PRACTICA 5
## Resumen
## Objetivo
## Introducción
## Metodología
## Resultados
## Análisis
##Conclusiones
##Referencias
# PRACTICA 6
## Resumen
## Objetivo
## Introducción
## Metodología
## Resultados
## Análisis
##Conclusiones
##Referencias
