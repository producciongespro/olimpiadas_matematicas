# Sección editorial: Contacto

## Objetivo

Permitir que el equipo autorizado mantenga la información institucional de contacto y los recursos relacionados sin habilitar HTML libre ni modificar la composición, los estilos o el ancla `#contacto`.

## Campos editables

- antetítulo;
- título;
- texto introductorio;
- nombre de la persona o unidad de contacto;
- cargo o descripción funcional;
- teléfonos como colección ordenada;
- correos institucionales como colección ordenada;
- recursos adicionales como colección ordenada con título, descripción y destino, excepto el recurso institucional `calificame`, que se conserva en el contenido sin controles de edición en la administración.

## Campos protegidos

- ancla `#contacto`;
- jerarquía de encabezados y composición visual;
- iconografía y estilos;
- etiqueta y estructura de créditos del sitio original;
- protocolo `mailto:` o `tel:` generado a partir de valores validados.

## Validaciones

- antetítulo, título, texto introductorio, nombre o unidad y descripción funcional son obligatorios;
- los teléfonos se normalizan para el enlace `tel:` y conservan una representación visible legible;
- los correos no vacíos deben ser válidos y se normalizan en minúsculas;
- los destinos de recursos aceptan únicamente rutas internas o HTTP(S);
- título y destino son obligatorios para cada recurso;
- no se admite HTML, JavaScript, URLs con credenciales ni esquemas distintos de los permitidos;
- el payload completo conserva los límites generales del gestor editorial.

## Estados y comportamiento

- la sección tiene borrador, publicación vigente e historial independiente;
- guardar un borrador no modifica la información pública;
- publicar sustituye la revisión completa dentro de una transacción;
- la vista pública conserva el contenido local confirmado como respaldo cuando la API no responde;
- las colecciones vacías muestran un estado explícito y no rompen la composición;
- la copia editorial reutiliza el componente público y responde al ancho real del navegador.
- el recurso con clave `calificame` se conserva como fuente del destino del botón en el encabezado y no aparece en «Otros recursos»; los demás recursos mantienen su presentación textual;
- al agregar un recurso desde administración se inserta inmediatamente después del canal de OLCOMEP en YouTube;

## Criterios de aceptación

- la administración permite editar los campos y reordenar, agregar o eliminar teléfonos, correos y recursos ordinarios; no presenta controles para modificar o eliminar `calificame`;
- los valores inválidos se rechazan con mensajes asociados al campo;
- los enlaces telefónicos, de correo y de recursos se generan únicamente después de validar y normalizar sus valores;
- guardar y publicar son acciones claramente diferenciadas;
- la vista pública y la vista previa reutilizan el mismo componente;
- al agregar y publicar recursos, estos aparecen debajo del canal de YouTube y el botón «¡Califícame!» permanece en el encabezado;
- las rutas administrativas conservan JWT, roles y auditoría;
- las pruebas de API cubren validación, borrador, publicación y colecciones vacías;
- los builds de ambas SPA y las pruebas de API finalizan correctamente.

## Fuera de alcance

- formularios públicos de contacto;
- envío de correo desde la API;
- edición de créditos, identidad visual o estructura del footer;
- almacenamiento de mensajes o datos personales de visitantes.
# Relación con Footer y créditos

Los créditos históricos ya no forman parte de Contacto; se publican y previsualizan desde la sección editorial independiente `site-footer`.

- Acciones administrativas: textos y datos de contacto se editan desde accesos separados y guardan un único borrador de la sección.
- En la copia editorial móvil, «Editar textos» aparece inmediatamente antes del título principal y «Editar datos de contacto» después del nombre y cargo, justo antes de la lista de teléfonos y correos. El segundo acceso permanece sobre el primer correo cuando no hay teléfonos y sobre el estado vacío si faltan ambos. Los puntos están ligados a esos bloques, no a las cadenas visibles, y cada acción aparece una sola vez.
- Los controles conservan sus diálogos, permisos y guardado. «Otros recursos», escritorio y la vista pública mantienen su presentación y comportamiento; no hay desplazamiento horizontal causado por los controles.
