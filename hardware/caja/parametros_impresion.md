# Configuración de laminado aportada

Por indicación del responsable, se establece la **misma configuración de impresión para las cuatro piezas**: cuerpo principal, tapa, panel posterior y panel frontal. La captura de referencia muestra ElectrónicaAtrás y ElectrónicaTapa; la extensión de los ajustes al conjunto completo corresponde a la instrucción expresa del responsable.

![Configuración aportada del laminado](../../media/fabricacion/configuracion_panel_posterior_tapa.png)

## Parámetros comunes a todo el conjunto

| Campo de la captura | Valor mostrado |
| --- | --- |
| Perfil de impresión | `0.20mm SPEED (modificado)` |
| Filamento seleccionado | `Generic PLA` |
| Perfil de impresora | `Original Prusa i3 MK3S & MK3S+` |
| Soportes | `En todos los sitios` |
| Relleno | `30%` |
| Casilla «Balsa» | Desmarcada |
| Escala de las piezas | X=100%, Y=100%, Z=100% |

## Piezas a las que se aplica

| Pieza | Modelo CAD | Configuración |
| --- | --- | --- |
| Cuerpo principal | `cuerpo_principal.stp` | Configuración común de la tabla anterior |
| Tapa | `tapa_superior.stp` | Configuración común de la tabla anterior |
| Panel posterior | `panel_posterior.stp` | Configuración común de la tabla anterior |
| Panel frontal | `panel_frontal.stp` | Configuración común de la tabla anterior |


El nombre del perfil indica una configuración nominal de **0,20 mm**, pero aparece como **modificado**. Sin el proyecto del laminador o los ajustes detallados no se confirma que todas las capas, incluida la primera, tengan esa altura ni cuáles son las modificaciones.

El perfil de impresora agrupa MK3S y MK3S+; la captura no distingue cuál fue la máquina física usada. El filamento aparece como PLA genérico y no identifica su fabricante, lote o color real.

## Alcance de la captura y disposición de las piezas

La captura conserva la traslación X=0, Y=0, Z=0 mm y la rotación X=0°, Y=0°, Z=0° de la selección visible. Esos valores de disposición no se imponen como orientación de impresión a las otras piezas.

El tamaño 173,96 × 110,1 × 3 mm pertenece a la **selección de las dos piezas**, no a la caja ensamblada ni a una sola pieza. La rotación mostrada es una transformación de la selección; no basta para reconstruir la orientación original de cada objeto. Las medidas CAD se conservan en la [ficha de fabricación](ficha_fabricacion.md).

## Datos aún no visibles

- Nombre y versión exactos del laminador.
- Modificaciones del perfil SPEED, primera capa y orientación individual.
- Diámetro de boquilla, temperaturas, velocidades y número de perímetros.
- Patrón de relleno y parámetros de soporte.
- Tiempo, consumo de material y archivo de proyecto o G-code de la sesión.

La configuración común se documenta para las cuatro piezas siguiendo la instrucción del responsable. Las fotos del prototipo terminado y el proyecto del laminador o G-code, si se conservan, permiten completar los detalles de fabricación que no aparecen en la captura.
