## Antes de iniciar

Se recomienda activar la `depuración (verbose)` de la carga y la compilación; y cargar la siguiente URL de las placas `ESP32` en las preferencias de Arduino IDE: `https://dl.espressif.com/dl/package_esp32_index.json`

Menú Archivo -> Preferencias:



Posteriormente, necestias instalar las siguientes librerías:
* Adafruit GFX Library
* Adafruit Neo Pixel
* Adafruit SSD1306
* ESP32 digital RGB LED Drivers

Menú Sketch -> Incliur Librerías -> Administrador de Librerías:

![b4981c6dab81dba4c46a3ffbab72b63e.png](:/99f49e6c46a5400586d931a917dd3cee)

![ce5840a36fce35e499f9e2515dade8dd.png](:/6239edeb411e4481abab14c1e45ee1f9)


Por ultimo, es necesario cargar la placa ESP32 desde el menú Herramientas -> Placas -> Administrador de placas:

![2a12bc286c1f0e6d675fde160e25d77e.png](:/ec636646f83f4ca18ce4d93ba10b23a6)

![448e6afd0128015c76099425c3d8e3af.png](:/ba94a73d9ce9425b9afbab9b5f249b64)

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

![e8990f7fa89fb7ecf0816d3f45d3fe98.png](:/9f386ec07f144ad78397d4c9de4fecd2)

![1261b8f148edb94d1831c07964b3e3bc.png](:/dbfb31cf2fb54c11b5a6737053132756)

![cfb655b048011d119e7a6343f3aecf82.png](:/debc4ab7335d400cbf33fa5772e75b92)
