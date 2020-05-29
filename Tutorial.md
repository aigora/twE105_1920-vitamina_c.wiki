# Vitamina_C_Simple
## Usuario y Contraseña
Nada más ejecutar el .exe el programa nos dará la bienvenida con la pantalla de inicio de sesión. Como podrá leer si es la primera vez que usa el programa deberá crear un usuario con la opc.2, más abajo nos presentará las opciones:

1. **Iniciar sesión como usuario ya registrado:**

Aquí deberá seguir las instrucciones, ingresar usuario y contraseña pulsando la tecla enter para confirmar cada uno de los datos. Tenga en cuenta que a medida que se equivoque deberá esperar cada vez más para volver a intentarlo. 

2. **Crear un nuevo usuario:**

Esta opción deberá ser la primera en ser ejecutada si no ha utilizado el programa antes o desea crear un nuevo usuario, le pedirá que ingrese un usuario y la contraseña dos veces a modo de confirmación. Recuerde que para ingresar los respectivos datos debe pulsar la tecla enter una vez haya acabado de escribirlos.

![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Encriptacion/Imagen%20inicio.jpeg)

[Esta parte está todavía en desarrollo servirá más adelante para mejorar la seguridad y acelerar los procesos para el usuario]

## Opciones
La siguiente pantalla le ofrecerá tres opciones.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Encriptacion/Imagen%20Menu%20inicial.jpeg)

1. **Encriptar un archivo:**

En este apartado debe leer con cautela las indicaciones, ingrese la contraseña que se usará para encriptar/desencriptar el texto que desee, no es necesario que coincida con su contraseña de usuario pero sí se recomienda un uso de 12 caracteres para evitar una encriptación poco eficiente.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Encriptacion/Password.jpeg)
Posteriormente deberá definir la ruta del archivo (o el nombre con la terminación correspondiente si el fichero ya se encuentra en la misma carpeta).
Una vez introducido pulsaremos enter y deberán salirnos los respectivos mensajes de confirmación.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Parte%20encriptacion/ruta1.jpeg)
Si todo ha salido bien le pedirá ingresar la ruta del archivo (se da el mismo caso que en el paso anterior) donde desea escribir la encriptación (puede escribir el archivo inicial pero sobrescribirá los datos).
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Parte%20encriptacion/ruta2.jpeg)
Por última vez le saldrán los mensajes de confirmación de la tarea y le dará la opción a salir del programa ('N') o continuar pulsando cualquier tecla.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Parte%20encriptacion/2.jpeg)

2. **Desencriptar un archivo**

Este apartado funciona de manera idéntica al anterior en todos los aspectos y solo variará el texto encriptado que vayamos a traducir 
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Encriptacion/ruta1.jpeg)
y la ruta que definamos para la creación del archivo desencriptado.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Encriptacion/ruta2.jpeg)
La contraseña usada para desencriptar debe ser la misma que se usó para encriptar el archivo original, si no el mensaje será alterado y se deberá "encriptar" el archivo con la contraseña errónea para recuperar el archivo anterior.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Encriptacion/final_desencriptacion.jpeg)

3. **Salir**

Al pulsar esta opción se saldrá automáticamente del programa.
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Salir_opcion.jpeg)




# Vitamina_C_Complex
Cabe recordar que esta versión solo funciona en sistemas operativos Windows.
## Usuario y Contraseña
El modo de empleo es idéntico al de [Vitamina_C_Simple](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Tutorial#vitamina_c_simple) hasta aquí. 

![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Inicio%20de%20sesi%C3%B3n%20-%20Vitamina%20C%20Complex.jpg)

Las diferencias las encontramos al llegar al menú de opciones.

## Opciones - Menú principal

![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Menu%20-%20Vitamina%20C%20Complex.jpg)

1. **Encriptar** un archivo (ver Vitamina C simple)
2. **Desencriptar** un archivo (ver Vitamina C simple)
3. **Enviar un archivo por radio** - Se requiere Arduino y haber realizado la conexión (ver opción 4)

Como bien se indica en el propio menú, solo podemos utilizarla si se ha establecido la conexión con Arduino primero, ejecutando necesariamente la opción 4 ([+info - ¿Por qué no se realiza la conexión automáticamente?](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Preguntas-Frecuentes-y-limitaciones#por-qu%C3%A9-no-se-establece-la-conexi%C3%B3n-con-el-puerto-serie-autom%C3%A1ticamente)).

Aclarado esto, el funcionamiento de esta opción es muy sencillo, tan solo tenemos que introducir la ruta de acceso al archivo [igual que hacíamos al introducir la ruta de acceso al fichero que queríamos encriptar, etc](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Tutorial#opciones). Una vez sea lea el archivo, siempre y cuando no haya un error y se detenga el programa, el mensaje se comenzará a enviar. En la pantalla veremos unas barras de progreso (más o menos dependiendo de la longitud del mensaje) que nos indicarán que el mensaje se está enviando.

![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Envio.jpg)

Debe tenerse en cuenta que la correcta ejecución de esta parte del programa no implica su correcto envío por la radio, solo indica que se ha transmitido correctamente a la placa de Arduino. Si en el proceso en el que recibe el mensaje Arduino y lo envía se produce un error lo tendremos que ver indicado en el LED de error que conectemos a la placa.

4. **Establecer conexión con Arduino** - Se requiere Arduino
  
Accederemos a un submenú con las opciones de configuración.

![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Puerto%20serie%20-%20Menu.jpg)

Si queremos que se establezca conexión automáticamente ([+info - Librería Serial](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Funciones#librer%C3%ADa-serial)) pulsaremos 0. Si por el contrario queremos conectarnos a un puerto en concreto, tendremos que escribirlo, con las letras COM y seguido (sin espacio) del número de puerto. (Por ejemplo: COM3). Si queremos salir hay que escribir la palabra "salir".

![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Busqueda%20automatica%20del%20puerto%20serie.jpg)

   Si la conexión se establece correctamente, el programa vuelve al menú principal. Si hay algún error, vuelve al menú para establecer conexión. Ten en cuenta que si no consigues establecer conexión pero decides que quieres encriptar o desencriptar archivos en el ordenador, puedes salir de este menú y seguir usando el programa pero sin as funcionalidades que ofrece el uso de Arduino.

5. **Salir**: finaliza el programa.

Puedes ver como **recibir archivos** [aquí](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Preguntas-Frecuentes-y-limitaciones#c%C3%B3mo-puedo-recibir-archivos)

### Errores
Tanto en la versión simple como en la versión si se producen errores con las asignaciones de memoria o con los ficheros, se mostrará la siguiente pantalla con el error que se ha producido:
![](https://github.com/aigora/twE105_1920-vitamina_c/blob/master/IMAGENES/Error.jpg)
***
# Más información
Recuerda que si tienes **dudas** sobre el funcionamiento de alguna de las partes del programa **puedes consultar las páginas de preguntas y respuestas** del [proyecto](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Preguntas-Frecuentes-y-limitaciones) y [sobre el Hardware relacionado con Arduino](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Arduino---Hardware#m%C3%A1s-informaci%C3%B3n-sobre-los-componentes-faqs) además de toda la información más detallada en el resto de páginas de la wiki.