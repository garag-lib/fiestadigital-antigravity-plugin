# FiestaDigital para Antigravity

Gestiona los contenidos editoriales y la portada de tus sitios [FiestaDigital](https://fiestadigital.es/) directamente desde Antigravity a través del servidor MCP oficial (`7.0.0`).

## Capacidades

- **Descubrimiento y contexto**: consultar sitios autorizados (`listar_sitios`), ediciones activas, permisos, festividades, idiomas configurados (`consultar_contexto`) y guías editoriales por módulo (`guia_editorial`).
- **Superficie consolidada (22 herramientas)**: cada módulo editorial (`gastronomia`, `compras`, `agenda`, `patrocinios`) agrupa sus operaciones en `*_consultar`, `*_guardar` (individual o lote de hasta 50 entradas / 96 KiB; Patrocinios solo individual), `*_eliminar` y `*_publicar` (individual o lote de hasta 50).
- **Importación desde fotos o PDFs**: establecimientos, categorías, artículos de carta, grupos de menús, menús con secciones y modalidades de precio, comercios, productos y actividades de agenda (incluidos mercados, visitas guiadas, talleres, cine, atracciones, exposiciones y conferencias).
- **Tipos de establecimiento**. En Gastronomía puedes distinguir casetas, bares o restaurantes con el campo opcional `establishmentType`. Usa el nombre en el idioma principal y añade las traducciones en `translations`. La zona se guarda por separado en `area`.
- **Portada localizada**. Con `portada_consultar` y `portada_guardar` puedes gestionar textos por idioma, bloques con botones y enlaces a selecciones de cartas, menús, establecimientos, productos, comercios y agenda. Para publicar los cambios necesitas permisos de portada y debes recompilar y publicar desde el panel.

### Enlaces por tipo de establecimiento

Puedes filtrar Cartas (`cartas`), Menús (`menus`) y Establecimientos (`listado`) por tipo, por zona o por ambos. Usa el nombre del tipo en el idioma principal también para los enlaces en otros idiomas.

Por ejemplo, para mostrar las casetas de todas las zonas, añade este elemento a `data.selectionLinks` de `portada_guardar`.

```json
{
  "target": "listado",
  "title": "Casetas",
  "slug": "casetas",
  "establishmentType": "Caseta"
}
```

Para limitar la selección a una zona, añade `areaFilter` con su nombre. En Cartas, incluye también `"filterPanels": [{}]` si solo filtras por tipo o zona.

**Antes de guardar**, consulta `portada_consultar` y conserva la revisión y los enlaces existentes que quieras mantener. `selectionLinks` sustituye la lista completa.
- **Publicación segura**: las altas quedan en borrador y editar una ficha publicada la devuelve a borrador; la publicación requiere orden explícita (banners y promociones exigen pago confirmado desde el panel de FiestaDigital).

## Requisitos

- Cuenta de FiestaDigital con permisos sobre el sitio y la edición deseados.
- Autenticación mediante OAuth al conectar con `https://fiestadigital.es/mcp`.

## Enlaces

- Web: https://fiestadigital.es/
- Soporte: https://fiestadigital.es/contacto
- Términos legales y privacidad: https://fiestadigital.es/terminos-legales
