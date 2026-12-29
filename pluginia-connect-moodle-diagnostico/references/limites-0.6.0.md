# Límites y valores de fábrica de Pluginia Connect: versión 0.6.0-dev

Verificados leyendo el código de la versión 0.6.0-dev el 29-12-2026, sobre la revisión de la 0.5.1-dev del 28-12-2026. La 0.6.0 añade dos ajustes apagados de fábrica y los valores fijos del aviso de fin de conexión, de la fila de tareas de «Diagnostics» y de «Check course dates»; no cambia ningún límite ni valor de fábrica anterior. Los ajustes de «Settings» y sus intervalos no cambian en la 0.4.0, la 0.4.1, la 0.5.0 ni la 0.5.1; la 0.5.0 añadió los límites fijos de la conexión de construcción y la 0.5.1 no cambia ningún límite ni valor de fábrica. Lo único que cambia en la 0.5.1 respecto a plazos: una conexión deja de mostrarse como activa en el momento en que se cumple su duración máxima, sin esperar a la limpieza de cada hora. Los nombres entre comillas son los de la pantalla (en inglés). Manual: https://claude.ai/artifact/XSFJRPaBcavfAJyFBo7K2Y

## Cómo interpretar los valores
Distinguir tres clases:
- Límites ajustables en «Settings»: se pueden bajar, nunca subir por encima del máximo indicado. Si se escribe un valor fuera del intervalo, la página responde «Enter a whole number between … and ….» y no lo guarda.
- Límites fijos del plugin: no tienen ajuste.
- Límites de la pasarela: los fija el servicio (en marcha desde el 24-11-2026, gratuito por ahora); se citan según la documentación del proyecto y pueden cambiar.
«Por conexión» significa por cada asistente conectado por cada persona: dos personas, o dos asistentes de la misma persona, no comparten contador. La conexión estándar, la ampliada, la completa y la de construcción de una misma persona son conexiones distintas y tampoco lo comparten, salvo el tope diario de destinatarios de mensajes por persona.
Los contadores van por ventanas de reloj (el minuto, la hora o el día en curso del servidor), no por los últimos 60 segundos. Cuentan todas las llamadas autenticadas, también las rechazadas.

## Estado de fábrica al instalar
| Elemento | De fábrica |
|---|---|
| «Enable the connector» | Apagado |
| «Read-only mode» | Apagado |
| «Allow direct connections» | Apagado |
| «Allow the Pluginia Connect gateway» | Apagado (se enciende al registrar el sitio) |
| Perfil «Student» | Apagado |
| Perfil «Teacher» | Encendido |
| Perfil «Manager» | Encendido |
| Perfil «Administrator» | Apagado |
| Las 22 acciones que leen de la primera versión (conexión estándar) | Encendidas para sus perfiles |
| Las 13 acciones que leen añadidas en la 0.3.0 | Apagadas para todos los perfiles, también al actualizar |
| Las 21 acciones que leen y la de cambio añadidas a la conexión estándar en la 0.4.0 | Apagadas para todos los perfiles, también al actualizar |
| La casilla «Student» de las tres acciones de lectura de foros (nueva en la 0.4.0) | Apagada |
| Las 68 acciones de la conexión ampliada (41 que leen y 27 que cambian algo) | Apagadas para todos los perfiles |
| Las 11 acciones que cambian algo anteriores a la 0.4.0 | Apagadas para todos los perfiles |
| Las 15 acciones de la conexión de construcción (5 que leen y 10 que cambian algo; 14 nuevas en la 0.5.0 y «Check course dates» en la 0.6.0) | Apagadas para todos los perfiles, también al actualizar |
| Las acciones de los plugins de Pluginia | Apagadas para todos los perfiles |
| Casillas de «Additional areas» al conectar | Sin marcar, salvo las que la persona ya concedió a esa aplicación en una conexión activa del mismo tipo (estándar, ampliada, completa o de construcción) y, por la pasarela, al mismo asistente. Sin conexión activa (0.6.0): las de la última conexión que terminó, solo si la cerró el propio sitio y hace menos de 30 días |
| Nivel de acceso propuesto al conectar | «Read only» |
| «Permissions an assistant asks for when it connects» | «Everything switched on in this site (recommended)» |
| «Include hidden courses» | Apagado |
| «Who may receive email addresses of other users» | «Teacher profile and above» |
| «Leave the person's name out of the connection details» (0.6.0) | Apagado, también al actualizar: el nombre se envía como hasta ahora |
| «Allow return addresses on the own computer» | Apagado |
| «Allow assistants to register on their own» | Encendido |
| «Accept assistants identified by a metadata document» | Encendido |
| «Revoke connections when the password changes» | Encendido |
| «Warn before a connection ends» (0.6.0) | Apagado, también al actualizar: no se avisa a nadie |
| «Keep network addresses» | Encendido |
| «Microsoft 365 Copilot Cowork» | «Read, and changes approved on this site» |

## Caducidades de la conexión
Los tres primeros ajustes se escriben en segundos.
| Concepto | Ajuste | De fábrica | Mínimo y máximo |
|---|---|---|---|
| Vida de la credencial de acceso | «Access token lifetime» | 3.600 s (1 hora) | 300 s (5 minutos) a 3.600 s (1 hora) |
| Tiempo sin uso tras el que hay que volver a conectar | «Connection idle time» | 2.592.000 s (30 días) | 3.600 s (1 hora) a 7.776.000 s (90 días) |
| Duración máxima de la conexión | «Connection lifetime» | 15.552.000 s (180 días) | 86.400 s (1 día) a 31.536.000 s (365 días) |
| Código que se entrega al pulsar «Allow» | Fijo | 60 segundos, un solo uso | — |
| Margen para repetir una renovación por fallo de red | Fijo | 30 segundos | — |
| Conexiones revocadas guardadas como constancia | Fijo | 30 días | — |
| Aplicaciones registradas que nadie usa | Fijo | Se eliminan a los 30 días | — |
| Recuerdo de los perfiles disponibles de una persona | Fijo | 10 minutos como máximo; se recalcula en el acto al cambiar roles, permisos de un rol, cohortes o ajustes | — |
| Conexión sin uso durante más que «Connection idle time» (0.6.0) | Fijo | Deja de aparecer como activa en ese momento; la limpieza la cierra en su siguiente pasada (cada hora) | — |
| Aviso antes de que una conexión termine (0.6.0; solo con «Warn before a connection ends» encendido) | Fijo | 7 días antes del fin, por fecha final o por falta de uso (del que llega antes); una vez por conexión y fecha de fin; un solo intento. Por falta de uso, solo tras 7 días enteros sin uso. Nunca de una conexión sustituida por otra más nueva de la misma persona, aplicación, tipo de conexión y asistente | — |
| Espera antes de cerrar una conexión que se quedó sin credenciales (0.6.0) | Fijo | 1 minuto | — |
| Avisos de fin de conexión por pasada de la tarea | Fijo | 200; el resto, en la pasada siguiente (cada hora) | — |
| Conexiones de las que no se avisa | Fijo | Las que duran 7 días o menos (por «Connection lifetime» o «Connection idle time» de 7 días o menos), las de cuentas suspendidas o borradas y todas mientras el conector esté apagado | — |
El asistente renueva la credencial de acceso por su cuenta; la persona no nota nada. Ninguna credencial dura más allá de la duración máxima de la conexión.
Los valores nuevos se aplican a las conexiones y renovaciones posteriores al cambio.

## Límites de uso por conexión
| Límite | Ajuste | De fábrica | Mínimo y máximo |
|---|---|---|---|
| Lecturas por minuto | «Read calls per minute» | 60 | 1 a 60 |
| Lecturas por día | «Read calls per day» | 2.000 | 1 a 2.000 |
| Cambios por minuto | «Changes per minute» | 10 | 1 a 10 |
| Cambios por día | «Changes per day» | 200 | 1 a 200 |
| Registros de otras personas por hora | «Records of other people per hour» | 1.000 | 1 a 1.000 |
| Destinatarios de mensajes por día y conexión | Fijo | 200 | — |
| Destinatarios de mensajes por día y persona, sumando todas sus conexiones (nuevo en la 0.4.0) | Fijo | 200 | — |
| Publicaciones en foros por día | «Forum posts per day» | 20 | 1 a 20 |
| Días por consulta de registros (actividad del curso, participación, actividad del sitio, vistas por actividad, uso de la IA) | «Days per log query» | 31 | 1 a 31 |
De fábrica todos están ya en su máximo, salvo el tamaño de la respuesta.
Mensajes que recibe el asistente: «This connection has published its N forum posts for today. Try again tomorrow.»; «The period may cover at most N days on this site. Ask for a shorter period.»; «Too many requests. Try again in N seconds.»; «This connection has reached its hourly limit of records about other people. Try again in N seconds.»; «This connection can message 200 recipients per day and has N left today.»; «Your account can message 200 recipients per day and has N left today.»; «The daily number of message recipients has been reached.»
El límite por hora de registros de otras personas afecta a participantes, entregas, libro de calificaciones, informes de finalización, participantes inactivos, búsqueda de usuarios, registro de actividad (cada evento de otra persona), participación, resultados de cuestionarios, entregas vencidas, debates y mensajes de foros, filas de informes personalizados y de informes del sitio (cada fila cuenta), y a las acciones de la 0.4.0 que listan a otras personas, y a los cambios cuya descripción nombra a personas. Al alcanzarlo se lanza un evento.
Los límites de lectura y de cambios son exactos también con llamadas simultáneas: cada llamada se cuenta de una en una.
Las llamadas de una misma conexión que devuelven datos de otras personas se atienden de una en una. Si una espera más de 10 segundos a la anterior, responde límite alcanzado con reintento a los 5 segundos: «Another request of this connection is still reading records about other people. Try again in 5 seconds.»
Si los contadores no están disponibles, las llamadas se rechazan.

## Tamaños
Extracto de la salida de una tarea fallida: 2.000 caracteres como máximo, con el final de la salida. Comprobaciones del sitio: dejan de lanzarse a los 15 segundos de la llamada; las restantes salen como no ejecutadas.

| Límite | Ajuste | De fábrica | Mínimo y máximo |
|---|---|---|---|
| Elementos por llamada | «Items per page» | 50 | 1 a 50 |
| Caracteres por respuesta | «Answer size» | 48.000 | 2.000 a 60.000 |
| Usuarios por acción en lote (matricular, suspender o reactivar matrículas) | «Users per bulk action» | 50 | 1 a 50 |
| Destinatarios por mensaje | «Recipients per message» | 50 | 1 a 50 |
Valores fijos:
| Concepto | Valor |
|---|---|
| Elementos devueltos si el asistente no pide un número | 20 (10 en avisos; 50 en progreso del curso) |
| Cada texto escrito por personas dentro de una respuesta | 4.000 caracteres; el resto se corta y se marca |
| «Search courses» | Considera 200 coincidencias como máximo |
| «Find users» | Texto de al menos 3 caracteres; 20 resultados como máximo, sin forma de listar a todos |
| «Get course grade summary» | 60 elementos de calificación como máximo |
| «List submissions to grade» | Examina hasta 2.000 entregas; si el curso es mayor avisa de que el examen fue parcial |
| «List upcoming deadlines» | 14 días de fábrica; máximo 180 |
| «List inactive participants» | 14 días de fábrica; máximo 365 |
| Asunto y texto de un aviso | 255 y 4.000 caracteres |
| Comentario de una calificación | 4.000 caracteres |
| Nombre completo y nombre corto de un curso nuevo | 254 y 100 caracteres |
| Tamaño de una petición al conector | 256 KB; 4 MB solo para acciones de construcción en la conexión de construcción y en la completa |
| Acciones por conexión | 71 como máximo en la estándar (68 más las de los plugins de Pluginia, hoy 3), en la ampliada (68) y en la de construcción (15; 14 hasta la 0.5.1). La completa (desde la 0.4.1) es la excepción: las de las tres, 151 en Moodle 5.3 y 150 en 4.5, más las de los plugins de Pluginia (hasta 154) |
| «List my calendar events» | Periodo de 62 días como máximo (fijo, no depende de «Days per log query») |
| «List my quiz attempts» | Los 50 intentos más recientes |
| «Get gradebook matrix» | 10 alumnos por página si el asistente no pide otro número (50 como máximo) |
| «Search glossary» | Texto de búsqueda de 100 caracteres como máximo |
| «Get feedback analysis» en una encuesta anónima | Sin respuestas si hay menos de 2 en los grupos que ve el docente |
| «Get configuration change log» | Últimos 365 días como máximo si se pide un periodo |
| «Create custom report» | Nombre de 255 caracteres y 20 columnas como máximo; sin destinatarios, programación, condiciones ni filtros |
| «Send message to cohort» | 50 destinatarios como máximo (fijo, no depende de «Recipients per message»); una cohorte mayor se rechaza entera |
| Mensajes de «Send message to cohort», «Reply in my conversation» y «Post site announcement» | 4.000 caracteres; el asunto del aviso, 255 |
| Nombre de un grupo, un agrupamiento o una cohorte nuevos; su descripción | 254 y 2.000 caracteres |
| «Create course event» | Nombre de 255 caracteres, descripción de 2.000, duración de 10.080 minutos (7 días) como máximo, sin repeticiones |
| «Add student note» | 2.000 caracteres |
| «Update user profile fields» | Departamento e institución de 255 caracteres, ciudad de 120, país como código de dos letras |

## Conexión de construcción de cursos (nueva en la 0.5.0)
Todos fijos: no tienen ajuste. Un plan que pasa de uno se rechaza entero al validarlo o al pedir aplicarlo, con el lugar exacto y el motivo.
| Concepto | Valor |
|---|---|
| Tamaño de una petición con una acción de construcción, en la conexión de construcción y en la completa | 4 MB (4.194.304 bytes). Cualquier otra petición, en cualquier conexión: 256 KB. Mensajes: «The request body is larger than 4 MB.» y «The request body is larger than 256 KB.» |
| Contenido de un plan o de una llamada de construcción | 2 MB (2.097.152 bytes): «… the plan is larger than 2097152 bytes; split it and build the rest with the individual tools.»; en una acción suelta, «The arguments are larger than 2097152 bytes…» |
| Secciones por plan | 60 |
| Métodos de matriculación por plan | 10 |
| Actividades por plan | 400 |
| Preguntas por plan o por llamada a «Add quiz questions» | 1.000 |
| Cada texto con formato (resumen, descripción, contenido, capítulo, página) | 200.000 caracteres |
| Errores devueltos por una validación | 50 como máximo |
| Actividades descritas con detalle en la página de aprobación | 40; con más, una línea por actividad |
| Nombre de una actividad; número de identificación | 255 y 100 caracteres |
| Libro | 100 capítulos |
| Consulta | De 2 a 50 opciones |
| Encuesta (feedback) | 100 preguntas |
| Glosario | 200 entradas; 20 alias por entrada |
| Lección | 100 páginas de contenido; 10 botones por página |
| Tarea | 50 tipos de archivo aceptados |
| URL | 2.048 caracteres |
| Preguntas de opción, respuesta corta o numérica | De 1 a 20 respuestas |
| Preguntas de emparejamiento | De 2 a 20 parejas, más 10 respuestas de relleno |
| Puntuación de una pregunta | 100 como máximo |
| Condiciones de una restricción de acceso (actividades o grupos) | 50; la nota mínima, en porcentaje de 0 a 100 |
| Actividades dentro de una subsección | 100 |
| Nombre de una categoría de calificación | 255 caracteres |
| Mensaje de bienvenida de la auto-matriculación | 5.000 caracteres |
| Versiones mínimas de los plugins de Pluginia para ofrecer sus tipos | AI Roleplay 1.2.0, AI Viva 1.4.0, Peer Review Studio 1.1.0, AI Live Session 1.1.0, Decision Arena 0.9.0; complementos: Forumia 1.9.0 y AI Tutor 1.9.0 |
El servidor web tiene que admitir peticiones de 4 MB para que llegue un plan grande. Valores de fábrica que lo impiden: nginx, client_max_body_size de 1 MB; Apache, LimitRequestBody si alguien lo ha bajado; PHP, post_max_size por debajo de 4M (el valor de fábrica de PHP, 8M, basta); proxys, balanceadores, redes de distribución y cortafuegos de aplicaciones web, cada uno con su propio límite. Si el servidor rechaza la petición, Moodle no llega a verla: el asistente recibe un error sin explicación del conector y no queda fila en «Audit report». «Diagnostics» no lo comprueba.

## Cambios pendientes
| Concepto | Valor |
|---|---|
| Código de la confirmación en dos pasos | 5 minutos, un solo uso |
| Cambio en espera de aprobación en el sitio | 15 minutos |
| Cambios en espera por conexión (confirmaciones sin terminar y aprobaciones juntas) | 5 |
| Resultado guardado de un cambio resuelto | 1 día |
| Recuerdo de una clave de repetición | 1 día |
Ninguno es ajustable. Cada conexión (estándar, ampliada, completa o de construcción) cuenta por separado sus cambios en espera. Un plan de curso entero es un solo cambio en espera. Mensaje al llegar al tope: «This connection already has 5 changes waiting. Complete or let them expire before requesting more.»

## Auditoría y páginas
| Concepto | Ajuste | De fábrica | Mínimo y máximo |
|---|---|---|---|
| Conservación del registro de llamadas | «Keep the record of calls for» | 180 días | 30 a 730 días |
| Llamadas propias visibles en «My AI connections» | Fijo | Las últimas 50 | — |
| Filas por página en «Audit report» | Fijo | 100 | — |
| Filas por página en «Connections» | Fijo | 50 | — |

## Protección de las direcciones del conector
Fijos, por dirección de red de origen salvo que se indique:
| Punto | Límite |
|---|---|
| Llamadas al conector, antes de identificarse | 600 por minuto |
| Canje y renovación de credenciales | 120 por minuto; además 20 identificaciones fallidas de la aplicación por minuto, por aplicación y dirección (un código o una credencial de renovación rechazados no cuentan) |
| Registro de aplicaciones por sí mismas | 10 por hora; entre 1 y 10 direcciones de retorno por aplicación |
| Descarga de documentos de metadatos de aplicaciones | 10 por minuto; documento de 64 KB como máximo; 5 segundos; un fallo se recuerda 5 minutos |
| Verificación del sitio durante el registro en la pasarela | 10 por minuto; solo responde durante 10 minutos mientras hay un registro en curso |
Mensajes: «Too many requests from this address. Try again in a minute.»; «Too many requests. Try again in a minute.»; «Too many registrations from this address.»

## Diagnóstico y tareas
| Concepto | Valor |
|---|---|
| «Cron» en «Diagnostics» | Error si cron no ha arrancado en los últimos 10 minutos o nunca |
| Comprobaciones en que el sitio se llama a sí mismo | 5 segundos de espera |
| Llamadas del sitio a la pasarela | 5 segundos para conectar, 30 en total |
| «Remove expired codes, tokens and pending changes» | Cada hora |
| «Remove old records of calls» | Una vez al día |
| «Warn before connections end» (0.6.0) | Cada hora; no hace nada con el ajuste apagado |
| «Scheduled tasks of the connector» en «Diagnostics» (0.6.0) | Aviso si una tarea del conector está desactivada, falló en su última ejecución o lleva sin ejecutarse más de 3 horas (las de cada hora) o más de 2 días y 1 hora (la diaria). A una tarea que nunca se ha ejecutado se le da ese mismo margen desde la instalación o la última actualización del plugin; mientras tanto la fila sigue en «OK» y la nombra («These have not run yet, which is normal for a while after the plugin is installed or updated») |
| «Check course dates» (0.6.0): desplazamiento que se puede pedir | Entre 3660 días hacia atrás y 3660 hacia delante |
| «Check course dates»: fechas por página | 50 como máximo; primero las que cierran algo |

## Pasarela (en servicio, gratuita por ahora)
Según la documentación del proyecto, no verificable en el plugin: 120 llamadas por minuto y 10 conexiones por persona y sitio; la undécima conexión cierra la más antigua. Ofrece tres conexiones: la estándar (https://connect.pluginia.es/mcp), la ampliada (https://connect.pluginia.es/mcp/extended) y la completa (https://connect.pluginia.es/mcp/full, desde el 01-12-2026). La de construcción (https://connect.pluginia.es/mcp/build) todavía no está en servicio. En la versión de la pasarela preparada para ella, cada petición admite 256 KB como máximo, menos que los 4 MB del modo directo: un plan grande no pasaría por la pasarela.

## Direcciones y listas de fábrica
- «Allowed return addresses»: https://claude.ai/api/mcp/auth_callback y https://chatgpt.com/connector_platform_oauth_redirect. Coincidencia exacta, carácter a carácter, sin comodines.
- «Trusted domains for metadata documents»: claude.ai, chatgpt.com y connect.pluginia.es. Si la lista se deja vacía se acepta cualquier dominio con HTTPS, lo que no se recomienda.
- «Assistants that can work unattended»: copilot-cowork, que no se puede quitar.
- Pasarela: https://connect.pluginia.es
