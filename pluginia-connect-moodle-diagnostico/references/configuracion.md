# Configuración de Pluginia Connect (versión 0.6.0-dev)

Nombres tal como aparecen en Moodle. El plugin solo trae la interfaz en inglés; la traducción entre paréntesis es orientativa y no aparece en pantalla. Revisado el 29-12-2026. La 0.6.0 añade dos ajustes de «Settings», los dos apagados de fábrica al instalar y al actualizar («Leave the person's name out of the connection details» en «Scope» y «Warn before a connection ends» en «Sign-in and tokens»), una tarea programada, una notificación, una acción de lectura apagada («Check course dates»), el botón «See what changes before saving» y la fila «Scheduled tasks of the connector» de «Diagnostics»; no cambia ni retira ningún ajuste ni permiso existente. Ni la 0.4.0, ni la 0.4.1, ni la 0.5.0 ni la 0.5.1 añadieron, cambiaron o retiraron ningún ajuste de «Settings», permiso, tarea ni notificación. La 0.5.1 añade solo avisos en pantalla: en «Settings» › «Profiles», un aviso amarillo mientras el perfil de administrador esté permitido y la lista de administradores autorizados esté vacía (cualquier administrador del sitio puede usarlo; cambia tras guardar), y en «Actions by profile», bajo cada título, cuántas acciones hay y cuántas están encendidas para algún perfil. En las versiones anteriores, lo nuevo son las conexiones ampliada, completa y de construcción, las acciones nuevas de «Actions by profile» y las áreas de la página de consentimiento. Manual de configuración: https://claude.ai/artifact/XSFJRPaBcavfAJyFBo7K2Y

Dónde: Administración del sitio › Extensiones › Extensiones locales › Pluginia Connect. Seis páginas: «Settings», «Actions by profile», «Gateway registration», «Diagnostics», «Connections» y «Audit report». Las cuatro primeras, solo administradores. La página «Settings» empieza con el enlace «Configuration manual» («Open the configuration manual of Pluginia Connect (opens in a new tab)»), que lleva al manual.

Orden recomendado en un sitio de pruebas: 1) «Diagnostics» sin errores; 2) perfiles y alcance; 3) «Actions by profile»; 4) «Enable the connector» y «Allow direct connections»; 5) conectar con una cuenta de prueba; 6) revisar «Audit report». Para construir cursos, además: servidor web preparado para peticiones de 4 MB, «Include hidden courses» encendido y las acciones de construcción encendidas (ver «Conexión de construcción» más abajo).

## «Settings» › «General»
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| «Enable the connector» (activar el conector) | Apagado | Interruptor principal. Apagado, todas las direcciones del conector responden que el servicio no está disponible y ningún asistente lee ni cambia nada. | Encenderlo al final, con todo lo demás decidido. Es también la parada general. |
| «Read-only mode» (modo de solo lectura) | Apagado | Bloquea todas las acciones que cambian algo, para todos. Tampoco se ofrece «Read and changes» al conectar. | Encenderlo si solo se quiere consulta, o para parar los cambios sin cortar las lecturas. |
| «Allow direct connections» (permitir conexiones directas) | Apagado | Los asistentes conectan directamente con el sitio, a cualquiera de las conexiones. Hoy es la única vía para la conexión de construcción. | Es el modo de la primera conexión real (Claude). |
| «Allow the Pluginia Connect gateway» (permitir la pasarela) | Apagado | Admite conexiones a través de la pasarela. Se enciende solo al registrar el sitio. Apagarlo corta la pasarela en el acto sin dar de baja el sitio. | No tocarlo a mano: se enciende al registrar el sitio. La pasarela está en servicio, es gratuita por ahora y ofrece la estándar, la ampliada y la completa, todavía sin la de construcción; ChatGPT se conectó por ella el 30-11-2026 con la conexión estándar. |
| «Notice shown before connecting» (aviso antes de conectar) | Vacío | Texto de la institución en la página de consentimiento. | Indicar qué cuentas de asistente se permiten (personales o de la organización). |
| «Privacy policy of the institution» (política de privacidad) | Vacío | Enlace en la página de consentimiento. | Rellenarlo. |

## «Settings» › «Profiles» (perfiles)
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| «Allow the student profile» | Apagado | Cualquier usuario con el permiso puede conectar para ver sus cursos, entregas, notas y progreso (y, si se encienden, su calendario, intentos, insignias, planes, foros y notificaciones). Encenderlo equivale a declarar que el sitio no se dirige a menores de 13 años y que la institución tiene base jurídica para ofrecerlo. | Decisión de la institución, no técnica. Combinarlo con «Excluded cohorts». |
| «Allow the teacher profile» | Encendido | Quien imparte un curso puede ver participantes, entregas y notas de sus cursos. | Mantener si se quiere uso docente. |
| «Allow the manager profile» | Encendido | Quien gestiona una categoría puede listar categorías, ver resúmenes de matrícula y buscar usuarios; si se encienden, informes personalizados (solo gestores de todo el sitio) y, en la conexión ampliada, cohortes, métodos de matriculación y solicitudes de curso. | Apagarlo si no se necesita. |
| «Allow the administrator profile» | Apagado | Los administradores del sitio pueden leer estado del sitio, tareas programadas y plugins instalados y, si se encienden, las acciones de administración de la conexión ampliada (cuentas, cron, actualizaciones, privacidad). | Encender solo si se va a usar. |
| «Administrators allowed to use the administrator profile» | Vacío | Identificadores de usuario, uno por línea. Vacío = todos los administradores del sitio. | Limitarlo a personas concretas. |
| «Excluded cohorts» (cohortes excluidas) | Vacío | Identificadores de cohorte, uno por línea. Sus miembros no pueden conectar, tengan los roles que tengan, y pierden las conexiones que tuvieran. | Usarlo, por ejemplo, para una cohorte de menores. |

## «Settings» › «Scope» (alcance)
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| «Allowed categories» | Vacío (todas) | Identificadores de categoría. Si hay alguno, el conector solo alcanza esas categorías y las que contienen. | En pruebas, limitar a una categoría de pruebas. |
| «Excluded categories» | Vacío | Esas categorías y todo su contenido quedan fuera, aunque estén en la lista de permitidas. | Para áreas sensibles. |
| «Excluded courses» | Vacío | Identificadores de curso fuera de alcance. | Para cursos concretos. |
| «Include hidden courses» | Apagado | Apagado, los cursos ocultos no se devuelven nunca, ni a quien puede verlos en el sitio. Apagado, o con categorías o cursos limitados, los informes personalizados solo se leen o crean sobre usuarios. | Encender si los docentes preparan cursos ocultos y quieren usar el asistente en ellos, y siempre que se use la conexión de construcción: el curso nuevo de un plan nace oculto y, con este ajuste apagado, queda fuera del alcance («This course is not available through the connector.»). |
| «Custom profile fields that may be returned» | Vacío (ninguno) | Nombres cortos de campos personalizados de perfil que se pueden devolver. En los informes, las columnas de los demás campos se retienen y no se pueden pedir al crear uno. | Dejar vacío salvo necesidad clara. |
| «Who may receive email addresses of other users» | «Teacher profile and above» | Perfil más bajo que puede recibir correos de otros: «Nobody», «Teacher profile and above», «Manager profile and above», «Administrator profile only». Además la persona necesita el permiso del sitio para ver campos de identidad. Vale también para las columnas de correo de los informes. | «Nobody» si no hace falta. |
| «Leave the person's name out of the connection details» (no enviar el nombre de la persona en los datos de la conexión; 0.6.0) | Apagado | Encendido, «Get connection info» devuelve vacío el nombre completo de quien conectó, hacia el asistente y por la pasarela. Apagado, lo devuelve, como hasta la 0.5.1. Solo afecta a esa respuesta: el nombre puede seguir saliendo en otras de las que forma parte (participantes, foros, conversaciones). La página de consentimiento dice cuál de los dos casos se aplica. | Encender si se quiere reducir los datos identificativos que salen sin que nadie los pida. No presentarlo como anonimato. |

## «Settings» › «Sign-in and tokens» (inicio de sesión y credenciales)
Se aplican a las conexiones directas.
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| «Allowed return addresses» | Las de Claude y ChatGPT | Direcciones exactas a las que un asistente puede devolver al usuario tras autorizar. Sin comodines. Quitar una detiene las conexiones de esa aplicación. | No añadir direcciones que no se hayan verificado con la documentación del proveedor. |
| «Allow return addresses on the own computer» | Apagado | Acepta direcciones de retorno en el propio ordenador, que usan asistentes de escritorio, de línea de comandos y herramientas de desarrollo. | Dejar apagado salvo necesidad: cualquier programa del ordenador podría recibir el inicio de sesión. |
| «Allow assistants to register on their own» | Encendido | El asistente se registra antes de que el usuario entre. Solo si todas sus direcciones de retorno están en la lista. | Mantener. |
| «Accept assistants identified by a metadata document» | Encendido | El asistente se identifica con la dirección de un documento que publica. Solo de los dominios de confianza. | Apagarlo si el servidor solo sale a internet por un proxy. |
| «Trusted domains for metadata documents» | claude.ai, chatgpt.com, connect.pluginia.es | Dominios aceptados. Vacío = cualquiera con HTTPS. | No dejar vacío. |
| «Permissions an assistant asks for when it connects» (permisos que pide un asistente al conectarse) | «Everything switched on in this site (recommended)» | Qué grupos de permisos anuncia el sitio a un asistente que conecta. Cada conexión (estándar, ampliada o de construcción) anuncia solo los de sus propias acciones; la completa, los de todas. Con el valor de fábrica, todos los que tienen al menos una acción encendida en «Actions by profile» para un perfil permitido, sin ninguno de cambio si «Read-only mode» está encendido. Con «Basic reading only: profile, courses and grades», solo esos tres. Claude pide exactamente lo anunciado y no vuelve a pedir más. Anunciar no concede: la página de consentimiento sigue recortando por perfil y nivel de acceso. | Mantener el valor de fábrica. Tras cambiarlo, o tras encender acciones nuevas, cada persona desconecta el asistente y lo conecta de nuevo. |
| «Access token lifetime» | 3600 | Segundos de validez de la credencial de acceso (300 a 3600). El asistente la renueva solo. | Mantener. |
| «Connection idle time» | 2592000 | Segundos sin uso tras los que hay que volver a conectar (30 días de fábrica). | Bajar en entornos sensibles. |
| «Connection lifetime» | 15552000 | Segundos tras los que hay que autorizar de nuevo (180 días de fábrica). | Bajar a 30 o 90 días si la política lo pide. |
| «Revoke connections when the password changes» | Encendido | Termina todas las conexiones de un usuario cuando cambia su contraseña. | Mantener. |
| «Warn before a connection ends» (avisar antes de que una conexión termine; 0.6.0) | Apagado | Encendido, la persona recibe una notificación de Moodle unos siete días antes de que su conexión termine, por fecha final o por falta de uso; dice cuál, la fecha y qué hacer. Una vez por conexión y fecha de fin. Lo envía una tarea de cada hora (necesita cron), como mucho 200 avisos por pasada. No avisa de conexiones que duran una semana o menos, ni a cuentas suspendidas o borradas, ni con el conector apagado, ni de una conexión que la persona ya sustituyó al volver a conectar el mismo asistente. Si los dos finales caen en esos siete días, avisa del que llega antes. Por falta de uso solo avisa tras una semana entera sin uso: con un «Connection idle time» de menos de dos semanas el aviso llega con menos margen, y con una semana o menos no se envía. | Encender si el profesorado depende del asistente. Comprobar antes que el sitio entrega notificaciones. |

## «Settings» › «Limits», «Retention» y «Assistants»
Los límites se pueden bajar y no subir; valores e intervalos en references/limites-0.6.0.md. Cada conexión (estándar, ampliada, completa o de construcción) lleva sus propios contadores.
| Ajuste | De fábrica | Qué hace |
|---|---|---|
| «Read calls per minute» / «Read calls per day» | 60 / 2000 | Lecturas por conexión. |
| «Changes per minute» / «Changes per day» | 10 / 200 | Cambios por conexión. |
| «Records of other people per hour» | 1000 | Registros sobre otras personas que una conexión puede recibir en una hora. Frena la extracción masiva. |
| «Items per page» | 50 | Elementos por llamada. |
| «Answer size» | 48000 | Caracteres por respuesta; lo que excede se corta y se marca. |
| «Users per bulk action» | 50 | Usuarios por matrícula, o por suspensión o reactivación de matrículas. |
| «Recipients per message» | 50 | Destinatarios por mensaje de «Send message to participants». Aparte, topes fijos de 200 destinatarios por día y conexión y por día y persona; «Send message to cohort» tiene su propio tope fijo de 50. |
| «Forum posts per day» | 20 | Debates y respuestas que una conexión puede publicar en foros en un día (1 a 20). |
| «Days per log query» | 31 | Periodo máximo de una consulta de registros, de participación, de actividad del sitio, de vistas por actividad o de uso de la IA (1 a 31). |
| «Keep the record of calls for» | 180 | Días de conservación de la auditoría (30 a 730). |
| «Keep network addresses» | Encendido | Guarda la dirección de red de cada petición en la auditoría y con las credenciales. |
| «Assistants that can work unattended» | copilot-cowork | Identificadores de asistentes que pueden trabajar sin nadie delante. Para ellos todo cambio exige aprobación en el sitio. Se pueden añadir; el de fábrica se conserva siempre. |
| «Microsoft 365 Copilot Cowork» | «Read, and changes approved on this site» | Otras opciones: «Read only» (solo lectura) y «Blocked: connections from this assistant are refused» (bloqueado). Solo tiene efecto por la pasarela. |
Validaciones visibles: «Enter a whole number between … and ….» en los números; «This entry is not valid: …» en las listas.

## «Actions by profile» (acciones por perfil)
Una fila por acción con una casilla por cada perfil que puede usarla; botón de guardar cambios («Save changes»); mensaje «Changes saved: N.». Desde la 0.6.0, un segundo botón, «See what changes before saving» (ver qué cambia antes de guardar): no guarda nada y abre una comparación entre lo marcado y lo guardado, en tres grupos («Actions switched on», «Actions switched off» y «Extra step changed»), con los perfiles afectados; desde ahí, «Save these changes» guarda exactamente eso y «Go back and keep editing» vuelve al formulario con los cambios sin guardar. Si otra persona guardó entretanto, la comparación se rehace y no se guarda nada; si no hay diferencias, lo dice. La página lista juntas las acciones de la conexión estándar, las de la ampliada y las de construcción, sin decir a cuál pertenece cada una: consultarlo en references/funcionamiento-0.6.0.md o en el manual.
- «Actions that read» (acciones que leen): 102 (56 de la estándar, 41 de la ampliada y 5 de construcción; 101 y 4 hasta la 0.5.1). Solo las 22 de la primera versión vienen encendidas; todas las demás, apagadas al instalar y al actualizar.
- «Actions that change something» (acciones que cambian algo): 49 (12 de la estándar, 27 de la ampliada y 10 de construcción), apagadas de fábrica y tras cada actualización que añada alguna. Encender una a una y por perfil.
- Una acción que necesita una parte de Moodle que el sitio no tiene no aparece (hoy, «Get AI usage report» en Moodle 4.5).
- Las acciones de los plugins de Pluginia instalados (hoy, 3 de Pluginia Analytics 1.2.0) aparecen en la misma página, apagadas.
- Las acciones de un área adicional (en la estándar: informes, foros y plugins de Pluginia; en la ampliada: informes, notificaciones, privacidad, grupos, finalización, calendario, notas, administración de cuentas, conversaciones e insignias; en la de construcción: «Course building», que llevan las 14) solo llegan a las conexiones en las que la persona marcó su área al conectar: tras encenderlas, cada persona tiene que volver a conectar y marcar el área.
- Debajo de cada acción, una línea indica su identificador, si lee o cambia, su grupo de permisos y los permisos de Moodle que se comprueban en cada llamada.
- En las acciones de cambio, el desplegable «Extra step before "…"» elige el paso adicional: «Confirmation in two steps» o «Approval on this site». Solo se ofrecen el mínimo de la acción y los más estrictos; en las de la conexión ampliada, y en «Apply course plan», «Add enrolment method», «Update enrolment method» y «Delete built item», solo existe «Approval on this site».
- Apagar una casilla retira la acción en el acto para todas las conexiones de ese perfil.
- Mientras no haya ninguna acción de cambio encendida para los perfiles de una persona, la página de consentimiento no le ofrece «Read and changes».
- Encender una acción no la da a las conexiones que ya existían si no tenían su grupo de permisos: esas personas deben desconectar y volver a conectar.
- Con «Permissions an assistant asks for when it connects» en su valor de fábrica, lo que se enciende aquí decide también qué grupos de permisos pide el asistente al conectarse. Con «Basic reading only», un asistente como Claude no pide más que la lectura básica, aunque haya acciones encendidas.
Recomendación: donde un error salga caro (calificaciones, matrículas), elegir «Approval on this site».

## Conexión de construcción (nueva en la 0.5.0)
No tiene ajustes propios: se configura con lo que ya existe.
| Qué | Dónde | Recomendación |
|---|---|---|
| Encender sus acciones | «Actions by profile»: las 15 de construcción, perfil mínimo docente | Empezar por las cuatro de lectura de la 0.5.0 y «Apply course plan»; «Check course dates» (0.6.0) si se copian cursos de una edición a otra; añadir los retoques si hacen falta. «Delete built item» solo si se quiere poder deshacer lo creado por el conector |
| Paso adicional de los retoques | «Extra step before …» de «Update course settings», «Create section», «Update section», «Create activity», «Update activity» y «Add quiz questions» | De fábrica, confirmación en dos pasos (que el asistente puede dar solo). «Approval on this site» si se quiere revisar cada retoque |
| Cursos ocultos | «Settings» › «Scope» › «Include hidden courses» | Encenderlo |
| Quién crea cursos nuevos | Perfil «Manager» en la conexión, y el permiso de Moodle de crear cursos en la categoría | Los docentes trabajan en cursos existentes |
| Servidor web | Fuera de Moodle: nginx, Apache, PHP y lo que haya delante | Peticiones de hasta 4 MB (ver references/limites-0.6.0.md) |
| Qué recibe cada conexión | Página de consentimiento, área «Course building» | La persona la marca al conectar, con «Read and changes» para poder cambiar |

## «Diagnostics» (diagnóstico)
Tabla con «Check», «Status» («OK», «Optional», «Warning», «Error») y «Result», con el remedio debajo. Botón «Run the checks again». Ejecutarla tras instalar y tras cualquier cambio en el servidor web.
| Comprobación | Si falla | Remedio que indica la página |
|---|---|---|
| «Connector state» | Aviso: conector apagado, o encendido sin ningún modo | Encenderlo; activar conexiones directas o registrar el sitio |
| «HTTPS» | Error: «This site is not served over HTTPS. The connector refuses requests that do not use HTTPS.» | Servir el sitio por HTTPS con certificado reconocido y dirección del sitio en https |
| «Sodium extension» | Error: «The sodium PHP extension is not available.» | Instalar o activar la extensión |
| «Authorization header» | Error: «The web server does not pass the Authorization header to PHP. Assistants will not be able to authenticate.» | Con Apache y PHP-FPM o CGI, la directiva «CGIPassAuth On» o la regla equivalente que muestra la página; con nginx, que ninguna regla quite la cabecera |
| «Path arguments» | Error: «The web server does not pass the path after a script name to PHP. Assistants will not find the sign-in metadata of this site.» | Activar la información de ruta para PHP; la página muestra las dos líneas de nginx |
| «Metadata at the domain root» | «Optional»: la raíz del dominio no sirve los metadatos | Solo si un asistente no logra conectar en modo directo: regla de reescritura del manual. No hace falta para la pasarela |
| «Rate limit store» | Aviso: contadores en un almacén local a un servidor | Con un solo servidor web está bien; con varios, asignar la caché de límites del plugin a un almacén compartido |
| «Cron» | Error: «Cron has never run on this site.» o «Cron last started … ago.» | Cron cada minuto |
| «Scheduled tasks of the connector» (tareas programadas del conector; 0.6.0) | Aviso: nombra cada tarea del conector desactivada, que falló en su última ejecución, que no se ha ejecutado nunca o que lleva demasiado sin ejecutarse (3 horas las de cada hora; 2 días y 1 hora la diaria). La de los avisos solo cuenta con «Warn before a connection ends» encendido | Administración del sitio › Servidor › Tareas › Tareas programadas: activar la tarea y mirar su último registro; si «Cron» también falla, arreglar antes el cron |
| «Server clock» | Muestra la hora del servidor; error si es claramente incorrecta | Sincronizar el reloj |
| «Outgoing proxy» | Aviso: el sitio usa proxy de salida y se aceptan documentos de metadatos | Apagar «Accept assistants identified by a metadata document» si el servidor solo sale por el proxy |
| «Pluginia Connect gateway» | «Optional» si el sitio no está registrado; aviso o error si lo está y algo falla | Los de la página de registro |
| «Actions of Pluginia plugins» | Con «OK», lista los plugins de Pluginia que ofrecen algo al conector con su número de acciones entre paréntesis; desde la 0.5.0 aparecen también los que solo ofrecen tipos de actividad o complementos a la conexión de construcción, con «(0)». «Optional» si ninguno ofrece nada; aviso si alguna acción, tipo o complemento no se ha cargado, con el plugin, el nombre y el motivo | Actualizar el plugin nombrado a la versión que espera el conector, o el conector a su última versión |
«Diagnostics» no comprueba el tamaño de petición que admite el servidor web, que la conexión de construcción necesita de 4 MB.
Cuando el sitio no puede llamarse a sí mismo, las comprobaciones de cabecera y de ruta salen como aviso: «The site could not call itself to run this check.» Hay que probarlas desde fuera, como indica el mensaje.

## «Gateway registration» (registro en la pasarela)
Servicio en marcha desde el 24-11-2026 y gratuito por ahora: el registro no exige clave de licencia (el campo existe y se deja vacío).
- Muestra «State» («This site is not registered.», «This site is registered.» o «This site was removed here, but the gateway has not confirmed it.») y la tabla «Data sent to Pluginia when you register»: dirección del sitio, versión del software y del plugin, si se ofrece el perfil de alumno, la declaración sobre menores de 13 años, un valor de verificación de un solo uso, un secreto creado en ese momento y la clave de licencia solo si se escribe una («The licence key you type below, or nothing if you leave it empty»), que no se guarda en el sitio. No se envía ningún dato de usuarios.
- Requisitos previos que la página exige («The site cannot be registered yet:»): conector encendido, sitio en HTTPS y extensión sodium.
- Campos: «Licence key» (opcional; dejarla vacía: la ayuda del campo dice que por ahora la pasarela es gratuita y no necesita clave; si se escribe algo, debe tener entre 8 y 200 caracteres o sale «The licence key is not valid.»), la casilla de condiciones y contrato de encargo de tratamiento y, con el perfil de alumno encendido, la declaración sobre menores de 13 años. Botón «Register this site».
- Para salir: «Remove this site from the gateway». Desconecta en el acto todas las conexiones hechas por la pasarela y apaga ese modo; las directas no se ven afectadas. Si no se pudo avisar a la pasarela, botón «Tell the gateway again».

## Permisos
| Permiso (nombre en pantalla) | Quién lo tiene de fábrica | Para qué |
|---|---|---|
| «Connect an AI assistant to the own account» | Usuario autenticado | Poder conectar. Prohibirlo a un rol lo deja fuera. |
| «Use the student profile in AI assistant connections» | Usuario autenticado | Elegir el perfil de alumno, si está permitido en el sitio. |
| «Use the teacher profile in AI assistant connections» | Profesor, profesor sin edición, gestor (en el curso) | Elegir el perfil de docente y usarlo en ese curso. |
| «Use the manager profile in AI assistant connections» | Gestor (en la categoría o el sitio) | Elegir el perfil de gestor. |
| «Allow AI assistant connections to request changes» | Profesor con edición, gestor (en el curso) | Que se ofrezca «Read and changes» y que un cambio se admita en ese curso (también los de construcción). |
| «View the audit report of AI assistant connections» | Gestor | Página «Audit report». |
| «Revoke AI assistant connections of other users» | Nadie (los administradores del sitio siempre) | Página «Connections» (no dice de qué tipo es cada conexión). |
Además se aplican los permisos propios de Moodle de cada operación (calificar, matricular, publicar en avisos, etc.), que la línea de detalle de «Actions by profile» enumera.

## Lo que configura cada usuario
- En su asistente: a qué conexión se conecta (estándar, ampliada, completa o de construcción; varias, con un conector por dirección).
- En la página de consentimiento: perfil, nivel de acceso y áreas adicionales. Para cambiarlos, desconectar y volver a conectar.
- En sus preferencias, «My AI connections»: «Review» en los cambios en espera (desde la 0.5.1, arriba del todo y por orden de caducidad); «Disconnect» junto a cada asistente.
- En sus preferencias de notificaciones: «An AI assistant was connected to my account», «A change requested by an AI assistant needs my approval» y, desde la 0.6.0, «A connection of mine with an AI assistant is about to end» (solo se envía si el administrador encendió el aviso), por web y por correo, activadas de fábrica.

## Ajustes de Moodle que influyen
- Roles y permisos del curso: deciden qué perfil vale en cada curso y qué puede hacer cada acción. Cambiar los permisos de un rol tiene efecto inmediato.
- Visibilidad del curso y de las actividades; modo de grupos; calificación anónima y asignación de correctores en las tareas.
- Mensajería del sitio: si está apagada, «Send message to participants» responde «Messaging is switched off on this site.»
- Informes personalizados del sitio: si están desactivados, «Custom reports are switched off on this site.»
- Insignias y otros componentes del sitio: si están desactivados, sus acciones lo dicen al llamarlas (por ejemplo, «Badges are switched off on this site.»).
- Foro de avisos de la portada: debe existir para «Post site announcement».
- Foro de avisos del curso: debe existir para leer o publicar avisos; el conector no lo crea.
- Políticas del sitio, cambio de contraseña forzado y campos de perfil obligatorios: si la persona tiene algo pendiente, las llamadas se rechazan hasta que lo resuelva en el sitio.
- Modo de mantenimiento: el conector deja de atender.
- Para la conexión de construcción: módulos de actividad instalados y activados (un tipo desactivado no se ofrece), formatos de curso por temas y semanal, seguimiento de finalización del sitio, métodos de matriculación activados en el sitio («… is not available on this site (not installed or switched off by the administrator).»), papelera de reciclaje (las actividades borradas van a ella si está activada) y valores por defecto de los cursos (los usa un curso nuevo).
- Salidas de notificación del sitio (web y correo) y su configuración de correo.
