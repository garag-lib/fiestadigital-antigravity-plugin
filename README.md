# FiestaDigital para Antigravity

Gestiona los contenidos editoriales y la portada de tus sitios [FiestaDigital](https://fiestadigital.es/) directamente desde Antigravity a través del servidor MCP oficial (`7.0.0`).

## Capacidades

- **Descubrimiento y contexto**: consultar sitios autorizados (`listar_sitios`), ediciones activas, permisos, festividades, idiomas configurados (`consultar_contexto`) y guías editoriales por módulo (`guia_editorial`).
- **Superficie consolidada (22 herramientas)**: cada módulo editorial (`gastronomia`, `compras`, `agenda`, `patrocinios`) agrupa sus operaciones en `*_consultar`, `*_guardar` (individual o lote de hasta 50 entradas / 96 KiB; Patrocinios solo individual), `*_eliminar` y `*_publicar` (individual o lote de hasta 50).
- **Importación desde fotos o PDFs**: establecimientos, categorías, artículos de carta, grupos de menús, menús con secciones y modalidades de precio, comercios, productos y actividades de agenda (incluidos mercados, visitas guiadas, talleres, cine, atracciones, exposiciones y conferencias).
- **Portada localizada**: consultar y editar textos por idioma, bloques con botones y enlaces a selecciones filtradas de cartas, menús, productos, comercios y agenda (`portada_consultar`, `portada_guardar`; requiere permisos de portada y recompilar/publicar desde el panel).
- **Publicación segura**: las altas quedan en borrador y editar una ficha publicada la devuelve a borrador; la publicación requiere orden explícita (banners y promociones exigen pago confirmado desde el panel de FiestaDigital).

## Requisitos

- Cuenta de FiestaDigital con permisos sobre el sitio y la edición deseados.
- Autenticación mediante OAuth al conectar con `https://fiestadigital.es/mcp`.

## Enlaces

- Web: https://fiestadigital.es/
- Soporte: https://fiestadigital.es/contacto
- Términos legales y privacidad: https://fiestadigital.es/terminos-legales
