## ¿Qué restricciones tengo a la hora de usar el programa?
El programa tiene ciertas **limitaciones** producto **del lenguaje de programación** en el que está escrito, solo puede usar archivos con la extensión **(.txt)**, además C **no** puede leer **acentos ni cedillas** así que se recomienda encarecidamente no escribir con estos caracteres ya que la encriptación y la desencriptación tendrán **problemas de lectura**.

## ¿Por qué se recomienda una contraseña de 12 caracteres?
Como en todas partes recomendamos usar los doce caracteres máximos que permite el programa ya que dichos caracteres formarán parte de una serie de cálculos para después sacar el hash con el que se encriptará.
Cuantos más **caracteres vacíos** escribas más probable es que ciertas partes del **texto** queden **sin encriptar**.

## ¿Cómo puedo recibir archivos?
Antes que nada deberá tener disponible el arduino configurado con lector de tarjeta SD, ya que una vez se haya enviado un archivo, nuestro dispositivo registrará los datos en dicha SD permitiéndonos más tarde describir la ruta de esta en la opción de desencriptar y tener el archivo legible.

## ¿Preguntas sobre Arduino?
¡Visita la sección FAQs dentro de la página de Arduino!

[Wiki sobre la parte de Arduino - Sección de preguntas y respuestas](https://github.com/aigora/twE105_1920-vitamina_c/wiki/Arduino---Hardware#m%C3%A1s-informaci%C3%B3n-sobre-los-componentes-faqs)

## ¿Por qué no se establece la conexión con el puerto serie automáticamente?
Si bien es cierto que existe la posibilidad de que la conexión se establezca sin necesidad de que el usuario especifique el puerto, esta opción debe seleccionarse desde el menú para establecer la conexión. Pero, ¿por qué?. La respuesta es muy sencilla: el programa utilizado para la conexión automática conecta con el primer puerto serie que encuentra, que no es necesariamente el deseado, por lo que el usuario tiene que tener posibilidad de elegir.

## ¿Tengo un límite a la hora de enviar archivos?
Efectivamente, el programa solo puede enviar 90 caracteres vía radio (pendiente de optimización).