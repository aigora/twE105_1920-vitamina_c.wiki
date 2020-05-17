_**ADVERTENCIA: ESTA PÁGINA NO ESTÁ COMPLETA TODAVÍA. ADEMÁS SE HAN HECHO CAMBIOS EN EL PROGRAMA Y EN EL PROYECTO Y NO SE HAN DOCUMENTADO TODAVÍA, (EL NUEVO PROGRAMA DEL RECEPTOR, EL USO DE NUEVOS COMPONENTES, ETC)**_

_**EL CONTENIDO DE LA PÁGINA TODAVÍA NO HA SIDO DEBIDAMENTE REVISADO**_

Aquí se explica todo lo relacionado con Arduino y el montaje de los componentes del proyecto.

# Hardware

Estos son los componentes utilizados en las pruebas, pero sin embargo, puede que utilices unos componentes diferentes, por lo que asegúrate de utilizar las resistencias adecuadas o de conectar los componentes según lo que indiquen los que utilices, etc.

## Componentes imprescindibles

Los componentes **mínimos** que necesitarás serán los siguientes:
* x2 **Placas Arduino** (hemos utilizado Arduino Uno y Arduino Nano). *Más detalles más adelante.
* x2 **cables USB** (del tipo requerido por el modelo de Arduino que utilices, por ejemplo, Arduino UNO utiliza un tipo B, utilizado frecuentemente en impresoras).
* **Emisor de radio** del tipo FS1000A
* **Receptor de radio** del tipo XY-MK-5V
* x12 **cables***
* Lector de **tarjetas SD o microSD**
* Tarjeta SD o microSD (depende del lector que empleemos).
[Completar esta sección, faltan cosas]

..................................................................................

*El tipo de cable depende de del modelo de Arduino que decidamos utilizar y de si utilizamos protoboard o no.
__________
## Componentes opcionales

* x7 **resistencias de 220 Ω** (habitualmente este valor para muchos LEDs de esos colores, pero depende del color y del LED que se utilice - ver aclaraciones más adelante en la sección de montaje).
* x7 **LEDs** (de distintos colores para mayor claridad, o de los colores que se prefiera y disponga, en esta página se habla de los colores utilizados, que facilitan distinguir lo que simboliza cada uno). (2 verdes, 2 rojos, 2 azules y 1 naranja/amarillo)
* **Cables**
* **Protoboard(s)** (útil tanto si se incluyen los LEDs como si se opta por utilizar solo los módulos de radio).
[Completar esta sección, faltan cosas]
***

## Más información sobre los componentes (FAQs)

### ¿Qué **modelo de Arduino** utilizo?
* Los requisitos en cuanto a número de pines en el emisor son mínimos, de uno a tres pines digitales.
En el receptor sin embargo vamos a necesitar unos cuantos más, de 5 a 10 pines en función de si utilizamos los LEDs.
Aun así, la mayoría de modelos de Arduino cumplen con estos requisitos.
Por otra parte, están los recuersos de hardware que requiere la ejecución del programa. En el caso del emisor no son muchos (las pruebas se han hecho con un Arduino Nano sin problemas). Sin embargo, en el caso del receptor, el manejo de la tarjeta SD hace que se requiera una gran parte de la memoria del programa (se ha utilizado un Arduino Uno y el programa ha requerido un 67% de la memoria disponible para las variables del programa.
Sea como sea, comprueba que el modelo que quieres utilizar cumple con los requisitos necesarios.

     En cuanto al software, solo tendrás que seleccionar el modelo de placa que estés utilizando en el IDE de Arduino antes de subir el programa.

### ¿Qué se pierde si se utiliza la versión más básica?
* **Nada**. Los **LEDs son solo un indicador** del tiempo que se tarda en enviar el mensaje (es prácticamente inapreciable), o si hay un error, en cuyo caso el LED rojo se quedará oscilando indefinidamente.

### **Protoboard, ¿es necesaria?**
* Si utilizas LEDs sí, porque es la mejor forma conectarlos y de conectar las resistencias. Si no estás utilizando los LEDs, puede que te resulte más cómodo colocar los módulos de radio en una protoboard.

### **¿Cómo funcionan los módulos de radio?**
* Estos módulos de radio consisten en un emisor y un receptor que funcionan siempre en la banda de **433MHz**, para la que en muchos países no se requiere una licencia. Son dos módulos sencillos y económicos por lo que no es muy difícil encontrarlos en algunos proyectos con Arduino. Su alcance en la práctica (debe tenerse en cuenta que se han probado en interiores, sin antena y con condiciones no muy favorables - con obstáculos, etc) no es muy grande, pero si que se transmiten los mensajes unos metros incluso a través de alguna pared.

### ¿Qué tarjeta SD necesito?
* La tarjeta SD (o micro SD, según el lector del que dispongas), no es necesario que sea muy grande, dependerá del archivo que queramos enviar, pero al ser archivos txt, ocupan poco, por lo que no debería haber problema con la mayoría de tarjetas actuales, que son del orden de varios GB en muchos casos. Cuidado, la tarjeta no puede ser demasiado grande. soporta hasta 32GB (Tarjetas SD y SDHC - High Capacity). Debe estar formateada en FAT16 o FAT32.

***

## Esquema de montaje

### Emisor
Las conexiones en el caso del emisor son más simples que las del receptor.
Tan solo hay que conectar el negativo y el positivo del emisor de radio a los 5V y al GND de la placa de Arduino y el pin que aparece marcado en el emisor de radio como DATA se conecta al pin 2 de la placa de Arduino.
Si queremos conectar los LEDs, debemos hacerlo de forma similar a como se hace en el receptor (ver el esquema más abajo), solo que esta vez los pines a los que se conectan son el led verde al pin D4 y el led rojo al pin D3.

### Receptor
Aquí se encuentra una imagen creada con Fritzing, en la que se muestran todas las conexiones la placa que va a actuar como receptora. No obstante, el receptor de radio no está incluido en el programa por lo que solo aparece un recuadro. Las conexiones que debes realizar se detallan por escrito a continuación.
![Imagen conexiones creada con Fritzing](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Receptor_con_SD.png)
Nota aclaratoria: en la imagen, los LEDs de izquierda a derecha son: recepción por radio [azul], avisos [naranja] (cuando se han perdido mensajes), error [rojo], todo listo [verde], grabando datos en la tarjeta SD [azul].

* Módulo de radio: (siguiendo los nombres que aparezcan junto a los pines de tu placa) VCC a 5V, GND a GND, DATA a pin D2.
* Lector de tarjetas: CS - D10; MISO - D12; MOSI - D11; SCK -D13; VCC a 5V; GND a GND
* LED* verde (esperando/todo listo) - Pin D4
* LED* rojo (error) - Pin D5
* LED* naranja (aviso) - Pin D6
* LED* azul (SD) - Pin D3
* LED* azul (recepción radio) - Pin D7

...................................................................................

*Los LEDs deben conectarse con una resistencia para evitar que se dañen. En muchos casos se utilizan resistencias de 220 Ohmios, pero depende del LED que utilizamos. En el esquema de arriba, se han utilizado resistencias de 100 Ohmios, pero ten cuidado y utiliza la más adecuada para los LEDs que utilices, que como se comenta al principio de la página, en muchos casos son de 220 Ohmios. Utilizar un resistencia mayor solo va a implicar una luminosidad menor, lo que no es problemático en este proyecto, que no se requiere iluminar nada, solo funcionan como indicadores.

# Software
En esta sección se explica el funcionamiento de los programas de Arduino
## Programa del emisor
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

***

## Programa del receptor

Debido a las dificultades derivadas de la conexión con el puerto serie, el programa del receptor se ha ido complicando bastante. Una versión inicial algo más simple sigue estando disponible en el repositorio (se mantiene por si en algún momento se soluciona el problema con el puerto serie).
