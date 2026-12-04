# Calendario (`calendar`)

- Editables: encabezado, avisos, nota final, texto del botón del manual, archivo PDF anual y actividades.
- Cada actividad contiene fecha visible, fecha ISO inicial, fecha ISO final opcional, título, descripción y destaque.
- Colección dinámica: agregar, editar, eliminar y reordenar sin máximo funcional fijo; se protege el tamaño total del payload.
- Puede publicarse vacío y debe mostrar un estado público explícito.
- El manual acepta únicamente un PDF real de hasta 16 MB. Cargar uno nuevo crea un UUID y conserva el archivo vigente cuando no se selecciona reemplazo.
- El PDF exclusivo del borrador solo se abre mediante la ruta administrativa autenticada y `private, no-store`; no queda disponible en la ruta pública antes de publicar.
- Al publicar, la vista pública ofrece acciones separadas para abrir y descargar el PDF. Si todavía no existe un archivo administrado, conserva el manual institucional incluido en el código como respaldo.
- Protegidos: destino y metadatos del manual, diseño de cronología, iconos, numeración y ancla `#calendario`.

- Acciones administrativas: textos, nombre del enlace al manual, actividades y manual PDF se editan desde accesos separados y guardan un único borrador de la sección.
- En la previsualización editorial móvil, el componente del Calendario ofrece puntos de renderizado opcionales ligados a sus bloques: «Editar textos» inmediatamente antes del encabezado de la edición, «Editar actividades» al inicio del listado, «Editar nombre del enlace» encima del enlace del manual y «Editar manual» junto a «Descargar PDF» en el bloque del archivo. El control de actividades puede ocupar la línea anterior a la primera fecha y «Editar manual» se coloca inmediatamente encima de «Descargar PDF» cuando no caben lado a lado. Los puntos no dependen del año, fecha ni texto publicados.
- Cada acción aparece una sola vez y los controles no producen desplazamiento horizontal. En escritorio se mantiene la distribución editorial vigente; la vista pública no recibe controles ni cambia su presentación.
