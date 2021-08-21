## Antes de iniciar

Se recomienda activar la `depuración (verbose)` de la carga y la compilación; y cargar la siguiente URL de las placas `ESP32` en las preferencias de Arduino IDE: `https://dl.espressif.com/dl/package_esp32_index.json`

Menú Archivo -> Preferencias:

[[Pre requisitos.png]]

Posteriormente, necestias instalar las siguientes librerías:
* Adafruit GFX Library
* Adafruit Neo Pixel
* Adafruit SSD1306
* ESP32 digital RGB LED Drivers

Menú Sketch -> Incliur Librerías -> Administrador de Librerías:

[[Administrador de Librerias.png]]

[[Instala Libreria.png]]


Por ultimo, es necesario cargar la placa ESP32 desde el menú Herramientas -> Placas -> Administrador de placas:

[[Administrador de placas.png]]

[[Instala Placa.png]]

Terminar la configuracion de Arduino seleccionando las siguientes opciones desde el menú Herramientas:

* Placa: DOIT ESP32 DEVKIT V1
* Velocidad de Carga: 115200
* Frecuencia de Flash: 80MHz
* Puerto: COMX

## Compilación y Carga
1. Abrir con `Arduino IDE` el archivo `badgeOwasp.ino` descargado desde `https://github.com/vicmej/badge-Owasp/tree/main/src`.
2. Ir al menú `Sketch -> Verificar/Compilar`.
3. Ir al menú `Sketch -> Cargar`.
4. Revisar en la salida de la consola que no existan errores de compilación y que la carga haya sido exitosa:

[[Compilacion]]

[[Carga1.png]]

[[Carga2.png]]
