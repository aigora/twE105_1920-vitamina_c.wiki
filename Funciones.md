# Funciones 

Una parte fundamental de nuestro proyecto se basa en las funciones, ya que, a la hora de trabajar con un programa informático el uso de las funciones agiliza mucho tanto la parte productiva per se, así como la parte de mantenimiento a la hora de depurar errores.
##  Funciones básicas 
Como la función de pedir contraseña, la cual se basa en introducir simplemente la contraseña para que el programa comience.
 
## Funciones (encriptación)
**-Función UDC**:(Se encarga de pasar la contraseña a unidades, decenas y centenas).

**-Función Pares_a_Binario**:(Pasamos los pares a 0 y los impares a 1).

**-Función Binario_a_Decimal**:(Como su propio nombre indica es una función que pasa de binario a decimal)

**-Funcion Pasa_char_a_ascii**(Mediante un bucle pasamos los caracteres a su correspondiente valor en ascii.)

**-Funcion_desplazamiento**(Es la función mas importante de nuestro desencriptador, la magia de esta función es la base de el funcionamiento de nuestro proyecto).
 
## Funciones (Desencriptacion)
Las funciones de la desencriptacion funcionan con el mismo razonamiento , excepto que en vez de sumar el hash, lo restamos, por lo cual facilitamos y simplificamos mucho el proyecto en cuanto a la parte de desarrollo.

# Ficheros 
Una de las funcionalidades principales de nuestro proyecto se basa en el trabajo con ficheros, ya que el principal objetivo es poder mandar mensajes (parte de ARDUINO) de manera segura . 

**Fichero (Entrada)**-Este sera el fichero principal, en el cual estará el mensaje que querremos encriptar, es decir el mensaje que vamos a enviar y lo queremos hacer de forma segura.

**Fichero(Salida)**-Este sera el fichero que le llegara al destinatario (encriptado), fichero con el cual la parte de desencriptación de nuestro programa deberá trabajar .En cristiano, este será el mensaje que recibiremos y que deberemos "pasar" por el desencrpitador.    

# Librería Serial
Es una librería capaz de establecer una conexión con un Arduino mediante el puerto serie, de enviar datos y de finalizar dicha conexión. Como función novedosa, incluye la posibilidad de establecer la conexión automáticamente. Este proceso lo realiza recorriendo un vector bidimensional que contiene los nombres de los puertos serie COM1 a COM9. Va probando cada uno y en cuanto consigue conectar con uno, deja de buscar. Esto tiene pros y contras. Por una parte es más sencillo de cara al usuario, no hace falta recordar el puerto al que se conecta Arduino (además de no ser siempre el mismo). El problema es la falta elección, no puedes elegir a qué puerto te conectas. Para ello, existe en el submenú implementado en el menú principal; la posibilidad de elegir manualmente el puerto al que conectarse.

# Librería Gráficos
Es una librería que permite el uso de pequeños "gráficos" como barras de progreso. En este momento, no están en uso el 100% de las funciones de esta librería.
Entre las que estás en uso se encuentran las relacionadas con las barras de progreso. Permiten iniciarla, añadirle un título, actualizarla y finalizarla, escribiendo "COMPLETO" junto a la barra o escribiendo de igual modo "INTERRUMPIDO/ERROR".
Incorpora un "gráfico" que informa sobre un error y dibuja un ordenador con una exclamación en la pantalla y otro "gráfico" a modo de logotipo utilizado como cabecera en la versión Vitamina_C_Complex.
Los gráficos se crean mediante una cadena de caracteres constante que contiene una lista de caracteres ASCII, muchos de ellos del ASCII extendido, como por ejemplo 176, 177, 178, 219 ó 220, que son diferentes tipos de rectángulos.