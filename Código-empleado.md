El código empleado ([oled.py](https://github.com/marcos-allen/TE2003B_OLED/blob/main/oled.py)) para verificar la para verificar la funcionalidad del esquema de comunicación fue desarrollado en el lenguaje de programación Python y se desglosa a continuación.

---

## Librerías
El código presentado comienza con la importación de dos librerías, `RPi.GPIO as GPIO` que permite la configuración de los pines de propósito general, y `time` que permite el uso de la función `sleep()` para controlar la duración de las transiciones del contador.
``` python
from board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import time
```
---

## Configuraciones iniciales
``` python
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()
width = disp.width
height = disp.height
```
---

## Función imprimeNombres
``` python
def imprimeNombres():
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    draw.rectangle((200,200,width,height), outline=300, fill=270)
    
    time.sleep(2)
    draw.text((15, 20), 'Marcos\nTania\nJosé', font=font, fill=270)
    disp.image(image)
    disp.show()
```
---

## Función imprimeMensaje
``` python
def imprimeMensaje():
    mensaje = input("Ingresa un mensaje (no mayor a 50 caracteres):")
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    
    time.sleep(2)
    draw.text((15, 20), mensaje, font=font, fill=270)
    disp.image(image)
    disp.show()
```
---

## Llamado a funciones
El programa finaliza con la llamada a las funciones antes mencionadas; de este modo, primero se imprimen los nombres, después se solicita una vez un mensaje al usuario y posteriormente se imprime dicho mensaje.
``` python
imprimeNombres()
imprimeMensaje()
```