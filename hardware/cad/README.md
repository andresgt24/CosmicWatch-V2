# CAD de la caja del CosmicWatch v2

Se incorporan los cuatro STEP entregados por el responsable. Se conservaron sus bytes y coordenadas; los nombres se normalizaron para facilitar los enlaces.

| Pieza | Archivo original | Archivo en este repositorio |
| --- | --- | --- |
| Cuerpo principal | Electrónica.stp | [cuerpo_principal.stp](cuerpo_principal.stp) |
| Tapa | ElectrónicaTapa.stp | [tapa_superior.stp](tapa_superior.stp) |
| Panel posterior | ElectrónicaAtrás.stp | [panel_posterior.stp](panel_posterior.stp) |
| Panel frontal | ElectrónicaFrente.stp | [panel_frontal.stp](panel_frontal.stp) |

Cada archivo contiene un sólido válido. Las cabeceras STEP identifican Autodesk Inventor 2025 como sistema exportador. Estos archivos son modelos de intercambio; no incluyen el historial paramétrico original de Inventor.

El [plano del cuerpo](../caja/planos/plano_cuerpo_principal.pdf), las [vistas](../caja/README.md) y la [ficha de fabricación](../caja/ficha_fabricacion.md) complementan los modelos. Los STL de `../stl/` se generaron a partir de estos STEP durante la actualización documental, no se identifican como los archivos originalmente usados para imprimir.

La trazabilidad de nombres y hashes se encuentra en `../caja/verificacion/archivos_originales.csv`. No se realizó una modificación del diseño ni una comprobación del ensamble físico.
