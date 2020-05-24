_**EL CONTENIDO DE LA PÁGINA TODAVÍA NO HA SIDO DEBIDAMENTE REVISADO**_

_**PÁGINA INCOMPLETA**_

En esta sección se explica el funcionamiento de los programas de Arduino
# Programa del emisor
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

# Programa del receptor

Debido a las dificultades derivadas de la conexión con el puerto serie, el programa del receptor se ha ido complicando bastante. Una versión inicial algo más simple sigue estando disponible en el repositorio (se mantiene por si en algún momento se soluciona el problema con el puerto serie).

##Librerías y constantes

Al igual que para el emisor utilizamos la librería **VirtualWire**, para la comunicación por radio.
Además de esa librería, para el uso de la tarjeta SD hay que incluir las librerías **SPI** y **SD**.

Declaramos los pines que vamos a utilizar como constantes con un nombre para que el resto del programa sea más legible y por si hay que realizar algún cambio que sea más sencillo.

```#define led_sd 3 //Led de actividad de la SD       AZUL

#define led_listo 4 //Led que indica que el programa está esperando recibir una transmisión      VERDE

#define led_recibido 7 //Led que indica que se ha recibido un mensaje       AZUL

#define led_error 5 //Led que indica que ha habido un problema/error      ROJO

#define led_aviso 6 //Led que indica si se ha perdido algún mensaje doble (si se han perdido las dos repeticiones es un error directamente      AMARILLO```

De la misma manera que en el emisor se podía seleccionar la opción de doble envío, aquí hay que seleccionarla si queremos que no se guarden mensajes repetidos.

`const boolean dobleenvio = true;`

Con esto, en programa va a comparar el número que precede al mensaje con el anterior que se recibió y solo va a guardar los mensajes que sean nuevos.


