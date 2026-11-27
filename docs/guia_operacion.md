# Guía de consulta, programación y operación

## Equipo documentado

El material aportado muestra una Raspberry Pi Pico con un detector por centelleo, sensor BMP280 y pantalla OLED. Se utilizó un solo detector. El esquema del informe está marcado Rev v2.1; consultar [correspondencia técnica](correspondencia_tecnica.md) antes de intercambiar archivos de distintas revisiones.

## Programa recibido

1. Consultar [firmware/README.md](../firmware/README.md) y el programa `main.py`.
2. Usar un entorno compatible con MicroPython para Raspberry Pi Pico. El comentario inicial del archivo menciona la configuración del intérprete MicroPython RPPico y la carga mediante BOOTSEL; no se incluye una imagen UF2 ni la versión exacta del intérprete utilizado.
3. Tras disponer del intérprete apropiado, copiar los seis archivos de `firmware/micropython/` al sistema de archivos de la Pico, manteniendo sus nombres y permitiendo que los módulos se importen desde el mismo directorio.
4. `main.py` es el punto de entrada; `detectorName.txt` contiene el nombre `Hall` recibido. Consultar los parámetros antes de cambiar el umbral o asignaciones de pines.

Los archivos están preservados sin cambios. La revisión documental verificó su sintaxis; no sustituye una prueba del programa en la placa conectada.

## Uso y mantenimiento

Consultar la sección 8 del [informe original](informes/informe_proyecto_original.pdf) para la descripción de la interfaz, el reinicio y los conectores. La pantalla OLED, el botón y los indicadores forman parte del diseño descrito. Mantener el centellador y su acoplamiento óptico protegidos y revisar la integridad mecánica de los cierres de la carcasa antes del traslado. Para inspeccionar o desmontar la electrónica, desconectar previamente la alimentación.

El esquema de alimentación externa del informe y la fuente visible en las fotografías forman parte del montaje documentado. El valor de salida indicado en ese diagrama no se interpreta como tensión admisible en el USB de la Pico.

## Reproducción de la caja

Consultar la [ficha de fabricación](../hardware/caja/ficha_fabricacion.md) y la [configuración común](../hardware/caja/parametros_impresion.md). Aplicar los mismos parámetros documentados a cuerpo, tapa y paneles. Las temperaturas, la orientación y otros ajustes no visibles no se completan por suposición.
