# Caja del detector: piezas y plano

Se documenta una carcasa de diseño propio, fabricada por impresión 3D según el responsable del proyecto. Se incorporan cuatro modelos STEP y el plano técnico de la pieza principal.

## Vistas de las piezas

Las siguientes imágenes son vistas del CAD, no fotografías de las piezas impresas. Cada pieza se presenta por separado; no representan una verificación del ensamble.

| Cuerpo principal | Tapa |
| --- | --- |
| ![Cuerpo principal](vistas/cuerpo_principal.png) | ![Tapa](vistas/tapa_superior.png) |

| Panel posterior | Panel frontal |
| --- | --- |
| ![Panel posterior](vistas/panel_posterior.png) | ![Panel frontal](vistas/panel_frontal.png) |

## Archivos y medidas

| Elemento | Dimensiones documentadas | Fuente |
| --- | --- | --- |
| Cuerpo principal | 110 × 90 × 50 mm nominales; pared acotada de 2,5 mm | Plano aportado |
| Cuerpo principal, extensión máxima del STEP | X=111, Y=50, Z=90 mm | Caja envolvente del sólido, que incluye toda su geometría |
| Tapa | X=110, Y=3, Z=90 mm | STEP de la tapa |
| Panel posterior | X=110, Y=50, Z=2,5 mm | STEP posterior |
| Panel frontal | X=110, Y=50, Z=2,5 mm | STEP frontal |

La extensión de 111 mm en el STEP del cuerpo se distingue de los 110 mm nominales acotados en el plano; los archivos se conservaron sin modificar. Las dimensiones XYZ reflejan el sistema de coordenadas de cada archivo y no son una validación de holguras de montaje.

- [Ficha de diseño y fabricación](ficha_fabricacion.md).
- [Configuración de impresión común a las cuatro piezas](parametros_impresion.md).
- [Plano original del cuerpo principal](planos/plano_cuerpo_principal.pdf).
- [Modelos STEP](../cad/README.md).
- [STL derivados](../stl/README.md).
- [Verificación geométrica](verificacion/geometria_cad.json).

El cartucho del plano identifica «Estructura del Proyecto», a Andrés S. Gavilánez en el campo de dibujo, escala general 1:2 y sección B-B a 1:1. Se conservó el PDF original; no se presenta como un plano completo del resto de piezas ni como un archivo de laminado para impresión 3D.
