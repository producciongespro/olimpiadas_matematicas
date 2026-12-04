# Estado del proyecto — OLCOMEP

## 1. Propósito de este documento

Este archivo permite retomar la reingeniería de OLCOMEP desde otra computadora o una nueva conversación sin depender del historial de chats. Debe actualizarse después de cambios relevantes en arquitectura, configuración, funcionalidades, verificaciones, despliegue o prioridades.

Última actualización: **04-12-2026**.

## Cierre de la iteración del 04-12-2026 — Botones del admin móvil

- La iteración ubica los botones de edición junto a sus bloques en Portada principal, Calendario, Preguntas frecuentes, Acerca de nosotros, Colaboradores y patrocinadores, Coordinaciones regionales, Edición vigente, Recursos y cuadernillos y Contacto. Los controles se inyectan en la vista previa administrativa; no se cambian los contratos de API ni los permisos, diálogos y guardado.
- En la revisión guiada se confirmó la ubicación final de los controles de Calendario (incluido «Editar manual» junto a «Descargar PDF»), Preguntas frecuentes, Acerca de nosotros, Colaboradores y patrocinadores (botón de instituciones y logotipos), Coordinaciones regionales, Edición vigente, Recursos y cuadernillos y Contacto (datos justo antes del primer teléfono). La Portada principal también mostró la actualización en la vista local.
- Verificación de cierre: los builds de admin-web y public-web finalizaron con 1 757 y 1 616 módulos, respectivamente, y `git diff --check` no reportó errores. No se hizo una nueva pasada exhaustiva por los estados vacíos, los anchos extremos y escritorio. Sin publicación de contenido ni despliegue.

## Actualización del 04-12-2026 — Controles de Contacto en admin móvil

- Allan validó visualmente la ubicación del acceso PDF de Recursos y cuadernillos.
- Tras la corrección visual aprobada por Allan, en la copia editorial móvil de Contacto «Editar textos» queda antes del título principal y «Editar datos de contacto» después del nombre y cargo, antes de la lista de teléfonos y correos o del estado vacío. Los puntos siguen la estructura del componente, aparecen una sola vez y permanecen disponibles sin teléfonos ni otros medios. Se conservan «Otros recursos», diálogos, permisos, guardado, escritorio y vista pública.
- Se actualizaron la especificación individual, criterios y tareas. Tras la corrección, `npm run build --workspace=@olcomep/admin-web` volvió a finalizar con 1 757 módulos. Queda pendiente confirmar visualmente la nueva posición del control de datos, incluido el estado sin teléfonos y un ancho angosto.

## Actualización del 04-12-2026 — Acceso PDF de Recursos y cuadernillos en admin móvil

- Allan validó visualmente los cuatro accesos de Edición vigente en móvil.
- El acceso existente «Editar cuadernillos PDF» se muestra en la copia editorial móvil inmediatamente antes del título de la colección PDF vigente, ligado a ese bloque y sin depender del año o de sus archivos. Si no existe edición PDF, permanece antes del estado vacío. Solo una copia es visible por ancho; mantiene el mismo diálogo. «Editar textos», interactivos, escritorio y vista pública conservan sus posiciones.
- Se actualizaron la especificación individual, criterios y tareas. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos. Queda pendiente la inspección visual móvil de este acceso, incluida una edición ausente y el ancho angosto.

## Actualización del 04-12-2026 — Controles de Edición vigente en admin móvil

- Allan confirmó visualmente la ubicación corregida de los dos controles de Coordinaciones regionales.
- La copia editorial móvil de Edición vigente ancla «Editar textos» antes del encabezado principal, «Editar nombres de enlaces» antes del encabezado de inscripción, «Editar documentos» al inicio de la colección de documentos y «Editar archivos e imagen» antes de la descarga XLSX. Los cuatro accesos siguen bloques estructurales, aparecen una sola vez y permanecen visibles sin documentos o plantilla.
- Se conservan acciones, diálogos, permisos y guardado, así como escritorio y vista pública. Se actualizaron la especificación individual, criterios y tareas. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos. Falta la validación visual móvil de Allan, especialmente con documentos o plantilla ausentes y en ancho angosto.

## Actualización del 04-12-2026 — Controles de Coordinaciones regionales en admin móvil

- Allan validó la ubicación del único control «Editar instituciones y logotipos» de Colaboradores y patrocinadores.
- Tras la prueba visual de Allan, la copia editorial móvil de Coordinaciones regionales coloca «Editar textos» inmediatamente antes del encabezado principal y «Editar regiones y personas» inmediatamente antes del encabezado del directorio. Los puntos opcionales pertenecen a los bloques del componente y no dependen de cadenas literales; cada acción aparece una sola vez y permanece accesible con búsqueda o colección vacía.
- El cambio conserva búsqueda, carrusel, diálogos, permisos y guardado, así como las acciones de escritorio y el marcado público. Se actualizaron especificación, criterios y tareas. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos. Queda pendiente la inspección visual móvil con sesión MEP.

## Actualización del 04-12-2026 — Controles de Colaboradores y patrocinadores en admin móvil

- La copia editorial móvil coloca «Editar textos» antes del encabezado y el único «Editar instituciones y logotipos» entre el título de instituciones y la primera lista de logotipos. El acceso compartido permanece disponible aunque no haya logotipos o las listas estén vacías; conserva el diálogo de colaboradores y patrocinadores, permisos y guardado.
- El cambio se limita a la previsualización administrativa móvil. Escritorio conserva sus acciones actuales y la vista pública no recibe controles. Se actualizaron la especificación individual, criterios y tareas. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos; la inspección visual móvil y escritorio sigue pendiente de sesión MEP autorizada.

## Actualización del 04-12-2026 — Controles de Acerca de nosotros en admin móvil

- La copia editorial móvil ancla «Editar títulos y párrafos» inmediatamente antes del bloque de introducción y «Editar hitos de la historia» al inicio de la cronología, incluso sin hitos. Cada acción aparece una sola vez y sigue su bloque aunque cambie el texto editorial. Se actualizaron la especificación individual, los criterios y las tareas.
- Se conservaron las acciones de escritorio, los diálogos, permisos y guardado; la vista pública mantiene su estructura sin controles. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos y `git diff --check` no encontró errores. Queda pendiente la inspección visual móvil y escritorio con una sesión administrativa MEP autorizada, incluido el ajuste en ancho angosto y la cronología vacía; no se publicó ni desplegó.

## Actualización del 04-12-2026 — Controles de Preguntas frecuentes en admin móvil

- Se especificó la ubicación de «Editar títulos» sobre el encabezado y «Editar preguntas» antes de la colección, incluido su estado vacío. La implementación conserva las acciones y el borrador existentes, la distribución de escritorio, el marcado público y los acordeones.
- `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos y `git diff --check` no encontró errores. La inspección visual móvil y escritorio queda pendiente de una sesión MEP autorizada; no se publicó ni desplegó.

## Actualización del 04-12-2026 — Controles de Portada principal en admin móvil

- La copia editorial móvil de Portada principal ancla «Editar textos» antes del bloque de encabezado y descripción, «Editar nombres de botones» antes de las dos acciones y «Editar imagen» antes de la imagen. Los puntos opcionales del componente compartido siguen la estructura de esos bloques; las acciones existentes conservan diálogo, permisos y guardado. En escritorio siguen las acciones superpuestas y la vista pública usa el marcado por defecto.
- Se actualizaron la especificación individual, criterios y tareas. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 757 módulos y `git diff --check` no encontró errores. La inspección visual móvil y escritorio, incluida la ausencia de desbordamiento horizontal y la unicidad visible de cada control, requiere una sesión administrativa MEP autorizada; no se publicaron datos ni se desplegó.

## Actualización del 04-12-2026 — Piloto local de controles del Calendario móvil

- La copia editorial administrativa del Calendario ubica «Editar textos» antes del encabezado, «Editar actividades» al inicio del cronograma y «Editar nombre del enlace» encima del enlace del manual en móvil. Los puntos de renderizado se vinculan a los bloques del componente compartido y admiten contenido editorial variable y calendario vacío. Cada acción se muestra una vez; «Editar manual», diálogos, permisos y contratos de API siguen vigentes.
- El cambio de controles se limita a la copia administrativa móvil. En escritorio se conservan las acciones superpuestas; la vista pública no recibe controles. La entrada local del admin cargó, pero la revisión visual interna móvil y escritorio requiere una sesión MEP autorizada. No se modificaron datos ni se desplegó.
- La persona usuaria validó en móvil la ubicación de «Editar textos», «Editar actividades» y «Editar nombre del enlace». Se ajustó únicamente «Editar manual» para presentarlo junto a «Descargar PDF» dentro del bloque del archivo, con salto inmediato a la línea anterior si el ancho no permite ambos. Permanece pendiente la validación visual de este cuarto control en móvil y de la conservación de escritorio con sesión MEP.

## Actualización del 24-11-2026 — Rutas del entorno institucional `_test`

- Se recibieron las rutas de vista pública `/app/`, administración `/admin/` y API `/webservices/` bajo `https://recursos.mep.go.cr/_test/olimpiadas-matematicas-primaria-cr/`. Los archivos privados `.env.production` de ambas SPA y la API contienen esas bases; `.env.development` permanece separado. Vite usa bases por modo, React Router respeta la subruta pública, MSAL retorna a `/admin/` y la vista pública resuelve medios heredados bajo `/app/`.
- La documentación de despliegue y OpenAPI incluyen el servidor `_test`. La infraestructura institucional aún debe servir los artefactos en esos directorios, establecer credenciales privadas y persistencia de `writable/uploads`, y registrar la URI de retorno exacta en Entra. No se ha desplegado.
- Se confirmó HTTPS para las tres rutas. `php apps/api/spark docs:sync` regeneró la copia OpenAPI; `composer --working-dir=apps/api verify` pasó con 66 pruebas y 279 aserciones. Los builds públicos (1 616 módulos) y administrativos (1 757 módulos) pasaron; los HTML generados apuntan a sus subrutas y ambos bundles contienen la API HTTPS sin `localhost:3600`. Los `.env` privados permanecen ignorados por Git y `git diff --check` no encontró errores.
- Antes del commit se corrigió el estado vacío de «Otros recursos» cuando `calificame` es el único elemento de Contacto; los builds público (1 616 módulos) y administrativo (1 757 módulos) volvieron a pasar. La revisión visual móvil y escritorio del botón y del Footer y la comprobación de las rutas en el servidor institucional continúan pendientes.

## Actualización del 24-11-2026 — Botón de calificación

- El recurso `calificame` de Contacto presenta el botón visual «¡Califícame!» adaptado del proyecto de Artes Industriales, en lugar del título, descripción e icono de enlace. Conserva el destino editorial vigente `id_app=15`, la apertura en pestaña nueva y un nombre accesible. Se actualizaron la especificación individual, criterios y tareas; los builds de vista pública (1 615 módulos) y administración (1 755 módulos) terminaron correctamente. Queda pendiente inspección visual móvil y escritorio.
- El editor de Contacto ya no muestra los campos ni la acción de eliminación del recurso `calificame`; permanece en el contenido al editar y guardar los demás recursos.
- Los recursos nuevos de Contacto se insertan debajo del canal de OLCOMEP en YouTube; la vista pública y la vista previa sitúan «¡Califícame!» después de todos los recursos ordinarios, incluso con publicaciones anteriores.
- El Footer compartido presenta identidad, enlaces y créditos en una sola franja horizontal en escritorio, sin el divisor superior de créditos; en móvil se apila según el espacio disponible.
- Los créditos del Footer ahora usan columnas independientes en escritorio: «Diseño gráfico» se acerca a «Asesoría curricular» sin depender de la altura de GESPRO; en móvil se mantiene el orden editorial.
- El botón «¡Califícame!» pasó de «Otros recursos» al final de la navegación del encabezado, después de Contacto. Usa el destino publicado del recurso `calificame` y aparece también en el menú móvil y en la copia administrativa.
- El Footer omite el rótulo visible «Créditos» y alinea los grupos de créditos con la parte superior de los enlaces institucionales; conserva el nombre accesible del grupo.
- El Footer de escritorio ubica los créditos en la columna central y «Sitio oficial del MEP», «Conozca GESPRO» y «Volver al inicio» al extremo derecho.
- El Footer queda de solo lectura: la administración muestra la publicación vigente sin controles editoriales, el catálogo de secciones editables lo omite y la API rechaza guardar o publicar `site-footer` con 422. Se conserva la última publicación sin migrar datos.
- `php apps/api/spark docs:sync` regeneró OpenAPI en ambiente de pruebas; `composer --working-dir=apps/api verify` confirmó 66 pruebas, 279 aserciones y correspondencia exacta entre OpenAPI y `/api/v1`. Los builds de administración (1 756 módulos) y vista pública (1 616 módulos) finalizaron correctamente; `git diff --check` no detectó errores.
- El Footer de escritorio amplio distribuye identidad, dos columnas independientes de créditos y enlaces en cuatro columnas; en anchos intermedios usa dos y en móvil una para evitar desbordamientos.
- Los builds de vista pública (1 616 módulos) y administración (1 756 módulos) terminaron correctamente después del ajuste a cuatro columnas; `git diff --check` no encontró errores. Queda pendiente inspección visual de esta disposición en escritorio y móvil.
- El Footer público espera su publicación desde la API antes de mostrarse; durante la carga o un fallo inicial informa el estado y ya no muestra textos locales desactualizados que luego cambian en pantalla. La publicación ya reside en MySQL, por lo que no se requiere una migración ni volver a sembrar la base.
- `npm run build --workspace=@olcomep/public-web` finalizó con 1 616 módulos después del cambio de carga; `git diff --check` no detectó errores. Sigue pendiente comprobar el refresco visual en navegador con la API activa.

## Actualización del 23-11-2026 — Administración, identidad institucional y contenido editorial

- Los dos accesos contextuales para editar cuadernillos PDF e interactivos adoptan la presentación de las demás acciones editoriales: botón redondeado blanco, borde lateral amarillo, ícono de documento para PDF e ícono de internet para interactivos. Se actualizaron la especificación individual y los criterios de aceptación. Los builds de administración (1 754 módulos) y vista pública (1 614 módulos) terminaron correctamente.
- «Recursos y cuadernillos» tiene ahora dos accesos contextuales: «Editar cuadernillos PDF» junto a la colección vigente y «Editar cuadernillos interactivos» junto a su título y selector. Cada formulario muestra solo las ediciones de su tipo. Las actividades interactivas se agregan con enlace e ícono opcional individual; el campo recomienda 256 × 256 píxeles y la API valida nuevas imágenes JPEG, PNG o WebP de 64 a 512 píxeles por lado y hasta 1 MB, conservando las imágenes heredadas. Se actualizaron la especificación individual, criterios, tareas, OpenAPI canónico y copia generada. `composer --working-dir=apps/api verify` confirmó 66 pruebas, 276 aserciones y sincronización de rutas; los builds de administración (1 754 módulos) y vista pública (1 614 módulos) terminaron correctamente. Pendiente: inspección visual con una sesión administrativa real.
- «Editar cuadernillos» se sitúa ahora sobre la colección PDF vigente. El editor presenta las ediciones PDF anteriores como «Archivo histórico · solo consulta»; la API impide modificar o reemplazar sus materiales y archivos, mientras conserva la edición de textos generales y de la edición vigente. «Agregar edición» propone el año actual o el siguiente al mayor año PDF, el que sea mayor. La transición al histórico continúa siendo automática al publicar una edición posterior. Se actualizaron especificación individual, criterios, tareas y OpenAPI; `npm run build --workspace=@olcomep/admin-web` terminó con 1 754 módulos, y `composer --working-dir=apps/api verify` confirmó 65 pruebas, 274 aserciones y OpenAPI sincronizado.
- «Acerca de nosotros» presenta ahora «Editar títulos y párrafos» para los textos introductorios y de cierre junto a sus títulos, y «Editar hitos de la historia» para la cronología. Las dos acciones comparten el borrador y la publicación existentes; no cambió el contrato de la API. Se actualizaron especificación, criterios y tareas. `npm run build --workspace=@olcomep/admin-web` terminó correctamente con 1 754 módulos.
- Se incorporó «Identidad institucional» exclusiva de Master como recurso global separado de «Conoce OLCOMEP». Una migración nueva crea la publicación inicial con los archivos estáticos actuales como respaldo. El modal permite reemplazar por separado los logotipos OLCOMEP y MEP, ver sus borradores y las resoluciones recomendadas (1000 × 1000 y 2400 × 720 píxeles), guardar y publicar con confirmación. La API valida las imágenes, protege los borradores con 403 para otros roles y entrega solo la publicación vigente a ambas aplicaciones. Los logotipos se consumen en encabezado y pie públicos, la copia editorial y, para OLCOMEP, en introducción, acceso y cabecera administrativa. Las URL de versiones anteriormente publicadas continúan disponibles; los borradores no publicados son privados.
- Se actualizaron la especificación individual, criterios generales, tareas, seguridad y contrato OpenAPI canónico y generado. `php apps/api/spark docs:sync` finalizó; la suite de API aplica y revierte la migración nueva en la base de pruebas, y `composer --working-dir=apps/api verify` confirmó finalmente 66 pruebas, 276 aserciones y correspondencia exacta con `/api/v1`, incluida la actualización independiente del MEP y la privacidad del medio en borrador. Los builds de `admin-web` (1 754 módulos) y `public-web` (1 614 módulos) terminaron correctamente. `php apps/api/spark migrate` aplicó la migración nueva en la base local de desarrollo. Pendiente: inspección visual con sesión Master real y aplicación de la migración en los otros ambientes antes de desplegar.
- Se retiró el botón «Actualizar contenido» de la barra de sesión. Carrusel y eventos ya se consultan al montar el administrador y después de sus cambios; las secciones editoriales cargan al montar su editor. Guardar borrador y publicar conservan sus acciones separadas.
- `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 753 módulos después de retirar el botón.
- La administración usa ahora la paleta azul y turquesa vigente de la vista pública. Los tokens CSS compartidos de `packages/ui/src/site-palette.css` se exponen en la raíz para ambas aplicaciones; Tailwind y los estilos locales de botones, pestañas, acciones editoriales, diálogos y estados activos los consumen. Se retiró la paleta morada heredada de la superficie administrativa. Se actualizaron la especificación de contenido y los criterios de administración.
- El encabezado principal de administración (logotipo, «Administración de medios» y «Contenido institucional») tiene ahora una regla explícita `.admin-header` que aplica el azul primario compartido. El build confirmó la regla y el token `17 52 100` en el CSS generado; `npm run build --workspace=@olcomep/admin-web` finalizó con 1 753 módulos.
- Los builds de `@olcomep/admin-web` (1 753 módulos) y `@olcomep/public-web` (1 614 módulos) finalizaron correctamente. La revisión visual móvil y escritorio quedó pendiente porque el navegador integrado agotó el tiempo de conexión al servidor local `127.0.0.1:5174`.
- Se amplió el rol Administrador: ahora edita contenido y gestiona únicamente editores. La API limita su listado a editores, permite crearlos y actualizar sus datos y estado, y rechaza el acceso a masters o administradores y la promoción. La vista «Usuarios autorizados» muestra esos controles y las descripciones acordes. Master conserva la gestión de los tres roles y la protección del último Master activo; Editor no gestiona usuarios. Se actualizaron la especificación, criterios, tareas, OpenAPI y guías de seguridad.
- `php apps/api/spark docs:sync` regeneró OpenAPI; `composer --working-dir=apps/api verify` confirmó 61 pruebas, 250 aserciones y correspondencia exacta con `/api/v1`; el build administrativo terminó con 1 753 módulos. Falta comprobar visualmente el flujo con una sesión Administrador real.
- «Editar datos» permite a Master corregir nombre y correo de otras autorizaciones. El correo conserva `@mep.go.cr`, se verifica la unicidad y se limpia el `oid` anterior al cambiarlo; la cuenta corregida se vincula en su próximo inicio de sesión. El correo propio y el del último Master activo permanecen protegidos. No hay eliminación de usuarios.
- `php apps/api/spark docs:sync` regeneró OpenAPI; `composer --working-dir=apps/api verify` confirmó 60 pruebas, 242 aserciones y correspondencia exacta con `/api/v1`. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 753 módulos. Falta revisar visualmente el editor con una sesión Master real.
- El formulario alinea con igual altura los campos Correo institucional, Nombre de referencia y Rol; la ayuda del correo aparece en una línea independiente antes de Crear autorización. El build administrativo terminó correctamente con 1 753 módulos; queda pendiente comprobar la presentación visual con sesión Master.
- El formulario de autorizaciones solicita solo la parte local del correo y fija el sufijo `@mep.go.cr`; la API valida ese dominio al crear usuarios. Se actualizaron la especificación de autenticación, los criterios, tareas, OpenAPI y la prueba de servicio.
- `php apps/api/spark docs:sync` sincronizó el contrato con `CI_ENVIRONMENT=testing`; `composer --working-dir=apps/api verify` confirmó 55 pruebas, 233 aserciones y correspondencia exacta de OpenAPI con `/api/v1`. `npm run build --workspace=@olcomep/admin-web` terminó con 1 753 módulos. La revisión visual en sesiones reales sigue pendiente.
- «Usuarios autorizados» explica brevemente las funciones de cada rol. Master ve Master, Administrador y Editor; Administrador ve Administrador y Editor en una vista informativa. Solo Master conserva los controles y el acceso a la API de gestión de usuarios. La especificación y los criterios de autenticación reflejan esta distinción.
- `npm run build --workspace=@olcomep/admin-web` finalizó con 1 753 módulos; `git diff --check` no encontró errores. La comprobación visual con sesiones Master y Administrador queda pendiente.

## Estado de la iteración antes del commit del 19-11-2026

- La rama `codex/mejoras-interfaz-publica` reúne la reorganización de la portada pública, la sección «Cómo participar», acciones editoriales contextuales y su presentación visual, la permanencia del diálogo tras guardar borrador, claves internas del footer y carga versionada de PDF e imágenes decorativas en Recursos y cuadernillos. Las especificaciones de ambas superficies, la guía administrativa y el contrato OpenAPI están actualizados.
- Verificación final: `npm run build --workspace=@olcomep/public-web` terminó con 1 614 módulos; `npm run build --workspace=@olcomep/admin-web` con 1 753 módulos; `composer --working-dir=apps/api verify` con 54 pruebas, 232 aserciones y OpenAPI sincronizado con `/api/v1`; `git diff --check` sin errores. La inspección visual de la carga de imagen decorativa se realizó en escritorio. Queda pendiente la revisión visual específica del formulario en móvil y la aceptación institucional de los flujos editoriales con una sesión MEP autorizada.

## Actualización del 19-11-2026 — Imágenes decorativas de cuadernillos

- «Editar cuadernillos» permite cargar, reemplazar o retirar la imagen decorativa opcional de materiales PDF e interactivos sin editar rutas `/assets`. La API valida imágenes JPEG, PNG o WebP, guarda los archivos bajo `writable/uploads/sections/resource-booklets/{año}`, relaciona cada imagen con la revisión mediante año, tipo y clave del material, y genera su URL al presentar el contenido. Las rutas históricas se conservan hasta reemplazo o retiro; los medios exclusivos del borrador requieren autenticación.
- Se actualizaron la especificación individual de Recursos y cuadernillos, la especificación general, criterios, tareas, OpenAPI canónico y copia generada, guía de administración y documentación de arquitectura. `php apps/api/spark docs:sync` finalizó correctamente. `composer --working-dir=apps/api verify` confirmó 54 pruebas, 232 aserciones y correspondencia exacta de OpenAPI con `/api/v1`. El build de `admin-web` finalizó con 1 753 módulos y `git diff --check` sin errores. En el navegador administrativo de escritorio se comprobó el selector de archivo, el indicador de imagen histórica y la acción de retirarla; queda pendiente la inspección visual móvil.

## Actualización del 19-11-2026 — Claves internas del footer

- En «Editar enlaces y créditos», las claves estables dejaron de mostrarse. Al agregar un enlace o grupo, el administrador genera una clave interna única; editar la etiqueta, el destino, el título o los nombres conserva esa clave. El contrato de la API mantiene la validación y el uso de `key`. Se actualizaron la especificación individual, los criterios y las tareas de contenido.
- `npm run build --workspace=@olcomep/admin-web` finalizó con 1 753 módulos; `git diff --check` no encontró errores de espacios en los archivos afectados. La validación visual en navegador queda pendiente.

## Actualización del 19-11-2026 — Guía de administración

- La explicación operativa de cambios locales, guardado de borradores, continuación posterior y publicación quedó registrada en `docs/development/guia-administracion-contenido.md`. `specs/features/004-content-management/specification.md` conserva la regla contractual y enlaza la guía; los criterios de aceptación ya distinguen borrador y publicación. El carrusel, la galería y los usuarios se identifican como flujos propios.

## Actualización del 19-11-2026 — Guardado y publicación en el mismo editor

- Guardar borrador desde una acción editorial conserva abierto el diálogo. La respuesta de la API actualiza el estado persistido, muestra «Borrador guardado» y habilita «Publicar» allí mismo; «Cerrar» deja el borrador pendiente para retomarlo después. Publicar sigue requiriendo confirmación y se bloquea si hay cambios locales posteriores al guardado.
- Se actualizaron la especificación, los criterios de aceptación y las tareas del módulo. `npm run build --workspace=@olcomep/admin-web` finalizó con 1 753 módulos y `git diff --check` no detectó errores de espacios. La interacción visual real en navegador queda pendiente.

## Actualización del 19-11-2026 — Cuadernillos PDF por edición

- Administración carga o reemplaza los cuadernillos PDF desde cada material sin exponer el campo Destino. La API valida archivos PDF de hasta 16 MB, los almacena por año y relaciona cada medio con la revisión mediante una clave de edición y material. El enlace público se genera desde el UUID; los enlaces PDF heredados permanecen hasta que se reemplacen. Las actividades interactivas conservan su enlace editable.
- La edición PDF publicada con el año mayor se presenta como vigente y las anteriores pasan al archivo histórico sin mover archivos ni perder enlaces. El borrador conserva sus archivos privados hasta publicar. Se actualizaron la especificación individual, los criterios generales, las tareas y OpenAPI canónico y generado.
- `php apps/api/spark docs:sync` finalizó correctamente. `composer --working-dir=apps/api verify` confirmó 53 pruebas, 221 aserciones y correspondencia exacta de OpenAPI con `/api/v1`. El build de `admin-web` terminó con 1 753 módulos. `git diff --check` no encontró errores de espacios.

## Actualización del 19-11-2026 — Acciones editoriales concretas

- La vista administrativa del contenido ofrece acciones específicas en el encabezado de cada sección. La portada separa textos, nombres de botones e imagen; las demás secciones separan textos de listas, actividades, documentos y archivos cuando corresponde. Cada acción abre solo los campos relacionados y mantiene el borrador único de la sección, con guardado y publicación independientes.
- Se refinó su presentación con las pautas de `game-ui-frontend`: jerarquía de controles contextuales, vista previa despejada, iconos y etiquetas por acción, tarjetas de sección y diálogo con acento institucional, tamaños táctiles y distribución flexible en móvil. Se conserva el movimiento reducido y la estructura de la vista pública.
- Como ajuste visual posterior, los botones de edición se trasladaron de la franja superior a posiciones contextuales sobre la vista previa en escritorio. En móvil se muestran antes del contenido de la sección para no cubrirlo. El build administrativo finalizó correctamente con 1 753 módulos. Se verificó en la sesión administrativa local la portada en escritorio y en una vista móvil de 440 píxeles; «Editar nombres de botones» abrió únicamente sus dos campos y no se guardaron cambios de contenido.
- Se actualizaron los criterios generales y las especificaciones individuales de las secciones afectadas. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 753 módulos transformados y `git diff --check` no detectó errores. La revisión visual con sesión administrativa queda pendiente porque el servidor local en `localhost:5174` no estuvo accesible. Esta iteración no cambia el contrato de la API.

## Actualización del 19-11-2026 — Orden de la portada pública

- Se conservaron los accesos rápidos de la portada y se ordenaron como Información, Regionales, Edición vigente y Práctica. Después de la presentación de Matemática para Primaria, el cuerpo sigue Información (Cómo participar, Calendario y Preguntas frecuentes), Regionales, Edición 2026, Práctica, Galería, contenido institucional y Contacto.
- La nueva sección «Cómo participar» reutiliza el título y la descripción de inscripción publicados en Edición vigente; el enlace del submenú Información conduce a esa sección. Se actualizaron la especificación pública, sus criterios y tareas, y las especificaciones individuales de las secciones afectadas.
- Finalizaron correctamente `npm run build --workspace=@olcomep/public-web`, `npm run build --workspace=@olcomep/admin-web` y `git diff --check`. Se inspeccionó la portada local en escritorio y en una vista móvil de 440 píxeles: los cuatro accesos se muestran en secuencia y se adaptan a una columna en móvil. No hubo cambios en la API.

## Actualización del 17-11-2026 — Navegación pública en rama de mejora

- En `codex/mejoras-interfaz-publica` se incorporó `game-ui-frontend` desde Nutridos a `.agents/skills/game-ui-frontend/`. Se retiraron enlaces a referencias auxiliares ausentes en el proyecto de origen para que la skill local sea autocontenida. Para OLCOMEP se aplicaron sus pautas de jerarquía y controles claros dentro de la paleta institucional, sin introducir elementos de videojuego.
- La portada incluye cuatro accesos por tarea a Edición vigente, Cuadernillos, Calendario y Coordinaciones regionales. La edición y los cuadernillos aparecen antes de los contenidos institucionales extensos. Se actualizaron la especificación pública, los criterios, la especificación individual de esta sección y las tareas.
- `npm run build --workspace=@olcomep/public-web` finalizó con 1 613 módulos transformados y `git diff --check` no detectó errores. La inspección visual en móvil y escritorio sigue pendiente: la herramienta de navegador se detuvo al no poder determinar la URL local con suficiente certeza. No se cambió el contrato de la API.

## Actualización del 17-11-2026 — Recuperación de imágenes públicas en Docker

- La base Docker contenía el carrusel, pero ninguna sección editorial. `PublicContentSeeder` publicó las doce secciones iniciales y registró portada, promoción y cinco logotipos; conservó los 27 registros regionales y 28 contactos.
- Se identificaron 14 PNG regionales previamente conservados en `apps/api/writable/uploads/sections/regional-coordinations`. Sus huellas visuales coincidieron exactamente con 14 fotografías de origen identificadas por región; se restauraron las asociaciones de medio con las claves estables de contacto en la publicación inicial sin mover ni borrar archivos. Heredia no se asignó: hay dos contactos y el retrato de origen no identifica a cuál corresponde.
- La API pública entrega 14 retratos regionales. Se comprobaron 21 URL de imágenes editoriales con HTTP 200 y tipo de imagen, y 133 referencias estáticas únicas del frontend sin archivos faltantes. La galería histórica sigue sin eventos publicados; los demás contactos sin fotografía confirmada muestran la silueta prevista.
- La guía local ahora recomienda `OlcomepInitialSeeder` para una base nueva y exige restaurar conjuntamente el volcado de MySQL y `writable/uploads` al migrar medios editoriales.

## Actualización del 17-11-2026 — Carrusel en la base Docker

- La base Docker recién creada tenía cero filas en `carousel_slides`; el componente público se ocultaba porque la API devolvía una lista vacía. Se comprobó previamente que el evento heredado que `LegacyCarouselSeeder` puede retirar no existía y que tampoco estaba su carpeta de archivos.
- Se ejecutó `LegacyCarouselSeeder`: quedaron 15 diapositivas. La API local respondió HTTP 200 con las 15 y la primera imagen se entregó como `image/jpeg` con HTTP 200. Se agregó el seeder al procedimiento de inicialización local. La API debe estar en ejecución para que el carrusel aparezca.

## Actualización del 17-11-2026 — Base local con Docker

- Se preparó `docker-compose.yml` para MySQL 8.0 y phpMyAdmin, con volumen nombrado, comprobación de salud, puertos ligados a `127.0.0.1` y usuario `olcomep` separado de `root`. MySQL usa `utf8mb4_unicode_ci` y el puerto anfitrión predeterminado 3307 evita conflictos con XAMPP.
- `.env.example` define las variables necesarias sin credenciales reales. La plantilla `apps/api/env` apunta a `127.0.0.1:3307` y requiere que cada desarrollador copie su contraseña privada a `.env.development`.
- La API PHP y las vistas Vite siguen ejecutándose localmente en 3600, 5173 y 5174. No se añadieron las rutas ni los datos de ejemplo de la guía genérica. Las migraciones existentes crean el esquema OLCOMEP.
- Se actualizaron requisitos, arquitectura, criterios, tareas, README y la guía `docs/development/docker-local.md`. `docker compose config --quiet` y `git diff --check` finalizaron correctamente.
- Tras iniciar Docker Desktop, se crearon los contenedores `olcomep-db-1` y `olcomep-phpmyadmin-1` y el volumen `olcomep_mysql_datos`. MySQL quedó saludable; phpMyAdmin respondió HTTP 200 en `127.0.0.1:8080`.
- Se generaron contraseñas locales privadas en `.env` y se sincronizó la contraseña de aplicación con `apps/api/.env.development`; ambos archivos están ignorados por Git. `composer install` confirmó las dependencias. La API se conectó a MySQL y aplicó las nueve migraciones; `migrate:status` confirmó su estado.
- `composer --working-dir=apps/api verify` finalizó correctamente con 53 pruebas, 219 aserciones y OpenAPI sincronizado con `/api/v1`. No se cargaron datos reales ni los datos de ejemplo de la guía.

La guía `docs/development/arquitectura-y-gestion-de-contenido.md` resume el funcionamiento vigente del monorepo, el flujo editorial, la entrega de archivos y los pendientes de operación. Se incorporó como documentación de consulta sin cambios funcionales.

## 2. Repositorio y rama activa

- Repositorio: `https://github.com/producciongespro/olimpiadas_matematicas.git`
- Rama de trabajo: `codex/mejoras-interfaz-publica` (creada desde `devUlate`).
- Upstream: sin configurar para la rama nueva; la rama base seguía `origin/devUlate`.
- Commit de referencia previo a esta iteración: `362c003`
- Mensaje: `06-11-2026 Documenta la arquitectura y el flujo editorial vigentes de OLCOMEP`
- Estado observado el 03-11-2026: la rama local estaba alineada con la referencia local de `origin/devUlate`, con cero commits adelantados y cero atrasados, antes de iniciar la incorporación editorial de Recursos, Header y Footer. La referencia remota no se actualizó mediante `git fetch` en esta sesión.
- Estado observado el 05-11-2026 antes del commit de cuadernillos: `devUlate` estaba alineada con la referencia local de `origin/devUlate`. La iteración reúne el selector de la colección vigente, la aclaración editorial y la prueba de conservación de la edición anterior.

El hash y la comparación con el upstream corresponden a las referencias Git disponibles localmente al momento de esta actualización. Antes de sincronizar o iniciar una nueva iteración se debe ejecutar `git fetch` y comprobar nuevamente la relación con la rama remota.

## 3. Objetivo y arquitectura

El repositorio moderniza el sitio heredado de Olimpiadas Matemáticas mediante un monorepo con:

- React, Vite, JavaScript y Tailwind CSS para la vista pública.
- React, Vite, JavaScript y Tailwind CSS para la administración.
- CodeIgniter 4.7, PHP 8.2 y MySQL/MariaDB para la API.
- Microsoft Entra ID y JWT RS256 para proteger operaciones administrativas.
- npm workspaces y paquetes compartidos para clientes API, UI, utilidades y configuración visual.
- Specification-Driven Development mediante requisitos, criterios y tareas versionados en `specs/`.

La aplicación heredada permanece en `app/` como referencia funcional y de contenido. No debe eliminarse ni modificarse durante la transición sin una decisión explícita.

## 4. Estado funcional

### Vista pública

- La nueva aplicación vive en `apps/public-web`.
- El tema de la vista pública usa azul marino en el encabezado y el menú, con texto blanco y foco amarillo. La portada usa turquesa luminoso con texto y separadores azul marino, acción principal amarilla y pie de página azul marino. El logotipo blanco del MEP conserva un fondo oscuro para mantener su legibilidad.
- El header presenta conjuntamente el activo institucional `public/logotipo MEP.png` y la versión oficial más reciente `Logo OLCOMEP V2.png`, publicada como `public/logo-olcomep.png` con el fondo exterior convertido a transparencia.
- La sección “Conoce OLCOMEP” utiliza el logotipo oficial como aparición principal dentro del contenido, a mayor escala que en el header y el footer.
- El footer reutiliza ambas marcas como firma institucional de cierre; fuera de “Conoce OLCOMEP”, se evita repetir el logotipo en el hero, carrusel, galería y demás secciones.
- Los logotipos suministrados de TEC, UCR, UNA, UNED y UTN están preparados con fondo transparente en `apps/public-web/public`, junto a `logo-olcomep.png`, para su posterior incorporación en el footer.
- El header, el `h1` y los metadatos identifican explícitamente a OLCOMEP como una Olimpiada de Matemática para Primaria; el primer viewport muestra el rango de 1.º a 6.º año.
- Están migrados encabezado, navegación, galería, presentación institucional, edición 2026, contacto y pie de página.
- La sección “Acerca de nosotros” sintetiza el documento institucional `Antecedentes OLCOMEP.docx` mediante una cronología desde las experiencias regionales de la primera década de 2000 hasta la alianza actual con universidades públicas, e incluye las cifras de crecimiento 2022–2024 y la visión integral, humanista y STEAM.
- La sección “Coordinaciones regionales” conserva como respaldo local las 27 fichas suministradas, con búsqueda por región, persona o correo; el gestor editorial permite publicar el directorio sin alterar las tablas de inscripción externa.
- Las flechas de Coordinaciones regionales y el indicador de tarjeta usan posiciones relativas al carrusel para permitir avanzar y volver en la vista pública y la copia editorial.
- El formulario de fotografías de Coordinaciones regionales recomienda retratos verticales de 500 × 700 píxeles con el rostro centrado.
- El administrador indica las dimensiones recomendadas junto a los campos de imagen de carrusel, galería, portada, promoción de Edición vigente, logotipos e imágenes decorativas de cuadernillos.
- El bloque “Información general” se retiró. Preguntas frecuentes conserva sección propia; el submenú Información conduce directamente al PDF de Reglamento, Edición vigente, Calendario y Preguntas frecuentes. La arquitectura adapta la referencia de OBM a contenido confirmado de OLCOMEP, sin trasladar reglas brasileñas.
- La sección “Calendario” publica las 12 actividades suministradas en `Cronograma OLCOMEP 2026.docx`, desde la inscripción del 8 de abril hasta la Premiación Nacional del 3 de diciembre; detalla la distribución de niveles para las pruebas y permite abrir o descargar el manual anual vigente.
- La sección “Colaboradores y patrocinadores” reconoce a UCR, UNED, UNA, TEC y UTN como universidades públicas colaboradoras y al Centro Cultural Costarricense Norteamericano como patrocinador de OLCOMEP 2026; este último se presenta sin imagen hasta contar con un activo autorizado.
- Los logotipos de las universidades aplican un zoom de 6 % al pasar el puntero, sin alterar la retícula y respetando `prefers-reduced-motion`.
- Los logotipos colaboradores utilizan un área visual ampliada y no repiten sus siglas debajo de la imagen; el nombre completo se conserva como alternativa accesible.
- La retícula de colaboradores utiliza espaciado abierto, sin bordes grises alrededor de cada marca.
- La portada principal es el primer componente conectado al gestor de contenido: conserva valores locales de respaldo, consume su publicación desde la API y comparte el mismo componente React con la vista previa administrativa.
- “Conoce OLCOMEP” consume su propia revisión publicada desde la API y conserva el contenido institucional local como respaldo; el logotipo, la composición y el ancla permanecen controlados por código.
- El carrusel principal consume diapositivas publicadas desde la API y aparece inmediatamente debajo del header.
- El carrusel respeta el contenedor central de 1200 px, usa alturas explícitas de 144, 176 y 208 px según el viewport, avanza automáticamente cada 6 segundos y se pausa con hover, foco, interacción manual o movimiento reducido.
- La galería permite seleccionar eventos publicados y define estados de carga, vacío, error y éxito.
- Las 15 fotografías heredadas cuentan con un seeder idempotente que las importa como diapositivas publicadas del carrusel. La galería de eventos inicia vacía.
- Las diapositivas heredadas no muestran título; “OLCOMEP en acción” fue retirado del carrusel.
- Se conservan 12 cuadernillos de 2025 para estudiantes y docentes.
- La colección PDF vigente muestra un selector Todos/Estudiantes/Docentes sin selector de año. Todos se selecciona al abrir y muestra todos los materiales; las opciones de rol filtran la colección. La edición vigente se calcula por el año PDF más reciente; al publicar una edición posterior desde administración, la anterior aparece automáticamente en Archivo histórico con sus roles y enlaces intactos.
- El catálogo histórico contiene 85 recursos entre 2016 y 2024 y usa un fondo azul medio `#245783` con texto claro.
- Los años 2020 a 2022 incluyen 27 actividades interactivas con destinos directos de Genially. Cuadernillos interactivos filtra solo por edición y muestra todos sus materiales con la actividad o parte indicada.
- La paridad funcional y las decisiones de migración están registradas en `docs/migration/public-site-parity.md`.
- La vista fue auditada en 320, 768 y 1280 px sin desbordamiento horizontal ni controles menores de 44 px.
- Recursos y cuadernillos consumen la sección editorial `resource-booklets`: el catálogo inicial preserva 124 materiales en 13 ediciones, y la vista pública y el administrador comparten el componente de presentación.
- El encabezado es fijo en la vista pública y en la copia administrativa. El Footer conserva la edición de su identidad, enlaces y créditos.
- La etiqueta «Edición AAAA» toma el año publicado de Edición vigente y lleva a `#edicion-vigente`. Se actualiza al publicar el nuevo año.
- Durante la carga inicial, el menú y la sección de edición muestran un texto sin año para evitar que se vea el año de respaldo antes del publicado.
- «Información» abre un submenú con Reglamento, Cómo participar, Calendario y Preguntas frecuentes. Reglamento abre el PDF vigente en otra pestaña; Cómo participar conduce directamente a Edición vigente; Calendario y Preguntas frecuentes conservan sus secciones. El enlace principal redundante de Calendario se oculta en publicaciones anteriores y se rechaza en nuevos borradores.
- En el Header, «Acerca» se ubica entre «Galería» y «Contacto». El orden se normaliza en publicaciones anteriores y borradores sin modificar etiquetas, destinos ni el orden relativo de los demás enlaces.

### Vista administrativa

- La base de la aplicación vive en `apps/admin-web`.
- El diálogo editorial muestra los errores junto a Guardar borrador y Publicar. El campo de año de Edición vigente aplica el mismo intervalo que la API.
- La API lee el borrador editorial según su tipo de contenido. El guardado multipart de Edición vigente acepta cambiar solo el año y conserva los documentos de la revisión anterior.
- La copia administrativa muestra el encabezado fijo sin botón de edición. La API conserva la lectura de `site-header` y rechaza sus operaciones de borrador y publicación.
- Los logotipos del encabezado tienen las mismas dimensiones en la copia administrativa y en la vista pública, tanto en móvil como en escritorio.
- La última verificación de esta iteración completó las dos compilaciones de frontend y 53 pruebas de API con 219 aserciones. OpenAPI quedó sincronizado con las rutas vigentes. Queda pendiente confirmar en navegador el tamaño de los logotipos en la copia administrativa.
- La protección del encabezado se verificó con una publicación antigua y un borrador previo. Las compilaciones pública y administrativa pasaron. La verificación de la API completó 52 pruebas y 211 aserciones y confirmó la sincronización de OpenAPI.
- La copia editorial comparte los estilos de color del sitio público para mostrar el encabezado azul marino, la portada turquesa y el archivo histórico azul medio. Los cuadernillos interactivos muestran el selector de edición mediante el componente compartido.
- El workspace React/Vite/Tailwind compila correctamente.
- Incluye módulos funcionales para administrar diapositivas, eventos y fotografías.
- Incluye el primer módulo de “Contenido del sitio”, con edición estructurada de la portada, reemplazo de imagen, vista previa móvil/escritorio, guardado de borrador y publicación confirmada.
- “Contenido del sitio” también administra “Conoce OLCOMEP”: el selector permite alternar secciones, editar antetítulo, título y dos párrafos, guardar un borrador independiente, previsualizar con el componente público compartido y publicar explícitamente.
- El calendario es la tercera sección editorial: permite modificar textos generales, cargar o reemplazar el manual anual en PDF y administrar cualquier cantidad de actividades mediante campos estructurados. El destino del manual está protegido y se genera desde su UUID; el borrador conserva acceso privado hasta publicar.
- El módulo “Contenido del sitio” presenta una copia continua y a ancho completo de la página pública con las doce secciones compartidas y en su orden real. No mantiene un formulario lateral ni exige localizar la sección en pestañas administrativas; cada bloque editable ofrece su acción contextual “Editar”.
- “Editar” abre un modal con todos los campos de la sección, estado textual y acciones “Cancelar”, “Guardar borrador” y “Publicar”. El modal ocupa la pantalla completa en móvil y una superficie centrada y desplazable en escritorio; al guardar correctamente se cierra y deja visible el resultado dentro de la copia pública.
- Guardar y publicar permanecen separados; publicar exige un borrador confirmado y se bloquea ante cambios locales. Cerrar el modal, cambiar de módulo o cerrar sesión protege los cambios y archivos seleccionados mediante confirmación; cerrar o recargar la pestaña usa la advertencia nativa del navegador.
- La superficie resume cuántas secciones están al día o tienen borrador pendiente, responde al ancho real del navegador y mantiene inactivos los enlaces y controles públicos para evitar navegación accidental. Los controles de simulación móvil/escritorio fueron retirados; la revisión responsive se conserva como validación técnica en 768 y 1280 px.
- Cada bloque de la copia inicia con una franja editorial no adherente, separador amarillo, etiqueta y nombre completo. Las acciones también incluyen el nombre —por ejemplo, “Editar Portada principal”— para que su pertenencia no dependa de la posición ni del color.
- Ya no existen pestañas separadas para contenido, carrusel y eventos. El carrusel ocupa el primer bloque editable y su modal conserva alta, orden, publicación y ocultamiento de diapositivas; la galería aparece después del calendario y su modal permite crear, seleccionar, editar, habilitar u ocultar eventos y administrar sus fotografías.
- “Usuarios” se trasladó al contenedor de sesión, junto a “Actualizar contenido” y “Cerrar sesión”, y solo se renderiza cuando `profile.role` es `master`; abre la gestión existente dentro de un modal independiente.
- “Colaboradores y patrocinadores” es la cuarta sección editorial: administra listas independientes con altas, bajas, orden, enlaces, descripciones y logotipos opcionales vinculados a cada revisión.
- “Acerca de nosotros” es la quinta sección editorial: administra párrafos introductorios, cronología y párrafos de cierre; los hitos y textos pueden agregarse, eliminarse y reordenarse dentro de un borrador independiente.
- La clave editorial histórica `general-information` administra únicamente Preguntas frecuentes con altas, bajas y orden; el editor y la API ocultan los campos de rutas y presentación retirados.
- “Coordinaciones regionales” es la séptima sección editorial: administra encabezados, regiones, contactos y múltiples correos con altas, bajas y orden; la búsqueda pública filtra por región, persona o correo.
- “Edición vigente” es la octava sección editorial: administra estado de inscripción, documentos descargables dinámicos, inscripción masiva, promoción audiovisual e imagen versionada.
- Su encabezado incorpora el logotipo oficial de OLCOMEP con dimensiones reservadas y alternativa vacía porque el nombre aparece como texto adyacente.
- Permite crear, publicar, ocultar, archivar, ordenar y definir portadas mediante controles operables por teclado.
- Consume las rutas protegidas de la API con un token Bearer de Microsoft Entra ID conservado durante la sesión.
- La integración de inicio de sesión interactivo con MSAL está implementada y la configuración privada local contiene identificadores con formato válido; queda pendiente completar una validación interactiva con una identidad MEP autorizada.
- El ingreso manual de tokens fue retirado. `admin-web` usa MSAL con redirect, caché de sesión, adquisición silenciosa del scope de la API, identidad visible y cierre de sesión; sin configuración Entra muestra un estado seguro y no monta los módulos.
- El acceso utiliza roles locales `master`, `admin` y `editor`: los tres editan contenido. La gestión de usuarios se amplió posteriormente para que Administrador administre solo editores; Master administra los tres roles y Editor no recibe el control «Usuarios».
- El editor de contenido y la gestión de usuarios se cargan de forma diferida: el bundle inicial administrativo pesa 444,77 kB minificado y los módulos secundarios se descargan al abrirlos.

### API

- La API vive en `apps/api` y fue integrada desde la base CodeIgniter proporcionada, sin copiar su historial Git.
- Expone `GET /api/v1/health`.
- Expone consultas públicas para carrusel, eventos y archivos publicados.
- Expone operaciones administrativas protegidas para diapositivas, eventos, fotografías, orden y portada.
- Expone el contenido público agregado mediante `GET /api/v1/site/home` y rutas protegidas para consultar, guardar borradores y publicar secciones.
- Las tablas `content_sections` y `content_revisions` separan catálogo, borrador, publicación e historial; las imágenes editables referencian `media_files.id` y se almacenan bajo `writable/uploads/sections/{section-key}`.
- Valida JPEG, PNG y WebP de hasta 8 MB y almacena sus binarios bajo `writable/uploads` con nombres internos aleatorios.
- Tiene CORS configurable para las SPA locales, limitación de solicitudes, cabeceras seguras y auditoría.
- Las rutas administrativas están preparadas para filtros JWT y rol mediante Microsoft Entra ID.
- El filtro JWT delega en un validador probado que comprueba firma RS256/JWKS, vigencia, tenant, emisor Microsoft v1/v2, audiencia GUID o `api://GUID`, scope y Client ID autorizado; `RoleFilter` exige una autorización local activa con rol reconocido.
- La tabla `admin_users` vincula correo MEP con `oid`, rol y estado. La API impide cambiar el rol/estado propio o dejar cero Masters activos; el primer Master solo puede incorporarse mediante el correo privado `auth.bootstrapMasterEmail` cuando la tabla está vacía.
- La identidad validada se comparte mediante un contexto de autenticación tipado y reiniciado por solicitud; filtros, auditoría y controladores ya no agregan propiedades dinámicas a `IncomingRequest` bajo PHP 8.2.
- La arquitectura acordada es `Controller → Service → Repository → Database`.
- El README y el contrato OpenAPI identifican visualmente la API mediante `public/assets/logo-olcomep.png`.
- La documentación técnica tiene una única fuente canónica OpenAPI 3.1 en `apps/api/app/Docs/api/openapi-v1.yaml`; cubre las 32 operaciones, las doce secciones editoriales, caché, errores y seguridad pública/administrativa.
- En desarrollo, `/docs` presenta el contrato mediante Swagger UI servido íntegramente desde activos locales y enlaza guías de integración, seguridad, operaciones, errores y mantenimiento. El portal no depende de CDN, no se registra en producción y solo sirve archivos incluidos en listas cerradas.
- `php spark docs:sync` publica una copia generada del contrato y `php spark docs:check` comprueba su SHA-256 y la correspondencia exacta entre OpenAPI y las rutas `/api/v1`.
- Las dependencias PHP están fijadas en `composer.lock`; `vendor/` no se confirma en Git.

### Modelo de datos

Existen migraciones iniciales para:

- `editions`
- `resources`
- `educational_regions`
- `schools`
- `students`
- `guardians`
- `registrations`
- `media_files`
- `carousel_slides`
- `events`
- `event_images`

El modelo se basó en los 16 campos del formulario oficial de inscripción masiva 2026. La identificación del estudiante se diseñó para persistirse cifrada, con una huella para unicidad y solo cuatro caracteres disponibles para soporte. No existe una columna de identificación en texto plano.

El modelo de resultados, puntajes, medallas y premiación permanece fuera de alcance hasta validar el proceso oficial.

El seeder inicial registra de forma idempotente únicamente la edición OLCOMEP 2026. La inscripción continúa mediante el formulario externo vigente, por lo que no se cargan regionales ni datos personales y no existen endpoints para administrarlos.

## 5. Especificaciones vigentes

- Fundación del monorepo: `specs/000-foundation/`.
- Migración pública: `specs/features/001-public-site-migration/`.
- Dominio inicial de inscripciones: `specs/features/002-registration-domain/`.
- Carrusel y galería de eventos: `specs/features/003-carousel-event-gallery/`.
- Administración del contenido público: `specs/features/004-content-management/`.
- Inicio de sesión administrativo con cuenta MEP: `specs/features/005-admin-entra-authentication/`.
- Modelo y decisiones de datos: `docs/migration/olcomep-data-model.md`.
- Entorno local de la API: `docs/migration/api-local-environment.md`.
- Inicialización de MariaDB: `docs/migration/mysql-initialization.md`.
- Respaldo, restauración y persistencia de medios: `docs/development/backup-restore-media.md`.
- Las doce secciones editoriales implementadas cuentan con especificación individual en `specs/features/004-content-management/sections/`.

Las tareas fundacionales registradas en `specs/000-foundation/tasks.md` están completadas. La administración ya cubre contenido, medios y usuarios, y la API dispone de los endpoints relacionados; continúan pendientes la ampliación de capacidades de negocio, la configuración real de Entra ID, las validaciones integrales y el despliegue.

## 6. Configuración local

Los archivos `.env` no se almacenan en Git. Nunca deben copiarse secretos reales a este documento.

La convención privada es `.env.development` para desarrollo y `.env.production` para producción en `admin-web` y `api`. Vite realiza la selección por modo; los puntos de entrada de CodeIgniter cargan el archivo de desarrollo por defecto y el de producción cuando el proceso define `CI_ENVIRONMENT=production`. La antigua `.env.example` del administrador fue eliminada y `apps/api/env` permanece como única plantilla versionada del backend.

### Frontend

Puertos locales previstos:

- Vista pública: `http://localhost:5173`
- Administración: `http://localhost:5174`

Los workspaces se administran desde la raíz mediante npm. Vite fija ambos puertos con `strictPort` para impedir que una aplicación ocupe silenciosamente el puerto reservado a la otra.

### API

- URL local: `http://localhost:3600`
- Salud: `http://localhost:3600/api/v1/health`
- Base MySQL sugerida: `olcomep`
- Plantilla versionada: `apps/api/env`
- Configuración privada local: `apps/api/.env.development`

La plantilla autoriza por CORS los orígenes locales `5173` y `5174`. La auditoría permanece desactivada hasta ejecutar las migraciones sobre MySQL. La validación JWT permanece activa. Los valores de identidad de los archivos privados de producción se copiaron literalmente a la configuración local ignorada por Git. La App Registration real expone `api.read`; la SPA acepta el nombre de scope delegado configurado y la API exige ese mismo valor mediante `azure.requiredScope`.

## 7. Preparación en una computadora nueva

```bash
git clone https://github.com/producciongespro/olimpiadas_matematicas.git
cd olimpiadas_matematicas
git switch devUlate
git config core.hooksPath .githooks
npm install
composer --working-dir=apps/api install
```

Luego:

1. Copiar `apps/api/env` como `apps/api/.env.development` y crear `apps/admin-web/.env.development` con las variables Vite requeridas.
2. Crear la base MySQL `olcomep` y completar las credenciales locales.
3. Ejecutar `php apps/api/spark migrate --all`.
4. Ejecutar `php apps/api/spark db:seed OlcomepInitialSeeder`.
5. Iniciar la API con `php apps/api/spark serve --port 3600`.
6. Iniciar las SPA con `npm run dev:public` y `npm run dev:admin`.

No se debe ejecutar la migración contra una base con datos existentes sin revisar primero su estado y contar con respaldo.

## 8. Verificaciones realizadas

Las siguientes verificaciones corresponden al cierre del commit de referencia del 04-09-2026:

- `npm run build`: correctos los builds de `public-web` y `admin-web`.
- `composer --working-dir=apps/api test`: 9 pruebas y 23 aserciones correctas.
- Migraciones de las siete tablas aplicadas y revertidas mediante SQLite temporal.
- `GET /api/v1/health`: respuesta HTTP 200 con servicio `olcomep-api` en estado `ok`.
- Preflight CORS desde administración: respuesta HTTP 204.
- Auditoría de Composer: sin vulnerabilidades conocidas en ese momento.
- Auditoría pública: un solo `h1`, sin IDs duplicados, saltos de encabezado, destinos internos ausentes, controles sin nombre ni enlaces externos inseguros.
- `app/` permaneció sin modificaciones.

Estas verificaciones son históricas. Después de cambios nuevos deben repetirse las que correspondan al alcance.

Verificaciones del 08-09-2026:

- `composer --working-dir=apps/api test`: 10 pruebas y 28 aserciones correctas.
- Seeder ejecutado dos veces sin duplicar la edición 2026 y sin cargar direcciones regionales.
- Base `olcomep` creada en MariaDB 10.4.32 con `utf8mb4_unicode_ci`.
- Cinco migraciones aplicadas en MariaDB, revertidas completamente y reaplicadas.
- Ocho tablas del dominio y auditoría restauradas después de la reversión.
- Cuatro llaves foráneas verificadas en `registrations` y ninguna identificación en texto plano.
- `composer --working-dir=apps/api test`: 13 pruebas y 41 aserciones correctas después de corregir la clasificación de las fotografías heredadas.
- `npm run build`: correctos los builds de `public-web` y `admin-web`.
- Contrato OpenAPI de medios creado en `docs/api/media-v1.openapi.yaml`.
- La migración de medios fue aplicada, revertida y reaplicada en MariaDB local.
- El seeder se ejecutó dos veces sin duplicar las 15 diapositivas heredadas y sin crear eventos.
- Las consultas reales devolvieron salud `ok`, 15 diapositivas, cero eventos e imágenes JPEG con HTTP 200.

Decisión local del 11-09-2026:

- El puerto oficial de desarrollo de la API cambió de `8080` a `3600`; el cliente compartido, la plantilla de entorno, CodeIgniter, el contrato OpenAPI y la documentación quedaron alineados.
- `Logo OLCOMEP V2.png` sustituyó al activo heredado como versión oficial más reciente y se copió sin alteraciones a las vistas pública y administrativa y al directorio público de la API.
- `npm run build`: correctos los builds de `public-web` y `admin-web` después de integrar el logotipo y ajustar su escala responsive desde 320 px.
- `npm run build --workspace=@olcomep/public-web`: correcto después de incorporar “Acerca de nosotros”, su destino de navegación y la cronología adaptada desde `Antecedentes OLCOMEP.docx`.
- `npm run build --workspace=@olcomep/public-web`: correcto después de actualizar “Coordinaciones regionales” con las 27 fichas y la búsqueda del directorio institucional.
- `npm run build --workspace=@olcomep/public-web`: correcto después de incorporar “Información general”, sus accesos a reglamento, participación, calendario y preguntas frecuentes, y ajustar la navegación compacta para evitar desbordamiento horizontal.
- Revisión visual de escritorio: la sección conserva jerarquía editorial, enlaces legibles y navegación sin recortes; en resoluciones menores a 1536 px el encabezado utiliza el menú compacto.
- `composer --working-dir=apps/api test`: 13 pruebas y 41 aserciones correctas después de incorporar el activo a la documentación pública de la API.
- `npm run build --workspace=@olcomep/public-web` y `npm run build --workspace=@olcomep/admin-web`: correctos después de sustituir el logotipo por `Logo OLCOMEP V2.png`; las tres copias publicadas conservan el mismo hash SHA-256.
- `composer --working-dir=apps/api test`: 13 pruebas y 41 aserciones correctas después de actualizar el logotipo expuesto por la documentación de la API.
- El fondo exterior del logotipo se extrajo a transparencia sin alterar los píxeles visibles; las tres superficies conservan una copia PNG idéntica con 297 757 píxeles transparentes y esquinas alfa 0.

Verificaciones del 14-09-2026:

- `npm run build --workspace=@olcomep/public-web`: correcto después de incorporar la sección “Calendario” con las 12 actividades oficiales de la edición 2026.
- Auditoría visual en escritorio y móvil: una sola sección `#calendario`, 12 actividades, 15 elementos `time`, un único `h1` y sin desbordamiento horizontal a 360 px.
- `npm run build --workspace=@olcomep/public-web`: correcto después de incorporar “Colaboradores y patrocinadores”.
- Auditoría visual en escritorio y móvil: una sola sección de alianzas, cinco logotipos informativos, patrocinador textual, un único `h1` y sin desbordamiento horizontal a 360 px.
- `npm run build --workspace=@olcomep/public-web`: correcto después de añadir el zoom sutil y la reducción de movimiento a los logotipos colaboradores.
- `npm run build --workspace=@olcomep/public-web`: correcto después de eliminar las siglas repetidas y ampliar el área visible de los cinco logotipos colaboradores.
- `npm run build --workspace=@olcomep/public-web`: correcto después de retirar los bordes individuales de la retícula de colaboradores.
- `composer --working-dir=apps/api test`: 14 pruebas y 46 aserciones correctas después de incorporar el modelo y el flujo editorial de la portada; la prueba de esquema aplica y revierte la migración nueva en SQLite temporal.
- `npm run build --workspace=@olcomep/public-web`: correcto con la portada compartida, consumo público y respaldo local.
- `npm run build --workspace=@olcomep/admin-web`: correcto con el editor, carga y vista previa responsive de la portada.
- `php apps/api/spark migrate --all`: migración `CreateContentManagement` aplicada correctamente en MariaDB local después de levantar XAMPP; `PublicContentSeeder` registró la portada y vinculó su imagen inicial mediante `media_file_id`.
- Verificación real en `GET /api/v1/site/home`: portada publicada con revisión 1; la imagen se entregó desde `/api/v1/media/{uuid}` como `image/png`, HTTP 200 y 109 603 bytes.
- `composer --working-dir=apps/api test`: 21 pruebas y 53 aserciones correctas después de extraer y cubrir el validador JWT de Microsoft; no quedaron pruebas omitidas.
- `npm run build --workspace=@olcomep/admin-web`: correcto después de integrar `@azure/msal-browser` y `@azure/msal-react`.
- `npm run build --workspace=@olcomep/public-web`: correcto después de permitir adquisición asíncrona de tokens en el cliente API compartido; la vista pública continúa sin depender de MSAL.
- `composer --working-dir=apps/api test`: 25 pruebas y 60 aserciones correctas después de incorporar roles locales, creación jerárquica y protección del último Master.
- `npm run build --workspace=@olcomep/admin-web`: correcto después de incorporar el perfil autorizado y el módulo de gestión de usuarios.
- `php apps/api/spark migrate --all`: migración `CreateAdminUsers` aplicada correctamente en MariaDB local.
- `BootstrapMasterSeeder` ejecutado dos veces de forma idempotente: existe exactamente un Master activo inicial, configurado mediante el `.env` privado, pendiente únicamente de vincular su `oid` en el primer inicio de sesión Microsoft.

Verificaciones del 17-09-2026:

- `composer --working-dir=apps/api test`: 25 pruebas y 60 aserciones correctas.
- `npm run build`: correctos los builds de `public-web` y `admin-web` después de configurar localmente el tenant institucional.
- Microsoft Entra confirmó la identidad MEP, pero rechazó la creación de registros por falta de permisos de la cuenta; no se creó ni modificó ninguna aplicación del tenant.
- La SPA administrativa rechaza marcadores de plantilla e identificadores Entra inválidos antes de iniciar una redirección a Microsoft.
- Las vistas pública y administrativa publican explícitamente `favicon.ico`, evitando solicitudes 404 del navegador en desarrollo.
- Vite reserva estrictamente `5173` para `public-web` y `5174` para `admin-web`; si el puerto correspondiente está ocupado, el servidor informa el conflicto en lugar de cambiar de puerto o intercambiar las aplicaciones.
- Los archivos privados `.env.production` de API y administración fueron revisados sin exponer valores y excluidos explícitamente de Git. Sus valores de identidad se copiaron a `apps/api/.env.development` y `apps/admin-web/.env.development`, conservando las URLs, puertos y base de datos locales; las cuatro configuraciones privadas permanecen ignoradas por Git.
- Los fallos de inicialización de MSAL ya no se ocultan: la pantalla y la consola muestran un código seguro de diagnóstico sin registrar identificadores ni tokens.
- La prueba interactiva llegó a Microsoft, que respondió `invalid_client` antes de emitir un token o contactar la API. La base local conserva un único usuario Master activo, todavía sin `entra_oid` ni primer inicio de sesión registrado.

Diagnóstico del 18-09-2026:

- Los Client ID y Tenant ID locales tienen formato válido y coinciden literalmente con sus archivos privados de producción.
- El bloqueo local se aisló al scope real `api.read`: la SPA lo rechazaba por exigir de forma rígida `access_as_user`, mientras la API privada esperaba incorrectamente `User.Read` de Microsoft Graph.
- El contrato, las plantillas y la configuración privada de la API quedaron alineados con `api://<API_CLIENT_ID>/api.read`; queda pendiente repetir el flujo interactivo después de reiniciar los servicios.
- `npm run build --workspace=@olcomep/admin-web`: correcto después de permitir el nombre de scope delegado configurado.
- `composer --working-dir=apps/api test`: 25 pruebas y 60 aserciones correctas con el scope privado alineado.
- La vista previa administrativa incluye su propia copia del activo de respaldo de la portada y ya no intenta obtenerlo desde `localhost:5173` cuando la vista pública está apagada.
- La sesión administrativa estabiliza la cuenta mediante `homeAccountId`; las adquisiciones silenciosas de MSAL ya no recrean periódicamente el cliente API ni alternan el estado `busy` de los botones.
- `npm run build --workspace=@olcomep/admin-web`: correcto después de estabilizar la identidad de sesión y las dependencias de carga.
- El inicio de sesión real alcanzó las rutas administrativas y reveló advertencias `DEPRECATED` de PHP 8.2 por propiedades dinámicas en `IncomingRequest`; el contexto de autenticación fue extraído a un servicio tipado que se reinicia en cada solicitud.
- `composer --working-dir=apps/api test`: 26 pruebas y 69 aserciones correctas después de incorporar y cubrir el contexto de autenticación por solicitud y retirar la comprobación heredada del nombre `.env`.
- Los archivos privados locales fueron renombrados a `.env.development`; Git confirmó que las configuraciones de desarrollo y producción permanecen ignoradas. `php apps/api/spark env` informó el ambiente `development` mediante el cargador nuevo.
- `npm run build --workspace=@olcomep/admin-web`: correcto después de adoptar la convención por ambiente.
- `PublicContentSeeder` registró idempotentemente `olcomep-introduction` en la base local; `GET /api/v1/site/home` confirmó las publicaciones `hero` y `olcomep-introduction`.
- `composer --working-dir=apps/api test`: 27 pruebas y 73 aserciones correctas con el ciclo de borrador y publicación de “Conoce OLCOMEP”.
- `npm run build --workspace=@olcomep/public-web` y `npm run build --workspace=@olcomep/admin-web`: correctos con el componente compartido y el selector de secciones editoriales.
- `PublicContentSeeder` registró idempotentemente `calendar`; el endpoint público confirmó tres secciones y 12 actividades publicadas.
- `composer --working-dir=apps/api test`: 28 pruebas y 76 aserciones correctas con el contrato estructurado del calendario.
- Los builds de `public-web` y `admin-web` finalizaron correctamente después de compartir el componente de calendario entre ambas superficies.
- El editor del calendario permite agregar, eliminar y reordenar actividades sin un máximo funcional fijo; también admite publicar una lista vacía con estado público explícito.
- `composer --working-dir=apps/api test`: 29 pruebas y 78 aserciones correctas después de cubrir altas, bajas, orden y calendario vacío.
- Los builds de `public-web` y `admin-web` finalizaron correctamente con los controles dinámicos del cronograma.
- La migración `CreateContentRevisionMedia` fue aplicada en MariaDB local y permite múltiples logotipos trazables por revisión editorial.
- `PublicContentSeeder` registró `partners`, importó los cinco logotipos universitarios y conservó el patrocinador textual; el endpoint público confirmó cuatro secciones, cinco colaboradores y un patrocinador.
- `composer --working-dir=apps/api test`: 30 pruebas y 85 aserciones correctas, incluida aplicación/reversión de la migración y conservación de logotipos entre publicación y borrador.
- Los builds de `public-web` y `admin-web` finalizaron correctamente con el componente compartido y las listas administrativas dinámicas.
- `PublicContentSeeder` registró idempotentemente `about`; el endpoint público confirmó cinco secciones, seis hitos y dos párrafos introductorios.
- `composer --working-dir=apps/api test`: 31 pruebas y 88 aserciones correctas con altas, bajas y orden de la historia institucional.
- Los builds de `public-web` y `admin-web` finalizaron correctamente con el componente compartido de “Acerca de nosotros”.
- `AGENTS.md` exige desde esta iteración una spec individual previa para cada sección editorial y su actualización obligatoria ante cualquier cambio funcional; las ocho secciones vigentes cuentan con archivo propio en `specs/features/004-content-management/sections/`.
- `PublicContentSeeder` registró `general-information`; el endpoint público confirmó seis secciones, cuatro rutas informativas y cuatro preguntas frecuentes.
- `composer --working-dir=apps/api test`: 32 pruebas y 91 aserciones correctas con edición dinámica de rutas y preguntas.
- Los builds de `public-web` y `admin-web` finalizaron correctamente con el componente compartido de Información general.
- `PublicContentSeeder` registra `regional-coordinations` sin duplicar en la base los contactos institucionales de respaldo; la primera publicación administrativa persiste el directorio editado dentro de su revisión.
- `composer --working-dir=apps/api test`: 33 pruebas y 95 aserciones correctas con altas, bajas, orden, correos normalizados y ciclo de publicación del directorio regional.
- Los builds de `public-web` y `admin-web` finalizaron correctamente con el componente regional compartido; el build administrativo mantiene únicamente la advertencia no bloqueante por un chunk superior a 500 kB.
- `PublicContentSeeder` registró idempotentemente `current-edition` e importó la imagen promocional heredada como medio principal de la revisión.
- `composer --working-dir=apps/api test`: 34 pruebas y 100 aserciones correctas con documentos dinámicos, enlaces internos/HTTP(S), conservación de imagen y publicación de Edición vigente.
- Los builds de `public-web` y `admin-web` finalizaron correctamente con el componente compartido de Edición vigente; permanece la advertencia no bloqueante sobre el tamaño del bundle administrativo.

Verificaciones y mejoras del 21-09-2026:

- `git fetch --prune origin` y la comparación con el upstream confirmaron `0` commits adelantados y `0` atrasados en `devUlate` antes de iniciar la iteración.
- La API, la vista pública y la administración respondieron localmente en `3600`, `5173` y `5174`; salud y contenido público devolvieron HTTP 200.
- La inspección pública confirmó un solo `h1`, ausencia de IDs duplicados, imágenes con alternativa y controles accesibles del carrusel; a 320 px no presentó desbordamiento horizontal.
- La administración alcanzó correctamente la pantalla de acceso institucional, pero la validación autenticada continúa pendiente porque no había una sesión MEP activa y no se automatizaron credenciales.
- Los módulos de contenido y usuarios se cargan ahora de forma diferida. El chunk inicial administrativo bajó de 521,24 kB a 444,77 kB; `ContentEditor` y `UserManagement` se generan como chunks independientes y desapareció la advertencia de 500 kB.
- `npm run build`: correctos los builds de `public-web` y `admin-web`.
- `composer --working-dir=apps/api test`: 34 pruebas y 100 aserciones correctas.
- `php apps/api/spark migrate:status`: las nueve migraciones versionadas aparecen aplicadas en la base local, incluida `CreateContentRevisionMedia` en el lote 5.
- La estrategia coordinada de respaldo, restauración y persistencia de base y `writable/uploads` quedó documentada en `docs/development/backup-restore-media.md`.
- La futura sección editorial “Contacto” cuenta con especificación individual previa en `specs/features/004-content-management/sections/contact.md`; su implementación permanece pendiente.
- La validación en 768 y 1280 px no encontró desbordamiento horizontal, IDs duplicados, imágenes sin `alt`, controles sin nombre ni fallos automáticos de contraste AA. El enlace de salto conserva foco visible, pero después de activarlo el foco termina en `body`; cuatro enlaces tienen menos de 44 px de alto visual.
- La prueba integral confirmó salud `ok`, ocho secciones publicadas, 15 diapositivas, cero eventos —estado vacío esperado—, 15 medios JPEG con HTTP 200 y ambas SPA con HTTP 200.
- `scripts/verify-backup-restore.ps1` creó un volcado, verificó 23 archivos por SHA-256, restauró una base MariaDB aislada, comparó ocho tablas críticas y eliminó los recursos temporales con resultado correcto.
- Los builds con `--mode production` finalizaron correctamente y CodeIgniter reconoció el ambiente `production`.
- La preparación productiva permanece bloqueada porque `app.baseURL`, `api.allowedOrigins` y `VITE_API_URL` privados todavía apuntan a destinos locales, y no existe evidencia versionada del montaje persistente de `writable/uploads` en la infraestructura final.
- El entorno automatizado permitió revisar el árbol de accesibilidad y la navegación por teclado, pero no dispone de un lector de pantalla real; la prueba manual con NVDA, Narrador o equivalente continúa pendiente.
- El informe completo quedó registrado en `docs/validation/2026-09-21-preproduction-validation.md`.
- La regla editorial quedó formalizada: guardar solo reemplaza el borrador; publicar es la única operación que cambia la respuesta pública, supersede la publicación anterior y promueve el borrador completo —contenido y medios— dentro de una transacción. `composer --working-dir=apps/api test` confirmó 34 pruebas y 108 aserciones; la sincronización automática de páginas abiertas se mantiene como el siguiente paso independiente.
- La vista pública centraliza ahora la consulta y combinación de las ocho publicaciones mediante `usePublishedSiteContent`; `HomePage` consume un único estado estructurado, conserva respaldos locales y el último contenido válido ante errores, y dispone de una operación `refresh` reutilizable para la sincronización posterior. `npm run build` compiló correctamente ambas SPA y las 34 pruebas de API conservaron sus 108 aserciones correctas.
- `GET /api/v1/site/home` expone una versión global de publicación y un `ETag` fuerte; el cliente revalida con `If-None-Match` y conserva su estado ante respuestas `304`. Guardar un borrador no modifica la versión pública. La verificación local confirmó HTTP 200 con ocho secciones, versión y `ETag`, seguido de HTTP 304 sin cuerpo para el identificador vigente; los builds finalizaron correctamente y la API alcanzó 34 pruebas con 110 aserciones.
- Las páginas públicas abiertas revalidan las ocho secciones editoriales al recuperar foco, al volver visibles y cada 30 segundos mientras permanecen visibles. El intervalo se pausa en segundo plano, las solicitudes concurrentes se deduplican y los errores conservan el último contenido válido. Los builds de ambas SPA y las 34 pruebas con 110 aserciones finalizaron correctamente; carrusel y galería todavía requieren extender este mismo patrón.
- Los medios publicados usan URLs con UUID, `ETag` por SHA-256 y `Cache-Control: public, max-age=31536000, immutable`. Un reemplazo genera una URL nueva y los archivos exclusivos de borradores permanecen fuera del acceso anónimo hasta publicar la revisión completa. La comprobación HTTP confirmó las mismas cabeceras en respuestas 200 y 304 sin cuerpo; ambas SPA compilaron y la API alcanzó 35 pruebas con 112 aserciones.
- El carrusel, la lista de eventos y el detalle seleccionado exponen versión y `ETag`, y la vista pública los revalida al recuperar foco o visibilidad y cada 30 segundos mientras la pestaña permanece visible. Las respuestas sin cambios usan HTTP 304 sin cuerpo; las actualizaciones preservan la diapositiva y el evento seleccionados cuando siguen publicados. La comprobación HTTP real confirmó el ciclo 200/304 y `Cache-Control: public, max-age=0, must-revalidate` para carrusel y eventos; `npm run build` compiló ambas SPA y `composer --working-dir=apps/api test` finalizó con 35 pruebas y 112 aserciones.
- La paridad del carrusel administrable quedó aprobada: sus 15 medios públicos coinciden por SHA-256 con las 15 fotografías heredadas, y todos cuentan con identificador único, texto alternativo y URL controlada. Se retiraron únicamente las copias sin referencias de `apps/public-web/public/assets/legacy/gallery`; el seeder de instalaciones nuevas toma ahora los originales preservados en `app/img`. `app/`, cuadernillos y documentos históricos permanecen intactos. El build público finalizó correctamente y la API conservó 35 pruebas y 112 aserciones correctas.
- “Contacto” es la novena sección editorial: textos, persona o unidad, cargo, teléfonos, correos y recursos adicionales cuentan con borrador y publicación independiente. La API normaliza correos, valida teléfonos y destinos, la vista pública y la previsualización comparten el componente y los créditos permanecen protegidos. El seeder local confirmó nueve secciones publicadas; ambas SPA compilaron y la API alcanzó 36 pruebas con 116 aserciones.
- La política de caché productiva quedó empaquetada en ambas SPA: `index.html` y las rutas virtuales exigen revalidación, los activos públicos sin hash se revalidan y los JS/CSS con hash usan caché inmutable de un año. Vite copió las reglas Apache a ambos `dist`; el verificador confirmó dos recursos compilados en la vista pública y cuatro en administración. Una prueba HTTP real mediante Apache devolvió `no-cache, must-revalidate` para HTML y `public, max-age=31536000, immutable` para los bundles, conservando HTTP 200 en una ruta interna de la SPA. La política de JSON editorial e imágenes UUID permanece alineada y está documentada en `docs/development/production-cache-policy.md`.
- El paso 10 de aceptación se ejecutó hasta el límite de la sesión disponible. La vista pública abrió correctamente y la auditoría en 320, 768 y 1280 px no encontró desbordamiento, controles pequeños, IDs duplicados, saltos de encabezado, imágenes sin alternativa ni controles sin nombre. Ambas SPA compilaron, la API finalizó 36 pruebas con 116 aserciones y la caché empaquetada pasó su verificación. El recorrido real guardar borrador → publicar → actualización abierta y la interrupción/restauración controlada de la API permanecen pendientes: la administración solo presenta “Acceso institucional” porque no existe una sesión MEP autorizada. La evidencia detallada está en `docs/validation/2026-09-21-step-10-acceptance.md`.
- La documentación de API se consolidó desde tres contratos fragmentados en una fuente canónica OpenAPI 3.1 con 31 operaciones y esquemas estructurados para las nueve secciones editoriales. El portal protegido por ambiente, las guías técnicas, la sincronización SHA-256 y la auditoría automática de rutas quedaron cubiertos por pruebas. La selección de entorno también preserva la precedencia de `CI_ENVIRONMENT` del proceso para impedir que un archivo privado rebaje accidentalmente producción a desarrollo. La prueba HTTP real confirmó 200 para portal, CSS y contrato; el inventario productivo confirmó cero rutas `/docs`. `composer --working-dir=apps/api verify` finalizó correctamente con 42 pruebas, 143 aserciones y el contrato sincronizado.
- `AGENTS.md` establece como regla bloqueante que todo cambio observable de la API actualice conjuntamente especificaciones y Markdown, el OpenAPI canónico, su copia generada, ejemplos y pruebas. `composer --working-dir=apps/api verify` pasa a ser la comprobación obligatoria antes de cerrar cualquier cambio de API o preparar su commit.
- Las tarjetas de Coordinaciones regionales reservan un retrato 5:7 por asesor y muestran una silueta accesible cuando no existe fotografía. Cada contacto cuenta con clave estable; administración permite cargar, reemplazar y retirar JPEG, PNG o WebP mediante un borrador, y la publicación genera URLs UUID inmutables. Los medios exclusivos del borrador se recuperan con token desde `GET /api/v1/admin/media/{uuid}` y `private, no-store`, sin abrir su acceso público. Se importaron y verificaron por SHA-256 14 PNG, se retiraron de `recursos-pendientes` y se publicó explícitamente la revisión regional; las 14 URLs públicas respondieron HTTP 200 como `image/png`. `asesorHeredia.png` permanece pendiente porque la región tiene dos contactos y el archivo no identifica inequívocamente a la persona. El catálogo editorial inicial incluye ahora las 27 regiones. Los builds de ambas SPA finalizaron correctamente y `composer --working-dir=apps/api verify` alcanzó 43 pruebas y 149 aserciones.
- El directorio de Coordinaciones regionales muestra ahora una tarjeta independiente por asesor dentro de un carrusel manual sin reproducción automática. Conserva el buscador visible, filtra por región, persona o correo, reinicia la posición al cambiar el criterio y comunica el total de asesorías y regiones coincidentes. La composición muestra continuidad en móvil, dos tarjetas en tableta y tres en escritorio; admite toque, trackpad, flechas y teclado, mantiene focos visibles y elimina el desplazamiento animado con `prefers-reduced-motion`.
- En la portada principal, los textos de ambos botones permanecen editables, pero sus destinos son estructurales y protegidos: `#edicion-vigente` para la acción principal y `#olimpiadas` para la secundaria. Administración ya no presenta campos para modificarlos y la API restablece ambos valores oficiales al guardar, incluso si una solicitud manual intenta sustituirlos. La prueba focalizada confirmó 14 aserciones y `composer --working-dir=apps/api verify` finalizó con 43 pruebas, 153 aserciones y OpenAPI sincronizado.
- El calendario ya no expone “Destino del manual” como texto editable. Administración permite seleccionar un PDF real de hasta 16 MB, abrirlo o descargarlo en la vista previa y conservarlo al guardar sin reemplazo. El archivo recibe UUID, se relaciona con la revisión mediante `calendar-manual`, permanece privado durante el borrador y solo responde públicamente al publicar; la vista pública ofrece acciones separadas para abrir y descargar y conserva el documento institucional incluido en código como respaldo. OpenAPI documenta el multipart, sus metadatos de lectura y `?download=1`; `composer --working-dir=apps/api verify` finalizó con 44 pruebas, 163 aserciones y el contrato sincronizado. Por indicación de la iteración no se generaron builds de las SPA.
- El portal `/docs` dejó de depender de `unpkg.com`: Swagger UI 5.17.14, su licencia y aviso se sirven desde la API con tipos MIME explícitos. Se corrigió además el YAML inválido ocasionado por `{key}` sin comillas en la descripción de fotografías regionales. La comprobación real en `http://localhost:3600/docs/` mostró la referencia OpenAPI 3.1 completa, incluidos medios, gestión editorial y `EditorialDraftInput`; `composer --working-dir=apps/api verify` finalizó con 44 pruebas, 170 aserciones y el contrato sincronizado.

Verificación del 29-10-2026:

- La primera etapa del modo visual administrativo incorporó el lienzo completo de las nueve secciones editoriales sin modificar contratos de API ni las capacidades existentes de guardado y publicación.
- `npm run build --workspace=@olcomep/admin-web` finalizó correctamente: 1 748 módulos transformados, chunk diferido de `ContentEditor` de 94,06 kB y bundle inicial de 446,04 kB. No se ejecutaron builds de superficies no afectadas.
- La segunda etapa añadió selección contextual de las nueve secciones e inspector lateral accesible. El build administrativo focalizado volvió a finalizar correctamente con 1 748 módulos, `ContentEditor` de 96,31 kB y bundle inicial estable en 446,04 kB.
- La tercera etapa incorporó la barra persistente de borrador y publicación, con detección de cambios locales y archivos pendientes, estados textuales accesibles y bloqueo preventivo de publicaciones desactualizadas. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 748 módulos, `ContentEditor` de 97,64 kB y bundle inicial estable en 446,04 kB; no se compilaron superficies no afectadas.
- La cuarta etapa añadió protección contra pérdida de cambios al seleccionar otra sección, abrir otro módulo, cerrar sesión, recargar o cerrar la pestaña. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 748 módulos, `ContentEditor` de 98,24 kB y bundle inicial de 446,55 kB; no se compilaron superficies no afectadas.
- La quinta etapa completó la navegación responsive y por teclado de las secciones, el desplazamiento sincronizado del lienzo y el foco inicial seguro de las confirmaciones. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 748 módulos, `ContentEditor` de 99,35 kB y bundle inicial de 446,57 kB; no se compilaron superficies no afectadas.
- La sexta etapa incorporó el panorama editorial global y estados textuales por sección en el selector móvil y las pestañas de escritorio. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 748 módulos, `ContentEditor` de 99,98 kB y bundle inicial de 446,57 kB; no se compilaron superficies no afectadas.
- La decisión visual final sustituyó las pestañas de sección y el inspector lateral por una copia pública a ancho completo con modal contextual. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 748 módulos, `ContentEditor` de 98,26 kB y bundle inicial de 446,57 kB. La comprobación local alcanzó correctamente la pantalla de acceso de `admin-web`; la validación visual posterior al inicio de sesión permanece pendiente de una sesión MEP autorizada.
- La copia editorial integró el carrusel y la galería en sus posiciones públicas, eliminó la navegación por módulos, incorporó habilitación u ocultamiento contextual de eventos y movió “Usuarios” a la barra de sesión exclusiva de Master. `npm run build --workspace=@olcomep/admin-web` finalizó correctamente con 1 748 módulos, `ContentEditor` de 101,37 kB y bundle inicial de 447,69 kB. La API restringe ahora las tres operaciones de usuarios a Master; OpenAPI se regeneró y `composer --working-dir=apps/api verify` confirmó 44 pruebas, 169 aserciones y correspondencia exacta del contrato con las rutas `/api/v1`. No se compilaron superficies frontend no afectadas.
- La simulación móvil/escritorio fue retirada del flujo editorial para evitar confundirla con una decisión de edición; la copia pública usa ahora exclusivamente el ancho real disponible. Las specs trasladan la comprobación de 768 y 1280 px a la validación técnica.
- “Edición vigente” administra ahora sus documentos oficiales mediante carga PDF en lugar de campos manuales de formato, icono y destino. El editor solicita el año, muestra el nombre y tamaño del archivo actual y permite abrirlo, descargarlo o reemplazarlo. La API valida PDF de hasta 16 MB, almacena cada archivo con UUID bajo `sections/current-edition/{año}`, conserva la relación por revisión y mantiene un reemplazo privado hasta publicar; los destinos incluidos históricamente siguen funcionando como compatibilidad. El contrato OpenAPI canónico y su copia pública quedaron sincronizados. El build de `admin-web` finalizó con 1 748 módulos y `ContentEditor` de 102,02 kB; `composer --working-dir=apps/api verify` confirmó 45 pruebas, 178 aserciones y correspondencia exacta con las rutas `/api/v1`.
- La plantilla de inscripción masiva de “Edición vigente” dejó de exponer un destino editable y se administra como un único XLSX por revisión: puede subirse, sustituirse o retirarse, conserva la versión pública mientras el cambio sea borrador y mantiene las relaciones históricas al publicar. La validación comprueba extensión, firma ZIP y estructura mínima XLSX sin depender de `ZipArchive`; el archivo se almacena con UUID bajo el año editorial. El formulario quedó organizado en cinco capítulos numerados —información principal, inscripción, documentos, plantilla y promoción— con descripciones y divisores semánticos. Los builds de `admin-web` y `public-web` finalizaron correctamente; `composer --working-dir=apps/api verify` confirmó 46 pruebas, 185 aserciones y OpenAPI sincronizado.

Verificación del 03-11-2026:

- Se incorporaron `resource-booklets`, `site-header` y `site-footer` al catálogo editorial con borrador y publicación independientes. El generador conserva 13 ediciones y 124 materiales (12 de 2025, 85 históricos y 27 interactivos), y prepara las imágenes decorativas para la copia administrativa.
- `npm run build --workspace=@olcomep/public-web` y `npm run build --workspace=@olcomep/admin-web` finalizaron correctamente con 1 611 y 1 752 módulos transformados, respectivamente.
- `php apps/api/spark docs:sync` regeneró la copia pública de OpenAPI. Con `CI_ENVIRONMENT=testing`, `composer --working-dir=apps/api verify` confirmó 50 pruebas, 198 aserciones y correspondencia exacta entre OpenAPI y las rutas `/api/v1`.
- El ambiente local restringe el acceso de procesos PHP a dependencias y archivos `.env` en ejecución ordinaria; la verificación de Composer se ejecutó con acceso autorizado a dependencias locales y entorno de pruebas, sin leer ni mostrar secretos. La aceptación administrativa con cuenta MEP sigue pendiente.
- El submenú de Información se verificó en el navegador local a 320, 1280 y 1600 px: cuatro destinos internos, regreso de foco con Escape, cierre tras seleccionar, anclas existentes y ausencia de desbordamiento horizontal. Se retiró el enlace principal duplicado de Calendario; las publicaciones previas se filtran en el cliente.
- Tras ese ajuste, los builds de `public-web` y `admin-web` finalizaron con 1 611 y 1 752 módulos transformados. `php apps/api/spark docs:sync` regeneró el contrato público y `composer --working-dir=apps/api verify` confirmó 52 pruebas, 204 aserciones y OpenAPI sincronizado con `/api/v1`.
- «Cómo participar» en el submenú lleva ahora directamente a `#edicion-vigente`; se retiró su tarjeta de Información general. La API oculta la tarjeta en revisiones anteriores y rechaza volver a crearla en borradores. Ambos builds finalizaron con 1 611 y 1 752 módulos transformados; `docs:sync` actualizó OpenAPI y `composer --working-dir=apps/api verify` confirmó 53 pruebas, 209 aserciones y correspondencia exacta con `/api/v1`. En el navegador local se comprobó el destino `#edicion-vigente` y que Información general muestra solo Reglamento, Calendario y Preguntas frecuentes.
- «Reglamento» en el submenú toma ahora el PDF de la revisión publicada de Edición vigente y usa una pestaña nueva. La tarjeta intermedia se retiró también de respuestas públicas y administrativas antiguas; la API rechaza recrearla. Los builds de `public-web` y `admin-web` finalizaron con 1 611 y 1 752 módulos; `docs:sync` regeneró OpenAPI y `composer --working-dir=apps/api verify` confirmó 53 pruebas, 210 aserciones y correspondencia exacta con `/api/v1`. En el navegador local se comprobó que Información general conserva solo Calendario y Preguntas frecuentes y que el enlace de Reglamento apunta al PDF 2026 con `target="_blank"` y `rel="noopener noreferrer"`.
- Se retiró el bloque público «Orientación para participar / Información general» completo. Preguntas frecuentes conserva su ancla y edición bajo la clave histórica `general-information`; el editor y las respuestas de la API exponen solo antetítulo, título y preguntas, aunque las revisiones antiguas tengan tarjetas. El destino estructural del elemento Información se normaliza a `#preguntas-frecuentes`. Calendario permanece únicamente en el submenú, sin enlace principal duplicado. Los builds de `public-web` y `admin-web` finalizaron con 1 611 y 1 752 módulos; `docs:sync` regeneró OpenAPI y `composer --working-dir=apps/api verify` confirmó 53 pruebas, 210 aserciones y correspondencia exacta con `/api/v1`. El navegador local confirmó ausencia de `#informacion-general`, presencia de `#preguntas-frecuentes` y Calendario solo en el submenú.
- Se reforzó la retirada de Calendario como enlace principal: el cliente y el componente compartido filtran tanto la clave `calendario` como cualquier enlace heredado a `#calendario`; la API rechaza ambos en nuevos borradores. Calendario continúa en el submenú de Información. Los builds de `public-web` y `admin-web` finalizaron con 1 611 y 1 752 módulos; `docs:sync` regeneró OpenAPI y `composer --working-dir=apps/api verify` confirmó 54 pruebas, 212 aserciones y correspondencia exacta con `/api/v1`.
- «Acerca» se movió entre «Galería» y «Contacto» en valores predeterminados, publicaciones previas y borradores del Header, conservando `#acerca-de-nosotros` y los demás destinos. Los builds de `public-web` y `admin-web` finalizaron con 1 611 y 1 752 módulos; `docs:sync` regeneró OpenAPI y `composer --working-dir=apps/api verify` confirmó 55 pruebas, 215 aserciones y correspondencia exacta con `/api/v1`. El navegador local confirmó el orden Galería → Acerca → Contacto y sus anclas.
- Estado final de la iteración antes del commit: doce secciones editoriales publicables, incluidos Recursos y cuadernillos, Header y Footer. La navegación de Información tiene cuatro opciones directas; el bloque de Información general se retiró y la clave histórica conserva únicamente Preguntas frecuentes. Calendario aparece solo en el submenú y Acerca ocupa su nueva posición. Se revisaron las especificaciones de secciones, criterios, tareas, contrato canónico y copia generada de OpenAPI, guía de API y documentación de créditos. La aceptación real con sesión MEP y la prueba controlada de interrupción/restauración de API siguen pendientes.

Verificación del 05-11-2026:

- La colección vigente de cuadernillos filtra por rol: seis enlaces PDF de Estudiantes y seis de Docentes en 2025, sin selector de año. Archivo histórico conserva su selector de edición y rol. El navegador local confirmó ausencia de desbordamiento a 320 y 1280 px.
- El administrador permite agregar una edición PDF posterior con materiales de ambos roles. Una prueba de servicio guardó y publicó una edición de prueba de 2026, confirmó que la publicación vigente no cambió antes de publicar y que los doce registros de 2025 conservaron todos sus campos y destinos. No se trasladaron ni cargaron archivos reales.
- `npm run build --workspace=@olcomep/public-web` y `npm run build --workspace=@olcomep/admin-web` finalizaron correctamente con 1 611 y 1 752 módulos transformados. `composer --working-dir=apps/api verify` confirmó 56 pruebas, 220 aserciones y OpenAPI sincronizado con las rutas `/api/v1`; el contrato no cambió en esta iteración.
- El selector de la colección vigente incluye ahora Todos como opción inicial, además de Estudiantes y Docentes. Tras el ajuste, los builds de la vista pública y administrativa volvieron a finalizar correctamente con 1 611 y 1 752 módulos transformados; `git diff --check` no encontró errores. No se modificó el contrato de la API.
- La comprobación en navegador corresponde a los filtros por rol antes de agregar Todos. La comprobación visual de Todos quedó pendiente porque el navegador integrado no estuvo disponible.

## 9. Regla de commits y sincronización

- Formato obligatorio: `DD-MM-YYYY Descripción amplia en español`.
- La fecha debe coincidir con la fecha local actual.
- No se permiten prefijos `feat:`, `fix:`, `docs:` o similares antes de la fecha.
- El hook `.githooks/commit-msg` se activa mediante `core.hooksPath=.githooks`.
- Nunca se debe utilizar `--no-verify`.
- Después de cada commit se debe comprobar `git log -1 --pretty=%s`.
- Antes de preparar cualquier commit solicitado, se debe revisar y actualizar este archivo con todo el estado vigente de la iteración.
- Antes de sincronizar, ejecutar `git fetch`, revisar el upstream y comparar adelantos y atrasos.

El estado exacto de archivos pendientes debe obtenerse siempre mediante `git status`; este documento no mantiene una lista estática de cambios sin confirmar.

## 10. Riesgos y pendientes recomendados

1. Validar con una sesión MEP autorizada el ciclo editorial de las once secciones editables, incluyendo recursos, Footer, contacto, carga de logotipos, cronología, preguntas frecuentes, directorio regional y Edición vigente.
2. Corregir el destino de foco del enlace de salto, ampliar las áreas táctiles señaladas y validar manualmente con lector de pantalla real y una herramienta especializada de contraste.
3. Mantener la inscripción externa y no activar las tablas reservadas sin una nueva decisión aprobada.
4. Definir el proceso oficial de resultados, puntajes, medallas y premiación antes de modelarlo.
5. Validar la vista pública con lector de pantalla real y herramienta especializada de contraste antes de producción.
6. Aprobar institucionalmente retención, ubicación externa, cifrado y responsables de los respaldos; el procedimiento y el ensayo local ya están verificados.
7. Sustituir los destinos locales de la configuración privada de producción y definir el montaje persistente de `writable/uploads` antes de desplegar.
8. Mantener este archivo actualizado después de cada iteración importante.

## 11. Próximo paso recomendado

Iniciar sesión con una identidad MEP autorizada y validar el flujo real de las once secciones editables. Completar la inspección visual móvil y escritorio de los tres bloques incorporados el 03-11-2026 y los ajustes de accesibilidad pendientes antes de producción.

## 12. Prompt para retomar con Codex

```text
Continúa el proyecto OLCOMEP.

Lee completamente AGENTS.md y specs/estadoProyecto.md. Después revisa la especificación relacionada con la tarea solicitada y los archivos reales involucrados.

Repositorio:
https://github.com/producciongespro/olimpiadas_matematicas.git

Rama de trabajo:
devUlate

Antes de modificar archivos, ejecuta git fetch, revisa el estado del repositorio, la relación con origin/devUlate, las migraciones, las rutas, las pruebas y la configuración local disponible. No expongas secretos, datos personales ni archivos .env. Continúa desde el estado registrado sin repetir trabajo terminado y respeta el formato obligatorio de commits DD-MM-YYYY.
```
