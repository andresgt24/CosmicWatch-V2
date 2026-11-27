# Carcasa: diseño CAD propio e impresión 3D

## Diseño documentado

La caja fue diseñada por el responsable del proyecto y fabricada por impresión 3D. Se incorporaron los STEP del cuerpo principal, la tapa y los paneles frontal y posterior, junto con el plano de la pieza principal. El cartucho del plano identifica a **Andrés S. Gavilánez** en el campo «Drawn by»; esa atribución se registra con su fuente.

Las [fotografías reales del montaje](../../media/fotos/README.md) muestran la caja fabricada y su integración. Los archivos mecánicos MunRa recibidos se conservan por separado en `../munra/`.

La pieza principal presenta una base y dos paredes laterales con uniones de contorno dentado. Las otras piezas completan la carcasa mediante la tapa y los paneles de cierre. Las aberturas de los paneles se conservan en los modelos; no se les asigna un conector específico sin el montaje o una indicación del autor.

## Medidas y archivos

| Campo | Dato |
| --- | --- |
| Autor que figura en el plano | Andrés S. Gavilánez |
| Sistema exportador indicado por los STEP | Autodesk Inventor 2025 |
| Modelos de intercambio | Cuatro archivos en [CAD](../cad/README.md), un sólido válido por archivo |
| Plano principal | [PDF original](planos/plano_cuerpo_principal.pdf) |
| Dimensiones nominales del cuerpo | 110 × 90 × 50 mm, según el plano |
| Espesor acotado de pared | 2,5 mm, según la sección del plano |
| Extensión máxima del cuerpo STEP | X=111, Y=50, Z=90 mm; incluye toda la geometría del modelo |
| Tapa STEP | 110 × 90 mm; espesor máximo de 3 mm |
| Paneles frontal y posterior STEP | 110 × 50 mm; espesor máximo de 2,5 mm |
| STL disponibles | [Derivados de los STEP](../stl/README.md), exportados para esta entrega |
| STL usados en la fabricación original | No aportados como tales |
| Modelo nativo paramétrico | No aportado; los STEP permiten intercambio de geometría |
| Revisión local del diseño | Por registrar por el autor |
| Perfil de impresora visible | Original Prusa i3 MK3S & MK3S+; la captura no distingue la máquina física |
| Filamento seleccionado en la captura | Generic PLA, configuración común para las cuatro piezas |
| Laminador y versión | Versión no visible; captura de configuración incorporada |
| Perfil y relleno visibles | 0.20mm SPEED (modificado); relleno 30%; altura efectiva y parámetros restantes por completar |
| Soportes visibles | En todos los sitios; posprocesado no documentado |
| Detalles de cierre y montaje | Geometría disponible; procedimiento físico por describir |
| Fecha de fabricación | Por completar fecha real |
| Fotografías | Dos vistas reales del montaje incorporadas en [fotos](../../media/fotos/README.md) |

La discrepancia entre la cota nominal de 110 mm y la envolvente de 111 mm del STEP se registra sin corregirla ni escalar el modelo. El plano tiene escala general 1:2 y sección B-B 1:1; las cotas, no el tamaño de la imagen en pantalla, son la referencia dimensional.

## Configuración común de impresión

Por indicación del responsable, el **cuerpo principal, la tapa y los paneles frontal y posterior** comparten los mismos ajustes: perfil `0.20mm SPEED (modificado)`, filamento `Generic PLA`, perfil de impresora `Original Prusa i3 MK3S & MK3S+`, relleno del 30%, soportes «En todos los sitios», casilla «Balsa» desactivada y escala 100% en X, Y y Z.

La [captura de referencia](parametros_impresion.md) muestra dos piezas; el alcance a las cuatro se establece mediante la instrucción del responsable. Quedan por documentar la orientación individual, temperaturas y configuración detallada del perfil modificado. El tamaño agrupado de la captura no sustituye las dimensiones de cada modelo CAD.

## Procedencia y verificación

Los cinco archivos recibidos se conservaron sin cambios de contenido bajo nombres normalizados. Sus hashes y la correspondencia de nombres figuran en `verificacion/archivos_originales.csv`. Se comprobó la lectura de cada STEP, su validez y la existencia de un sólido por pieza. La captura documenta los ajustes visibles de referencia y el responsable indica aplicarlos a las cuatro piezas. Quedan por registrar los ajustes no visibles y las pruebas de encaje o control de entrada de luz.
