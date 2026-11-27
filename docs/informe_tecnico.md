# Síntesis técnica del proyecto CosmicWatch / MunRa

## 1. Fuente y alcance

Esta síntesis integra el [informe académico original](informes/informe_proyecto_original.pdf), los archivos MunRa, el programa entregado, las fotografías reales y el CAD propio de la carcasa. El informe se conserva íntegro, sin alterar su texto ni sus imágenes. Su portada identifica a la Universidad San Francisco de Quito, Colegio de Ciencias e Ingenierías, a los integrantes «ANDREZ GAVILÁNEZ-MARCOS SUAREZ», a la docente Malena Lona Caza y la fecha 2 de diciembre de 2025.

El prototipo se documenta como CosmicWatch versión 2, según la denominación proporcionada por su responsable. La arquitectura verificable en el material aportado es **Raspberry Pi Pico con MicroPython**. El esquema reproducido en la página 4 del informe está marcado `Rev v2.1`, marzo de 2024; esa etiqueta se atribuye al esquema y no se presenta como una revisión comprobada de la placa física.

## 2. Propósito y objetivos

El propósito es disponer de una herramienta didáctica para introducir la detección de astropartículas y la instrumentación electrónica. El trabajo integra un sensor SiPM y un centellador, el acondicionamiento analógico, el procesamiento mediante microcontrolador y una interfaz OLED. Los objetivos constructivos son ensamblar la electrónica, cargar el programa, integrar los elementos del detector y alojarlos en una caja propia fabricada por impresión 3D.

El informe también plantea la lectura de presión y temperatura. El archivo `bmp280.py` y su uso desde el programa principal respaldan la incorporación de esa función al software. Esto no equivale a demostrar una correlación ambiental cuantificada.

## 3. Arquitectura electrónica

El esquema de la página 4 representa las etapas de polarización del SiPM, amplificación de baja y alta ganancia, detección de máximo, alimentación auxiliar, microcontrolador, OLED, sensor ambiental, indicadores y conectores. Se conserva una [copia de la imagen del esquema](../hardware/esquematicos/esquema_detector_del_informe.png) extraída del PDF, además del documento original.

Las fotografías muestran ambas caras de la placa ensamblada. En una se distinguen las etapas analógicas identificadas como LGain, HGain y DC-DC Booster; en la otra se reconoce una Raspberry Pi Pico, un módulo sensor, el zumbador y los conectores. Estas imágenes documentan la construcción; no constituyen una caracterización eléctrica de cada etapa.

![Placa con Raspberry Pi Pico](../media/fotos/placa_microcontrolador.jpeg)

La página 5 del informe incluye un diagrama de la fuente de alimentación y comienza el listado de materiales; el listado continúa en las páginas 6 y 7. La página 7 incluye una tabla de compras con subtotal 332,45. Las cantidades de esa compra corresponden a lotes de componentes: el subtotal no se utiliza como costo unitario de un detector.

## 4. Programa y configuración recibidos

El archivo `softwaremunra.zip` aporta seis archivos, conservados byte por byte en [firmware/micropython/](../firmware/micropython/main.py):

| Archivo | Función identificada en el código |
| --- | --- |
| main.py | Configuración, inicialización y bucle de funcionamiento |
| functions.py | Funciones de soporte del detector e interfaz |
| bmp280.py | Controlador del sensor de presión y temperatura |
| ssd1306.py | Controlador de la pantalla OLED |
| sdcard.py | Controlador de tarjeta microSD |
| detectorName.txt | Identificador entregado: Hall |

La configuración recibida selecciona modo `running`, umbral `SignalThreshold = 200`, pantalla activada y zumbador desactivado. La pantalla se conecta por I2C en GP14/GP15 y las entradas analógicas se asignan a GP26/GP28. Estos valores describen los archivos recibidos; no se presentan como resultados de calibración.

Se verificó la sintaxis de los cinco archivos Python sin ejecutar el programa ni conectarlo al equipo. La ejecución requiere MicroPython, los periféricos y el cableado correspondientes. No se modifica el firmware en esta entrega ni se atribuye al equipo local la autoría completa de los controladores de terceros.

## 5. Diseño de la carcasa local

El responsable diseñó la caja en CAD y la fabricó por impresión 3D. Se incluyen cuatro STEP originales: cuerpo principal, tapa superior y paneles frontal y posterior. Los modelos se verificaron previamente como sólidos válidos y se generaron STL de intercambio y vistas independientes.

El plano acota el cuerpo en 110 × 90 × 50 mm, con pared de 2,5 mm. La extensión máxima del STEP del cuerpo es 111 × 50 × 90 mm en sus ejes locales. Se conserva esa diferencia entre la cota nominal y la envolvente del sólido, sin escalar la geometría. La tapa ocupa 110 × 90 mm y tiene espesor máximo de 3 mm; los paneles, 110 × 50 mm y espesor máximo de 2,5 mm.

El cartucho atribuye el dibujo a Andrés S. Gavilánez, con escala general 1:2 y sección B-B 1:1. Los STL suministrados en esta carpeta son derivados de los STEP, sin identificarlos como los archivos originales usados para imprimir.

La configuración es común a las cuatro piezas: Generic PLA, perfil `0.20mm SPEED (modificado)`, perfil de impresora `Original Prusa i3 MK3S & MK3S+`, relleno 30%, soportes «En todos los sitios», casilla «Balsa» desactivada y escala 100% en X, Y y Z. Los ajustes detallados no visibles en la captura no se completan por suposición.

![Caja fabricada y montaje del proyecto](../media/fotos/detector_armado_vista_2.jpeg)

## 6. Archivos mecánicos MunRa

El ZIP MunRa contiene archivos SolidWorks de un ensamble y seis piezas, un STL de soporte de PCB, un plano para corte láser y dos PDF de material gráfico. Todos se mantienen con sus nombres y contenidos originales dentro de [hardware/munra/](../hardware/munra/README.md). Se documentan como un conjunto de referencia aportado, separado de los cuatro STEP de la caja propia. No se afirma que cada pieza del conjunto MunRa se haya fabricado en este prototipo.

## 7. Resultados del desarrollo

Se completaron el ensamblaje, la programación, el montaje y las pruebas con un detector, según la información del responsable. La entrega incorpora el informe académico que describe el proyecto, las fotografías de la electrónica y del montaje, los archivos del programa y el diseño mecánico local.

El resultado constructivo es un sistema integrado con placa electrónica, microcontrolador y carcasa fabricada. La documentación disponible permite consultar los componentes y las etapas funcionales y acceder al programa sin extraerlo del PDF. No se asignan valores de eficiencia, flujo, tasa o correlación ambiental que no estén sustentados por una evaluación cuantitativa incluida en el material.

## 8. Discusión de coherencia documental

El texto del informe menciona Arduino Nano, mientras que sus propios listados de código, el esquema y la fotografía corresponden a Raspberry Pi Pico. Por eso, esta síntesis utiliza Pico para describir la implementación aportada y conserva el informe original como antecedente, sin corregirlo silenciosamente.

También se evita trasladar a la caja propia las dimensiones 66,4 × 70,0 × 39,9 mm, la masa 200 g y el consumo 0,4 W que aparecen en el manual del informe. El CAD propio presenta otras dimensiones y esos valores no se identifican allí como mediciones realizadas sobre el montaje fotografiado. La denominación v2 del proyecto y la revisión v2.1 del esquema se mantienen como datos de distinta procedencia.

## 9. Conclusiones

El proyecto integra conocimientos de electrónica, programación y fabricación digital en un detector con finalidad educativa. El montaje de la electrónica y la programación se complementan con una carcasa CAD propia impresa en 3D. Las fotografías respaldan la realización física del equipo, y los archivos entregados permiten consultar el diseño de la caja y el programa MicroPython.

La organización separa el diseño local, los materiales MunRa y los desarrollos originales CosmicWatch, conservando la atribución y la procedencia. El repositorio reúne así una base documental concreta para compartir el trabajo con WP2FabLabs de EL-BONGO Physics.

## Fuentes

1. Equipo del proyecto. *Proyecto de Electrónica Básica: Detector de Astropartículas*. USFQ, 2 de diciembre de 2025. [PDF original](informes/informe_proyecto_original.pdf).
2. Archivos `MunRa.zip` y `softwaremunra.zip` aportados por el responsable; originales en [fuentes/](fuentes/README.md).
3. Fotografías del prototipo y STEP del diseño local aportados por el responsable. [Procedencia de la actualización](procedencia_materiales.csv).
4. Referencias del desarrollo original y enlaces de contexto: [referencias.md](referencias.md).
