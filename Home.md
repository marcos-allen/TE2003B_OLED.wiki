## Welcome to the TE2003B_OLED wiki!

**Elaborado por:** <br>
Tania Sofia Arrazola Bello | A01738124<br>
Marcos Allen Martínez Cortés | A01737939<br>
José Eduardo Sánchez Martínez | A01738476<br>

***

## Descripción
El objetivo de la actividad almacenada en este repositorio es analizar la funcionalidad y configuración del puerto I2C de una Raspberry Pi 4, para ello se utilizará una pantalla OLED de 128x64 caracteres con comunicación I2C.

El desarrollo cuenta con las siguientes **características**:
* Se envía desde la Raspberry el nombre de los integrantes del equipo de trabajo a la pantalla.
* Se habilita una opción en la que el usuario, a través del teclado de la computadora conectado a la Raspberry, pueda enviar un mensaje a imprimirse en la pantalla OLED (no mayor a 50 caracteres).

Las herramientas empleadas incluyen la Raspberry Pi 4, pantalla OLED de 128x64 junto con jumpers para su conexión, y Python 3 en la Raspberry Pi 4 junto con las librerías `PIL`, `adafruit_ssd1306` y `time`.

Por otro lado, para garantizar la validez de los resultados, se documentará el proceso de conexión, el código usado y se verificará que el mensaje se muestre correctamente en la pantalla OLED. Además, las condiciones del sistema, como el sistema operativo, arquitectura y versiones utilizadas, se especificarán para asegurar la reproducibilidad del experimento

***

### Evidencia de la actividad
Como evidencia de la actividad, se **documenta** a continuación:
* La forma en la que se conectó cada elemento de la práctica.
* El código empleado para verificar la funcionalidad de su esquema de comunicación.
* La respuesta del sistema.