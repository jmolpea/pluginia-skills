# Ajustes y pruebas antes de escalar

## Regla de intervención
Buscar primero la solución en lo que el cliente puede cambiar. Cambiar una sola cosa cada vez y anotar el resultado real.
La versión 0.6.0-dev es alfa: todas las pruebas se hacen en un sitio de pruebas con datos inventados, nunca con alumnos reales.
No ampliar roles, encender perfiles ni activar acciones de cambio para «hacer desaparecer» un rechazo sin saber antes qué capa lo produjo (columna «Reason» de «Audit report»).
Avisar de que lo que el asistente lee sale del sitio hacia el proveedor del asistente, que lo trata con sus propias condiciones, y de que cada prueba cuenta en los límites de la conexión.
Tras cualquier cambio en el servidor web, volver a ejecutar «Diagnostics».

## Qué puede ajustar el cliente
| Ámbito | Ajuste | Efecto esperado |
|---|---|---|
| Servidor | HTTPS, cabecera Authorization, argumentos de ruta, cron, sodium, reloj, almacén compartido de contadores | Que los asistentes puedan encontrar el sitio, identificarse y que los límites y caducidades funcionen |
| Servidor | Regla de reescritura en la raíz del dominio (manual) | Que un asistente que solo mira la raíz encuentre los metadatos en modo directo |
| Servidor | Tamaño de petición admitido (nginx, Apache, PHP, proxy, cortafuegos de aplicaciones) de al menos 4 MB | Que lleguen los planes de curso grandes de la conexión de construcción |
| Sitio | «Enable the connector», «Allow direct connections» | Encender, o parar todo |
| Sitio | «Read-only mode» | Parar todos los cambios sin cortar las lecturas |
| Sitio | Perfiles permitidos, administradores autorizados, «Excluded cohorts» | Quién puede conectar y con qué tope |
| Sitio | «Allowed categories», «Excluded categories», «Excluded courses», «Include hidden courses» | Qué cursos alcanza el conector |
| Sitio | «Who may receive email addresses of other users», campos de perfil | Qué datos personales se devuelven |
| Sitio | «Permissions an assistant asks for when it connects» | Qué grupos de permisos pide el asistente al conectarse: todo lo encendido (de fábrica) o solo la lectura básica |
| Sitio | «Allowed return addresses», registro propio, documentos de metadatos y dominios de confianza, direcciones en el propio ordenador | Qué aplicaciones pueden conectar en modo directo |
| Sitio | Caducidades de credencial, de inactividad y de duración; revocar al cambiar la contraseña | Cuánto dura una conexión |
| Sitio | Límites de llamadas, registros por hora, tamaños | Solo a la baja |
| Sitio | «Keep the record of calls for», «Keep network addresses» | Conservación de la auditoría |
| Sitio | «Actions by profile»: casillas y paso adicional | Qué acciones existen para cada perfil, en cada conexión, y con qué garantía se aplican los cambios |
| Sitio | «Connections»: desconectar una conexión, un usuario o una aplicación | Cortar accesos concretos |
| Roles | Los siete permisos del plugin y los permisos propios de Moodle de cada operación | Quién conecta, con qué perfil, quién puede pedir cambios y dónde |
| Curso | Visibilidad, grupos, foro de avisos, matrícula manual, ajustes de las tareas | Lo que cada acción puede leer o cambiar |
| Sitio | Módulos de actividad, formatos de curso, métodos de matriculación y papelera de reciclaje activados; plugins de Pluginia en su versión mínima | Qué tipos y métodos ofrece la conexión de construcción |
| Usuario | Conexión estándar, ampliada, completa o de construcción (dirección que pone en el asistente); perfil, nivel de acceso y áreas al conectar; desconectar y volver a conectar | El tope de esa conexión |
| Usuario | Preferencias de notificación | Recibir o no los avisos de conexión y de aprobación |
| Sitio | Mensajería y salidas de notificación de Moodle | Que funcionen el envío de mensajes y las notificaciones |

## Lo que ningún ajuste cambia en la versión 0.6.0-dev
- El catálogo es cerrado: 68 acciones en la conexión estándar (más las de los plugins de Pluginia), 68 en la ampliada y 15 en la de construcción, 71 como máximo por conexión salvo la completa. No se pueden añadir acciones, mover una de conexión, ni hacer que el asistente actúe sobre otros plugins o sobre el contenido de los archivos. Las preguntas de un cuestionario solo se pueden añadir, con la conexión de construcción; nunca leer, cambiar ni quitar.
- No se pueden borrar cursos, usuarios, matrículas, calificaciones ni datos de alumnos desde el asistente, ni dar de baja una matrícula (solo suspenderla o reactivarla), ni retirar un aviso o un mensaje ya enviados. «Delete built item» solo borra lo que creó el conector y nadie ha usado.
- La conexión de construcción no sube archivos, no crea Archivo, Carpeta, SCORM, H5P ni paquetes IMS, no da roles distintos de estudiante con los métodos de matriculación, no añade preguntas a un cuestionario ya intentado y aplica cada plan todo o nada. Sus topes (60 secciones, 400 actividades, 1.000 preguntas, 200.000 caracteres por texto, 2 MB de contenido, 4 MB por petición) son fijos.
- Todo se ejecuta y se registra como la persona conectada; ninguna acción actúa en nombre de otro usuario ni asigna roles.
- Ningún cambio se aplica a la primera. El paso adicional se puede endurecer, no suavizar; la suspensión o reactivación de una matrícula y la de una cuenta, todos los cambios de la conexión ampliada y, en la de construcción, aplicar un plan, añadir o cambiar un método de matriculación y borrar, exigen siempre aprobación en el sitio.
- Los máximos de los límites no se pueden superar. Los 200 destinatarios de mensajes por día y conexión (y por persona), los 50 de un mensaje a una cohorte, los 5 cambios en espera, los 5 minutos del código de confirmación y los 15 minutos de la aprobación son fijos.
- Copilot Cowork no conecta en modo directo y todos sus cambios exigen aprobación.
- La pasarela está en servicio, es gratuita por ahora y ofrece la estándar, la ampliada y la completa, pero todavía no la de construcción (ni sus acciones por la completa). Pluginia Connect todavía no figura en los directorios de los asistentes, la única conexión real comprobada por la pasarela es la de ChatGPT con la conexión estándar (30-11-2026) y ni la ampliada ni la de construcción las ha usado todavía ningún asistente real.
- En el directorio de ChatGPT se ofrecerá la conexión completa (enviada a revisión el 01-12-2026); en otros asistentes, la ampliada y la de construcción se añaden a mano como conectores aparte, donde el asistente lo permita.
- Ni la conexión ampliada ni la de construcción tienen interruptor propio ni se distinguen en «Connections» ni en «Actions by profile».
- «Diagnostics» no comprueba el tamaño de petición que admite el servidor web.
- Con «Include hidden courses» apagado o el alcance limitado, los informes personalizados solo cubren usuarios.
- La interfaz está solo en inglés.
- Los textos con hoja de estilo propia o con partes superpuestas se retienen enteros.
- Los cursos nuevos («Create course» o un plan de curso) nacen ocultos; las fechas de una tarea se mueven, no se quitan; las tareas con rúbrica o guía de evaluación no se califican desde el asistente.
- Para cambiar el perfil o el nivel de acceso de una conexión hay que desconectar y volver a conectar.
- No hay pantalla con el consumo de límites en curso; se deduce del informe de auditoría.
- «Leave the person's name out of the connection details» (0.6.0) solo vacía el nombre en la respuesta de «Get connection info»: el nombre de la persona puede seguir saliendo en otras respuestas de las que forma parte (una lista de participantes, un mensaje de foro). No hace anónima la conexión.
- «Check course dates» (0.6.0, piloto) solo informa: no cambia ninguna fecha, no mira fechas de apertura, excepciones por usuario o grupo, matrículas individuales, el calificador ni el calendario, y de los tipos de actividad solo conoce las fechas de tarea, cuestionario, consulta, encuesta, foro, taller y lección. No distingue una fecha heredada de una copia de una que se cerró a propósito. Solo nombra la acción que cambia una fecha si esa conexión puede usarla en ese momento.
- «Warn before a connection ends» (0.6.0) avisa unos siete días antes y una vez por conexión y fecha de fin; el plazo de siete días y el tope de 200 avisos por pasada no son ajustables. Por falta de uso solo avisa tras una semana entera sin uso (con un «Connection idle time» de menos de dos semanas, con menos margen; con una semana o menos, nunca), y no avisa de una conexión que la persona ya sustituyó al volver a conectar. No alarga ninguna conexión.
- Una conexión sin uso durante más que «Connection idle time» no se puede recuperar: hay que conectar de nuevo. Desde la 0.6.0 además deja de aparecer como activa y se cierra sola.
Explicarlo con claridad y, si es un requisito del cliente, prepararlo como petición de mejora al mantenedor.

## Entorno de prueba recomendado
1. Un sitio de pruebas con HTTPS público y «Diagnostics» sin errores.
2. Una categoría de pruebas indicada en «Allowed categories», con un curso visible que tenga foro de avisos, una tarea con calificación en puntos y al menos una entrega.
3. Tres cuentas inventadas: un profesor con edición, un profesor sin edición y un alumno, matriculados en ese curso. Una cuenta de gestor en la categoría si se van a probar matrículas.
4. Conector y modo directo encendidos; acciones de cambio apagadas al empezar.
5. Tener abiertas «Audit report» y, con la cuenta de prueba, «My AI connections».
6. Para probar la conexión de construcción: «Include hidden courses» encendido, un curso de prueba vacío en la categoría de pruebas donde el profesor con edición imparte, y el servidor preparado para peticiones de 4 MB.
La forma de añadir el conector en cada asistente no consta en esta documentación: seguir la ayuda del proveedor y el manual.

## Pruebas controladas
| Prueba | Cambio único | Resultado esperado |
|---|---|---|
| Servidor | Ejecutar «Diagnostics» | Ninguna fila en «Error»; «Connector state» en «OK» |
| Conexión básica | El profesor con edición conecta con perfil «Teacher» y «Read only» | Página de consentimiento con sus acciones; notificación de conexión nueva; fila en «Connected assistants» |
| Lectura | Pedir «List my courses» | Fila con resultado ok en la auditoría; solo cursos dentro del alcance |
| Perfil | Conectar con la cuenta de alumno con el perfil de alumno apagado | «None of the connection profiles enabled on this site applies to your account…» |
| Alcance | Excluir el curso en «Excluded courses» y repetir una lectura | «This course is not available through the connector.» o curso no encontrado |
| Curso oculto | Ocultar el curso con «Include hidden courses» apagado | El curso deja de aparecer; encendiendo el ajuste, vuelve |
| Acción apagada | Apagar una acción de lectura para «Teacher» | Desaparece para esa conexión; si se llama: «Your site administrator has disabled this action.» |
| Solo lectura | Encender «Set activity visibility» para «Teacher» y pedir ocultar una actividad con la conexión «Read only» | La acción no figura entre las del asistente; si aun así la llama: «This connection is read-only. Reconnect and choose 'Read and changes' to allow it.» |
| Confirmación en dos pasos | Reconectar con «Read and changes» y repetir | Primero una descripción del cambio sin aplicar nada (confirmation_required); al confirmar, cambio aplicado y resultado ok |
| Aprobación en el sitio | Poner «Approval on this site» en esa acción y repetir | approval_pending; notificación; el cambio aparece en «Changes waiting for your approval»; al pulsar «Approve», «The change was applied.» |
| Rechazo | Repetir y pulsar «Reject» | «The change was rejected. Nothing was changed.» |
| Caducidad de la aprobación | Repetir y esperar más de 15 minutos | «This request expired without being approved. Nothing was changed.» |
| Permiso de cambios | Conectar con el profesor sin edición | No se ofrece «Read and changes» |
| Permisos anunciados | Con «Set activity visibility» encendida para «Teacher», conectar el asistente con el profesor con edición; repetir con «Permissions an assistant asks for when it connects» en «Basic reading only» | Con el valor de fábrica, la página de consentimiento ofrece «Read and changes» y la acción; con «Basic reading only», solo «Read only» y la misma lista en todos los perfiles |
| Sin acciones de cambio | Con todas las acciones de cambio apagadas, conectar con el profesor con edición | No se ofrece «Read and changes»; al encender una para «Teacher» y volver a conectar, sí |
| Modo de solo lectura | Encender «Read-only mode» | Los cambios responden «Changes through the connector are disabled on this site.» |
| Desconexión | «Disconnect» en «My AI connections» | El asistente pierde el acceso en el acto |
| Contraseña | Cambiar la contraseña de la cuenta de prueba | La conexión desaparece de «Connected assistants» |
| Conexión ampliada | Encender para «Teacher» una acción de la ampliada (por ejemplo «Create group») y conectar el asistente a la dirección de la ampliada con «Read and changes» y el área «Groups» | La página de consentimiento dice «Extended connection…»; la acción solo aparece en esa conexión; al pedirla, approval_pending siempre; en «My AI connections», dos filas si también está la estándar |
| Acción de la otra conexión | Pedir «Create group» por la conexión estándar | «This action does not exist.» |
| Construcción: lectura | Encender para «Teacher» las cuatro de lectura de construcción; el profesor con edición conecta a la dirección de construcción con «Read only» y «Course building»; pedir «List activity types» y «Get course structure» del curso de prueba | La página de consentimiento dice «Course-building connection…»; tipos del sitio y estructura del curso; filas ok en la auditoría |
| Construcción: plan pequeño | Encender «Apply course plan» para «Teacher», reconectar con «Read and changes» y pedir un plan de dos secciones con una página y un cuestionario de tres preguntas | «Validate course plan» sin errores; al aplicar, approval_pending; la página de aprobación muestra la estructura y «Warnings»; al aprobar, todo creado de una vez |
| Construcción: todo o nada | Pedir un plan con un error deliberado (por ejemplo, 61 secciones) | Rechazo con la ruta y el motivo; no se crea nada |
| Construcción: curso oculto | Con el curso de prueba oculto, apagar «Include hidden courses» y pedir «Get course structure» | «This course is not available through the connector.»; al encenderlo, vuelve |
| Construcción: plan grande | Un plan de más de 256 KB | Con el servidor preparado, llega; si no, error sin fila en la auditoría (límite del servidor web) |
| Construcción: borrar | Encender «Delete built item»; pedir borrar una actividad creada por el plan y otra creada a mano | La primera queda pendiente de aprobación y se borra al aprobar; la segunda se rechaza: «… was not created by this connection…» |
| Parada general | Apagar «Enable the connector» | «The connector is switched off on this site.»; al encender de nuevo, las conexiones no revocadas vuelven a servir |

## Registro de prueba
| Ensayo | Cambio único | Configuración (modo, asistente, perfil, nivel de acceso, acción) | Estado | Resultado observado («Outcome», «Reason», mensaje) | Conclusión |
|---|---|---|---|---|---|
Estados permitidos: diseñado; pendiente de ejecutar; ejecutado en Moodle; no resuelto; resuelto en las condiciones probadas.

## Cómo parar, de lo más estrecho a lo más amplio
| Qué se quiere parar | Cómo |
|---|---|
| Una conexión, un usuario o una aplicación | «Connections» › «Disconnect», «All of this user» o «All of this application» |
| Una acción | «Actions by profile» › apagar su casilla |
| La conexión ampliada | Apagar todas sus acciones en «Actions by profile» (sin ninguna encendida no ofrece nada) |
| La construcción de cursos | Apagar sus 15 acciones en «Actions by profile»; los planes ya pendientes se rechazan o se dejan caducar en la página de aprobación |
| Todos los cambios | «Read-only mode» |
| Un asistente que trabaja sin supervisión | «Assistants» › «Read only» o «Blocked» |
| La pasarela | Apagar «Allow the Pluginia Connect gateway» o retirar el sitio |
| Todo | Apagar «Enable the connector» |
| Todo, y revocar todas las conexiones | Orden de emergencia de línea de comandos descrita en el manual |

## Cuándo escalar al mantenedor
Cuando un comportamiento contradiga esta documentación tras una prueba limpia, cuando un plan de curso falle al aplicarse sin un motivo claro, cuando aparezca «Unexpected error. Quote request ID …» de forma repetida, cuando un asistente concreto no logre conectar con «Diagnostics» sin errores, o cuando el requisito del cliente choque con algo que ningún ajuste cambia. Incluir: versiones de Moodle y del plugin, servidor web, modo, asistente, perfil y nivel de acceso, pasos, mensaje literal, «Request ID», filas de «Diagnostics» que no estén en «OK», registro de pruebas, síntoma residual y criterio de aceptación. Contacto: julio@rsmax.es. Fallos de seguridad: security@pluginia.es.
