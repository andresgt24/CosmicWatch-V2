# CosmicWatch / MunRa: detector de astropartículas y caja de diseño propio

Proyecto de construcción, programación e integración de un detector CosmicWatch, identificado por su responsable como **versión 2**, con una carcasa propia diseñada en CAD y fabricada por impresión 3D. Documentación preparada para **EL-BONGO Physics / WP2FabLabs**.

![Detector armado con la caja impresa en 3D](media/fotos/detector_armado_vista_1.jpeg)

## Propósito y trabajo realizado

El proyecto desarrolla una herramienta didáctica para estudiar la detección de radiación cósmica mediante un centellador plástico, un fotomultiplicador de silicio (SiPM), electrónica analógica y un microcontrolador. Se completaron el ensamblaje electrónico, la programación, la integración de la carcasa y las pruebas de funcionamiento con **un solo detector**, según lo comunicado por su responsable.

El aporte local comprende el montaje y la integración del equipo, junto con el **diseño CAD propio de la caja y su fabricación por impresión 3D**. Se conservan por separado los archivos mecánicos de referencia MunRa y los modelos propios de la caja.

## Material incluido

| Carpeta | Contenido |
| --- | --- |
| [docs/](docs/README.md) | Informe original de 36 páginas, síntesis técnica, guía de operación y referencias |
| [firmware/](firmware/README.md) | Programa MicroPython y sus librerías, extraídos de softwaremunra.zip |
| [software/](software/README.md) | Orientación sobre las herramientas de programación y el software aportado |
| [hardware/](hardware/README.md) | Cuatro STEP propios, STL derivados, plano principal, esquema y archivos mecánicos MunRa |
| [media/](media/README.md) | Cuatro fotografías reales de las placas y el montaje, más la configuración de impresión |
| [results/](results/README.md) | Resumen de los resultados constructivos y de integración |
| [data/](data/README.md) | Alcance del material documental de esta entrega |

## Electrónica y programa

| Placa: etapa analógica | Placa: microcontrolador |
| --- | --- |
| ![Etapa analógica](media/fotos/placa_etapa_analogica.jpeg) | ![Raspberry Pi Pico](media/fotos/placa_microcontrolador.jpeg) |

El paquete aportado contiene `main.py`, `functions.py`, `bmp280.py`, `ssd1306.py`, `sdcard.py` y `detectorName.txt`. Se conservan **sin modificar** en [firmware/micropython/](firmware/micropython/main.py). La fotografía muestra una **Raspberry Pi Pico**; el programa utiliza MicroPython y el esquema incluido en el informe identifica `Rev v2.1` (marzo de 2024). El texto introductorio del informe menciona Arduino Nano: esa denominación no coincide con la placa fotografiada ni con el código entregado. Consultar la [nota de correspondencia técnica](docs/correspondencia_tecnica.md).

## Caja propia e impresión 3D

La caja consta del cuerpo principal, la tapa y los paneles frontal y posterior. Se incluyen los [STEP y las vistas de las piezas](hardware/caja/README.md), el [plano original](hardware/caja/planos/plano_cuerpo_principal.pdf) y la [ficha de fabricación](hardware/caja/ficha_fabricacion.md). El plano acota el cuerpo en 110 × 90 × 50 mm, con pared de 2,5 mm.

Por indicación del responsable, las **cuatro piezas** comparten esta configuración:

| Parámetro | Ajuste |
| --- | --- |
| Filamento | Generic PLA |
| Perfil de impresión | 0.20mm SPEED (modificado) |
| Perfil de impresora | Original Prusa i3 MK3S & MK3S+ |
| Relleno | 30% |
| Soportes | En todos los sitios |
| Balsa | Casilla desactivada |
| Escala X / Y / Z | 100% / 100% / 100% |

La [captura y su alcance](hardware/caja/parametros_impresion.md) documentan los ajustes visibles. Los materiales MunRa de [hardware/munra/](hardware/munra/README.md) contienen otro conjunto de archivos de fabricación y SolidWorks; se mantienen como materiales aportados de referencia.

## Documentos principales

1. [Informe académico original](docs/informes/informe_proyecto_original.pdf), fechado el 2 de diciembre de 2025.
2. [Síntesis técnica actualizada](docs/informe_tecnico.md).
3. [Inventario y procedencia](docs/estado_documental.md).
4. [Guía de operación y programación](docs/guia_operacion.md).
5. [Guía para subir a GitLab](docs/subir_a_gitlab.md).

**Equipo del informe:** Andrés Gavilánez y Marcos Suarez. **Institución:** Universidad San Francisco de Quito, Colegio de Ciencias e Ingenierías. **Docente:** Malena Lona Caza. La grafía exacta de la portada y los créditos de la caja se detallan en [AUTHORS.md](AUTHORS.md).

El diseño de referencia pertenece al proyecto CosmicWatch y sus colaboradores. Los materiales originales conservan sus créditos; la organización del repositorio y el diseño local de la caja se distinguen en [ATTRIBUTION.md](ATTRIBUTION.md). El paquete está preparado para revisión y carga; no se ha publicado en GitLab.
