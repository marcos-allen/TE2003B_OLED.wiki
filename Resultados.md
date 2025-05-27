
Una vez realizadas las conexiones necesarias, se puede ejecutar el programa en la terminal de la Raspberry Pi 4, para esto se utiliza el siguiente comando en terminal.
``` 
python oled.py
``` 

A continuación se muestran imágenes de los nombres y el mensaje en la pantalla OLED:
<table>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/d083aa9e-c98f-4f0a-9bca-745117eef35f alt="Nombres"></td>
        <td><img src=https://github.com/user-attachments/assets/e8572d7f-08ba-4a92-95d8-a67b69cea2a5 alt="Mensaje"></td>
    </tr>
</table>

---

### Funcionamiento correcto del programa

Como se observa en las imágenes anteriores, los nombres y el mensaje se muestran correctamente en la pantalla OLED.

### Análisis del comportamiento

- Las señales digitales de salida de la Raspberry son las adecuadas y no se detectó pérdida de datos.
- Los mensajes aparecen completos en la pantalla (y aparecen correctamente dentro de las dimensiones).

### Definición de errores

Podemos ver que el funcionamiento fue correcto; sin embargo, se consideraron posibles fuentes de error que podrían afectar el funcionamiento, a continuación se muestran los siguientes:
- **Errores por una pantalla inadecuada:** el diseño presentado considera una pantalla OLED de 128x64; sin embargo, también existen pantallas de 128x32, por lo que de utilizar una pantalla con las medidas incorrectas, el comportamiento no corresponderá con el esperado. Es importante verificar previamente el tamaño de la pantalla, o hacer las modificaciones necesarias en el código.
- **Errores en el cableado:** es necesario hacer una validación con pruebas individuales antes del funcionamiento completo.
