# Arduino
_**ADVERTENCIA: ESTA PÁGINA NO ESTÁ COMPLETA TODAVÍA**_

Aquí se explica todo lo relacionado con Arduino y el montaje de los componentes del proyecto.

## Hardware
### Componentes imprescindibles

Los componentes **mínimos** que necesitarás serán los siguientes:
* x2 **Placas Arduino** (hemos utilizado Arduino Uno y Arduino Nano). *Más detalles más adelante.
* x2 **cables USB** (del tipo requerido por el modelo de Arduino que utilices, por ejemplo, Arduino UNO utiliza un tipo B, utilizado frecuentemente en impresoras).
* **Emisor de radio** del tipo FS1000A
* **Receptor de radio** del tipo XY-MK-5V
* x6 **cables***

..................................................

*El tipo de cable depende de del modelo de Arduino que decidamos utilizar y de si utilizamos protoboard o no.
__________
### Componentes opcionales
Los componentes que necesitarás para la **versión completa** son:
* x2 **resistencias de 220 Ω** (habitualmente este valor para muchos LEDs de esos colores, pero depende del color y del LED que se utilice).
* x2 **LEDs** (uno rojo y otro verde)
* x4 **cables** (además de los 6 anteriores)
* **Protoboard(s)** (útil tanto si se incluyen los LEDs como si se opta por utilizar solo los módulos de radio).

***

### Más información sobre los componentes (FAQs)

¿Qué **modelo de Arduino** utilizo?
* El modelo de Arduino utilizado puede ser **casi cualquiera**, las prestaciones necesarias son mínimas. Tan solo se utiliza el puerto serie y un pin digital en la versión más básica y un máximo de tres pines digitales en la versión en la que se utilizan LEDs. Los modelos que se han utilizado para las pruebas se han elegido solo por disponibilidad, tanto Arduino Uno como Arduino Nano tienen USB y pines digitales de sobra, tienen un total de 14. Pueden utilizarse otros modelos que cumplan con esos mínimos. Al utilizar un modelo u otro solo tienes que tener la precaución de seleccionar en el IDE de Arduino el modelo de placa que utilizas.

¿Qué se pierde si se utiliza la versión más básica?
* **Nada**. Los **LEDs son solo un indicador** del tiempo que se tarda en enviar el mensaje (es prácticamente inapreciable), o si hay un error, en cuyo caso el LED rojo se quedará oscilando indefinidamente.

**Protoboard, ¿es necesaria?**
* Si utilizas LEDs sí, porque es al mejor forma conectarlos y de conectar las resistencias. Si no estás utilizando los LEDs, puede que te resulte más cómodo colocar los módulos de radio en una protoboard.

**¿Cómo funcionan los módulos de radio?**
* Estos módulos de radio consisten en un emisor y un receptor que funcionan siempre en la banda de **433MHz**, para la que en muchos países no se requiere una licencia. Son dos módulos sencillos y económicos por lo que no es muy difícil encontrarlos en algunos proyectos con Arduino. Su alcance en la práctica (debe tenerse en cuenta que se han probado en interiores, sin antena y con condiciones no muy favorables - con obstáculos, etc) no es muy grande, pero si que se transmiten los mensajes unos metros incluso a través de alguna pared.

***

### Esquema de montaje
 [Incluir esquemas de conexiones]

## Software
En esta sección se explica el funcionamiento de los programas de Arduino
### Programa del emisor
En este programa, la placa de Arduino **recibe un mensaje por el puerto serie** desde el ordenador (en este proyecto desde el programa de C, pero podría recibirse directamente desde la herramienta del IDE de Arduino - Monitor Serie).
Los mensajes que reciba la placa de Arduino deben cumplir las siguientes dos condiciones:
* **No deben exceder la longitud especificada en el programa.**
* Deben **terminarse las cadenas de texto en #·** (Esto se utiliza para marcar el final de los mensajes.
Esto es así por varios motivos. Los mensajes que se transmiten por radio no deben exceder una longitud determinada. Por eso se utilizan bloques de una determinada longitud (especificada en el programa y que durante las pruebas ha rondado los 100 caracteres aproximadamente, aunque se ha modificado algunas veces, consulta el programa para el dato exacto).
Además, **no se puede enviar de golpe un texto muy largo** al Arduino. Se producen errores. Por ello, los mensajes se van enviando desde el programa de C a la placa de Arduino cada cierto tiempo.

A nivel de código, se utiliza la **librería VirtualWire** que contiene las instrucciones para iniciar la conexión con el módulo de radio, establecer la velocidad y para enviar y recibir los mensajes.
**Cuando la señal no sea muy buena** y se pierdan parte de los mensajes, hay una opción que permite que los mensajes **se envíen dos veces cada vez**. Tardará el doble de tiempo en enviarse el mensaje completo pero al menos es más probable que lleguen todos.

`const boolean dobleenvio = true;`

Si estás seguro de que los mensajes se reciben bien, cambia true por false y los mensajes solo se enviarán una vez.

El programa del emisor añade además tres cifras iniciales que identifican el número de mensaje. De esta forma, el programa de C que lo recibe en el otro ordenador puede saber si ha faltado algún bloque del mensaje y puede avisar al usuario y no intentar desencriptar el texto, porque el resultado no tendría sentido.

### Programa del receptor
Ese programa es algo más sencillo que el emisor.
Tan solo recibe los mensajes y hace una comprobación de si se ha perdido alguno entre el anterior y el nuevo y si es repetido.

Una vez se recibe el bloque de texto, se envía por el puerto serie al ordenador.