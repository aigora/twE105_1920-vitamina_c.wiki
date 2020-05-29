En esta sección se explica el funcionamiento de los programas de Arduino

# Antes de comenzar... ¿Cuál es la forma de los mensajes?

Como se explica a continuación, los mensajes que se transmiten no pueden ser demasiado largos, de manera que hay que dividirlos. ¿Pero que ocurriría si se perdiese un mensaje por el camino?

Esperamos que no ocurra, pero si ocurre, las consecuencias son bastante negativas. A parte de la más obvia, la pérdida de datos, al desencriptar, es imprescindible que el mensaje esté completo.

Para paliar esto, el programa del emisor se encarga de añadir un número de bloque a los mensajes, de manera que el receptor sabe si se ha perdido alguno.

Esto también permite que si utilizamos el modo de doble envío (activado por defecto) se descarten los mensajes repetidos.

De esta forma los mensajes quedan como:

`001Esto es un mensaje de prueba#·`

#· se utiliza como indicador de donde termina el mensaje. Esté hecho pensando en dos motivos: que la longitud de los bloques no tenga que ser exactamente la que espera el programa de Arduino y que de cara a un último bloque que salvo una casualidad (bastante improbable), será más corto que los anteriores.

*Nota: es posible que haya un error y que no se detecten #· y solo se detecte # (Falta comprobarlo).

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

## Librerías y constantes

Al igual que para el emisor utilizamos la librería **VirtualWire**, para la comunicación por radio.
Además de esa librería, para el uso de la tarjeta SD hay que incluir las librerías **SPI** y **SD**.

Declaramos los pines que vamos a utilizar como constantes con un nombre para que el resto del programa sea más legible y por si hay que realizar algún cambio que sea más sencillo.

```
#define receptor 2
#define sd_pin 10
#define led_sd 3 //Led de actividad de la SD
#define led_listo 4 //Led que indica que el programa está esperando recibir una transmisión
#define led_recibido 7 //Led que indica que se ha recibido un mensaje
#define led_error 5 //Led que indica que ha habido un problema/error
#define led_aviso 6 //Led que indica si se ha perdido algún mensaje doble (si se han perdido las dos repeticiones es un error directamente

```

De la misma manera que en el emisor se podía seleccionar la opción de doble envío, aquí hay que seleccionarla si queremos que no se guarden mensajes repetidos.

`const boolean dobleenvio = true;`

Con esto, en programa va a comparar el número que precede al mensaje con el anterior que se recibió y solo va a guardar los mensajes que sean nuevos.

## Setup

El programa inicia la comunicación con el puerto serie, con la tarjeta y con el receptor de radio.
**Si no se quiere utilizar tarjeta SD hay que utilizar el programa original**, porque si no se inicia correctamente la tarjeta SD el programa entra en un bucle infinito.

La comunicación con el ordenador se inicia porque aunque no se pueden leer los mensajes que envía Arduino con el programa de C, **sí que se pueden ver los mensajes que llegan y más información sobre el estado del programa desde el monitor serie del IDE de Arduino**.

## Loop

Recibe el mensaje, lo guarda, comprueba el número de bloque y guarda el mensaje en la tarjeta SD y los envía también por el puerto serie.

La **función mensajesperdidos** extrae del String entrante el número de bloque y lo compara con el último número de bloque que se recibió. Si la diferencia entre dichos números no es uno, se ha perdido algún bloque, por lo tanto, se avisa, porque esto imposibilitaría la desencriptación.

```
void mensajesperdidos(char entrante[], int bloque, int anteriorbloque){
       bloque = ((entrante[0]-'0')*100)+((entrante[1]-'0')*10)+(entrante[2])-'0';
       if ((bloque-anteriorbloque)>1){
          Serial.println("ADVERTENCIA:");
          Serial.println("Uno o más mensajes no han sido recibidos");
          Serial.println("Solución: reiniciar");
          digitalWrite (led_aviso, HIGH);
       }
}
```
Si el **doble envío está activado**, además de todo el proceso de recepción del mensaje, se ejecuta la siguiente comprobación:

`if (bloque!=anteriorbloque)`

Si es cierto, significará que el mensaje es nuevo y se procede a su guardado.
Si es falso solo se advierte que el mensaje es repetido.y no se guarda nada.



Cada vez que se recibe un mensaje se utilizan funciones de la librería SD para guardar el mensaje.