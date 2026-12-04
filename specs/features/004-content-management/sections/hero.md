# Portada principal (`hero`)

- Editables: antetítulo, título, población, descripción, textos de las dos acciones, imagen y texto alternativo.
- Protegidos: composición, estilos, jerarquía `h1`, dimensiones responsive y destinos de ambas acciones.
- Destinos oficiales: el botón principal siempre dirige a `#edicion-vigente` y el secundario a `#olimpiadas`; no se muestran como campos administrativos y la API descarta cualquier valor recibido para esas propiedades.
- Imagen: JPEG, PNG o WebP validada y vinculada a la revisión.
- Flujo: borrador, copia editorial responsive según el ancho real del navegador y publicación confirmada.
- Acciones administrativas: «Editar textos» abre antetítulo, título, población y descripción; «Editar nombres de botones» abre solamente las dos etiquetas; «Editar imagen» abre el texto alternativo y el reemplazo del archivo. Todas guardan un único borrador de portada.
- En la copia editorial móvil, los controles opcionales se anclan a los bloques de la portada: «Editar textos» inmediatamente antes del bloque de encabezado y descripción; «Editar nombres de botones» inmediatamente encima de las dos acciones; «Editar imagen» inmediatamente encima de la imagen. Su posición no depende de textos literales ni de la longitud del contenido.
- Cada acción aparece una sola vez, sin desbordamiento horizontal, y conserva el mismo diálogo, permisos y guardado. En escritorio permanece la distribución editorial vigente; la vista pública no recibe controles ni cambia su marcado y comportamiento por defecto.
- Respaldo: contenido e imagen locales cuando la API no responde.
- La vista pública sitúa después de la portada un bloque fijo de accesos por tarea, seguido de Información; no agrega campos ni cambia los destinos editoriales del hero.
