Para la actividad se utilizaron los siguientes materiales:
* Raspberry Pi 4
* Pantalla OLED de 128x64
* Cables tipo jumper hembra-hembra

Para realizar las conexiones de la pantalla OLED, primero se consultó la asignación de pines del Raspberry Pi 4 como se muestra en siguiente imagen, para determinar los pines de comunicación I2C. De este modo, los pines utilizados fueron los siguientes: GPIO2 / I2C SDA, GPIO3 / I2C SCL, 3V3 y GND.
<p align="center">
  <img src="https://github.com/user-attachments/assets/c9e5d9a5-2218-42cb-8651-a3bdd5e93103" alt="Raspberry-Pi-4-Pinout" width="600">
</p>

De este modo, la siguiente imagen muestra las conexiones de los elementos utilizados en la actividad.
<p align="center">
  <img src="https://github.com/user-attachments/assets/d10379a5-9294-4ccf-a9e6-ecf1a4aec696" alt="Conexiones" width="600">
</p>

La siguiente tabla muestra las conexiones entre las terminales de la pantalla OLED y la Raspberry Pi 4.
| Terminal de la OLED  | Pin de la Raspberry |
|----------------------|------------------|
| GND                  | 14 (GND)       |
| VCC                  | 1 (3V3)      |
| SCL                  | 5 (I2C SCL)      |
| SDA                  | 3 (I2C SDA)      |