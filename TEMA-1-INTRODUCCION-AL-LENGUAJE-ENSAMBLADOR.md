# 1.1 Importancia del lenguaje ensamblador
primeramente se debe de conocer que es el lenguaje ensamblador el cual es de bajo nivel utilizado para programar directamente en el lenguaje maquina 
La importancia del ensamblador radica principalmente en el hecho de que trabaja directamente con el microprocesador. Por lo tanto, debes conocer su funcionamiento interno. La ventaja es que puede realizar cualquier programa que no sea compatible con el lenguaje de alto nivel. También los programas en lenguaje ensamblador usan menos memoria, contiene un conjunto de memorias que son las instrucciones básicas para computadoras, microprocesadores, microcontroladores y otros circuitos integrados programables. Implementa una representación simbólica de código de máquina binario y otras constantes necesarias para una arquitectura de procesador programable, y es la representación más directa de código de máquina específico de la arquitectura que puede usar un programador. por las ventajas que este lenguaje ofrece todavía es utilizado sin embargo solo para casos específicos por lo cual no es muy comúnmente utilizarlo para programar ya que existen los lenguajes de alto nivel y estos mismos tienen un mejor entendimiento con la maquina y el programador 

# 1.2 El procesador y sus registros internos
El procesador es un circuito electronico que funciona a la velocidad de un reloj interno, gracias a un cuarzo que es sometido a una corriente electrica y hace que envie pulsos el cual son comunmente llamados pines.
sus partes se pueden dividir en dos que son partes logicas (Unidad de control, Unidad de aritrmetica y Logica, Registros ) y partes fisicas(Encapsulado, Zocalo, Chipset, Memoria Cache).
 Un registro es una memoria de alta velocidad y poca capacidad, integrada en el microprocesador![](https://www.profesionalreview.com/wp-content/uploads/2019/11/Jerarquia_memoria-1.png)

## tipos de registros
Los registros del procesador se dividen o clasifican según la finalidad a la que sirven o las instrucciones a las que están destinados.
**registros de datos:**Almacenan valores de datos numéricos como caracteres en minúsculas o comandos. Los procesadores más antiguos tenían un registro de datos especial: el acumulador, que se usaba para ciertas operaciones.
**Grabación de memoria (MDR):**
Este es el que mencionamos anteriormente, este es un registro ubicado en el procesador y conectado al bus de datos. Tiene una pequeña capacidad y alta velocidad para escribir o leer datos de un bus que se dirige a la memoria o un puerto de E/S, es decir, a un dispositivo periférico.
**registros de direcciones:**
Almacenan las direcciones utilizadas para acceder a la memoria principal o memoria principal que comúnmente llamamos ROM o RAM. En este sentido podemos ver procesadores con registros que solo se utilizan para almacenar direcciones o valores numéricos.
**Registro de propósito general (GPR)**Estos son registros utilizados para almacenar direcciones o datos generales. Es un tipo de registro mixto sin función específica.
**Registro de propósito especial (SPR):**En este caso, estamos tratando con registros que almacenan datos sobre el estado del sistema, como un registro de estado o un puntero de instrucción. Se pueden combinar con PSW (Palabra de estado del programa).
registro estatal
Se utilizan para almacenar valores reales que determinan cuándo se debe o no ejecutar una declaración. También se conoce como CCR (Registro de código de estado). En este tipo de publicación encontramos:

Registra banderas o "FLAGS". Lo encontraremos en procesadores Intel con arquitectura X86. Estamos tratando con un registro de 16 bits de ancho. Pero tiene 2 sucesores:
BANDERA, 32 bits de ancho. RFLAGS, de 64 bits de ancho. registro de coma flotante
En primer lugar, sería conveniente explicar qué es un número de punto flotante. El punto flotante es una fórmula que representa números reales de diferentes tamaños y se utiliza para realizar operaciones aritméticas. Lo encontraremos en sistemas que requieren sistemas de procesamiento muy rápidos.
Por lo tanto, estos registros contienen estas representaciones en muchas arquitecturas. perfil permanente
Su propósito es almacenar valores de solo lectura como 0, 1 o π.
### **Componentes principales de una computadora**
* Unidad Central de Procesamiento:
* Tarjeta Madre:
* Memoria RAM:
* Disco Duro:
* Tarjeta de Video:
* Fuente de Poder:
* Pantalla:
* Teclado y Mouse: 

# 1.3 La memoria principal(RAM)
# 1.4 El concepto de interrupciones
# 1.5 Llamadas a servicios del sistema
# 1.6 Modos de direccionamiento
# 1.7 Proceso de ensamblado y ligado
# 1.8 Desplegado de mensajes en el monitor 
