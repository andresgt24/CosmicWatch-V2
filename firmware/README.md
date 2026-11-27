# Programa MicroPython del detector

Los seis archivos de [micropython/](micropython/main.py) se extrajeron de `softwaremunra.zip`, entregado por el responsable, sin cambiar sus bytes. El ZIP original se conserva en [docs/fuentes/](../docs/fuentes/README.md).

| Archivo | Uso |
| --- | --- |
| main.py | Punto de entrada y configuración |
| functions.py | Funciones auxiliares e interfaz del detector |
| bmp280.py | Controlador del sensor ambiental BMP280 |
| ssd1306.py | Controlador de pantalla OLED SSD1306 |
| sdcard.py | Controlador de microSD |
| detectorName.txt | Nombre de detector: Hall |

## Plataforma y parámetros

El código utiliza `machine`, `micropython`, `framebuf`, `utime` y `uos`, por lo que requiere MicroPython. El comentario inicial de `main.py` indica MicroPython RPPico. La placa fotografiada es una Raspberry Pi Pico; no se trata de un programa Arduino Nano.

| Parámetro en main.py | Valor recibido |
| --- | --- |
| trigger_mode | running |
| SignalThreshold | 200 |
| OLED | True |
| Buzzer | False |
| OLED_SDA / OLED_SCL | GP14 / GP15 |
| SignalPin1 / SignalPin2 | GP26 / GP28 |
| Identificador leído de detectorName.txt | Hall |

Estos valores describen el código entregado; no certifican calibración ni la versión exacta cargada en una fecha determinada. No se recibieron un número de commit o una imagen UF2 del intérprete. Los cinco archivos Python pasaron una comprobación de sintaxis sin ejecución en el detector. Se preservan las atribuciones que figuran en los archivos; la autoría de los controladores no se atribuye automáticamente al equipo local.

Consultar la [guía de programación](../docs/guia_operacion.md) y la [correspondencia técnica](../docs/correspondencia_tecnica.md).
