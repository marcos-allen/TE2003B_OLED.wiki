## Diseño de la solución propuesta
La metodología que se usó en este proyecto fue la siguiente:

1. **Preparación del entorno de trabajo:**
   - Se verificará que Raspberry Pi 4 estuviera correctamente alimentada y funcional.
   - Se instalarán las herramientas necesarias en la Raspberry Pi  (por ejemplo, para el uso de Python con `pyserial`<sub>1</sub>  se utiliza ``` pip install pyserial ```).

2. **Conexión física de los dispositivos:**
   - Se conectará la pantalla OLED con el Arduino a la Raspberry Pi utilizando jumpers con los pines designados para I2C.

3. **Lectura de datos en la Raspberry Pi 4:**
   - Se desarrollará el código en Python para enviar los mensajes por I2C a la pantalla OLED.
   - Se imprimirán en la pantalla OLED los nombres de los integrantes del equipo.
   - Se recibirá el mensaje que desee imprimir el usuario.
   - Se imprimirá en la pantalla OLED el mensaje enviado por el usuario.

4. **Verificación de la comunicación:**
   - Se monitoreará la salida a través de la visualización de los nombres y el mensaje en la pantalla OLED para confirmar que los mensajes se transmitieran correctamente. 

---
## Entradas y Salidas

### Entradas (Raspberry)
  - Mensaje: el usuario a través del teclado de la computadora conectado a la Raspberry, puede enviar un mensaje no mayor a 50 caracteres.

### Salidas (Raspberry)
   - Nombres: enviar desde la Raspberry el nombre de los integrantes de su equipo de trabajo a la pantalla.
   - Mensaje del usuario: enviar a imprimir el mensaje ingresado por el usuario.

### Visualización (Pantalla OLED)
  - Visualización de los nombres y mensajes enviados de la Raspberry a la pantalla OLED en orden, sin errores de transmisión.


---
## Condiciones de operación del experimento

Las condiciones de operación del experimento son aquellas que se necesitan para operar y ejecutar de manera correcta el programa realizado. Estas son las siguientes:
- Se debe tener instaladas las herramientas necesarias para la ejecución del código en la Raspberry Pi).
- En la Raspberry Pi, se debe contar con el paquete `pyserial`<sub>1</sub> para la recepción de datos vía UART.
- También se requieren comandos de ejecución específicos para verificar la conexión del dispositivo UART y correr el script de recepción:
   - Para Verificar dispositivo UART conectado por USB a la Raspberry: 

     ```bash $ dmesg | grep tty ```
   - Para Ejecutar script en Python: 

     ```$ python uart.py ```
- Se necesita acceso a la terminal donde se ejecutará el programa.

---
### Especificaciones del sistema

- **Dispositivo:** Raspberry Pi 4  
- **Sistema operativo:** Raspbian Raspberry Pi OS (Legacy, 32-bit) Full, Debian Bullseye. 
- **Modo del sistema operativo:** 32 bits  
- **Arquitectura del procesador:** ARMv8  
- **Lenguaje usado en Raspberry:** Python 3  
- **Librerías empleadas:** `pyserial`

<sub>1</sub> `pyserial` es una librería de Python que permite establecer comunicación serial UART entre la computadora o Raspberry Pi y dispositivos externos como microcontroladores. Facilita la apertura, lectura y escritura en puertos seriales (/dev/tty* en Linux), lo que permite recibir o enviar datos fácilmente a través de scripts en Python, sin necesidad de programación de bajo nivel.
