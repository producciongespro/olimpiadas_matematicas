# Coordinaciones regionales (`regional-coordinations`)

## Campos editables

- Antetítulo, título y descripción de apertura.
- Título y descripción del resumen territorial.
- Título del directorio y etiqueta del buscador.
- Regiones: nombre regional y lista de contactos.
- Contactos: clave técnica estable, nombre público, lista de correos institucionales y fotografía opcional.

## Colecciones dinámicas

- Regiones, contactos y correos permiten agregar y eliminar.
- Las regiones y contactos permiten reordenarse; el orden del borrador determina el orden publicado.
- Cada contacto permite cargar, reemplazar o retirar su fotografía. La relación se conserva al reordenar o editar el nombre gracias a su clave estable.
- Una región puede publicarse sin contactos y un contacto sin correo; ambos casos muestran estados explícitos.
- No existe un máximo funcional fijo; la API limita únicamente el tamaño total del payload.

## Validaciones

- Región y nombre de contacto son obligatorios cuando el elemento existe.
- Los correos no vacíos deben tener formato válido y se normalizan en minúsculas.
- No se admite HTML, URLs arbitrarias ni datos estudiantiles.
- Las fotografías admiten JPEG, PNG o WebP de hasta 8 MB, se validan como imágenes reales y se almacenan como medios versionados con UUID.
- Una fotografía nueva crea un UUID nuevo. Retirarla elimina la relación del borrador, sin alterar la publicación vigente hasta publicar.
- Los datos iniciales continúan como respaldo local; no se insertan automáticamente en tablas del dominio de inscripción.

## Presentación pública protegida

- Ancla `#coordinaciones-regionales`, buscador persistente, contador, iconos, estructura semántica y comportamiento responsive.
- Proporción y espacio reservado del retrato, silueta de respaldo y alternativa accesible no editable.
- El directorio presenta una tarjeta por contacto dentro de un carrusel manual, sin avance automático: una tarjeta con indicio de continuidad en móvil, dos en tableta y tres en escritorio.
- El carrusel admite desplazamiento táctil, rueda o trackpad, flechas anterior/siguiente y navegación por teclado nativa; los controles tienen nombre accesible, foco visible y estado deshabilitado en los límites.
- Después de avanzar, la flecha anterior vuelve a la tarjeta anterior y actualiza el indicador. El desplazamiento se calcula respecto al área visible del carrusel, incluso si el bloque está centrado o tiene márgenes.
- El movimiento es breve y funcional, y se elimina cuando el sistema solicita `prefers-reduced-motion`.

## Flujo y aceptación

- Borrador, previsualización responsive y publicación confirmada.
- La búsqueda pública filtra la revisión publicada por región, persona o correo.
- Al cambiar la búsqueda, el carrusel vuelve al primer resultado y actualiza el total de asesorías y regiones coincidentes.
- Cada asesor muestra su fotografía publicada o una silueta neutra cuando no dispone de ella.
- El selector de archivos indica los formatos admitidos, el límite de 8 MB y el tamaño recomendado de 500 × 700 píxeles (ancho × alto, formato vertical 5:7). Recomienda centrar el rostro y dejar un margen alrededor.
- La previsualización administrativa refleja inmediatamente una selección o retiro, pero la vista pública solo cambia después de publicar.
- Los medios exclusivos del borrador se consultan mediante una ruta administrativa autenticada y `private, no-store`; no quedan disponibles desde la ruta pública de medios.
- Una lista vacía muestra un estado explícito y no rompe la sección.

- Acciones administrativas: textos y directorio de regiones, personas y fotografías se editan desde accesos separados y guardan un único borrador de la sección.
- En la previsualización editorial móvil, «Editar textos» aparece inmediatamente antes del encabezado principal de la sección y «Editar regiones y personas» inmediatamente antes del encabezado del directorio. Son puntos ligados a los bloques del componente, independientes de los textos editoriales y visibles una sola vez, incluso si la búsqueda no devuelve contactos o la colección está vacía.
- Las acciones no alteran la búsqueda, el carrusel, los diálogos ni los permisos y no producen desplazamiento horizontal. Escritorio y vista pública conservan su presentación.
