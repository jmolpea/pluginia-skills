# Protocolo de diagnóstico

## Ficha mínima
Pedir según la consulta, no todo siempre:
- Versión de Moodle y del plugin; estado de la licencia tal como se lee en los ajustes.
- Proveedor de chat, proveedor de TTS y motor de voz del sitio; si está activado «El profesorado elige el motor de voz de cada actividad» y el «Modo de voz» de la actividad; modelos de la actividad.
- Resultado de «Ejecutar la prueba de conexión» (las filas y sus mensajes).
- Ajustes de la actividad: duración, intentos, fechas, número de avatares, micrófono, revisión del profesor.
- Qué ve exactamente el usuario: mensaje literal, en qué paso y con qué rol.
- Navegador, dispositivo, si el sitio usa https y si se concedió el micrófono.
- Para notas: estado del intento, «En revisión» o «Publicado», avisos, palabras dichas y desglose.
- Si el cron de Moodle se ejecuta y con qué frecuencia.
No pedir claves ni la clave de licencia. Pedir las conversaciones anonimizadas.

## Árbol síntoma → causas → comprobación

### La actividad muestra un aviso en lugar de su contenido
| Mensaje | Causa | Comprobación |
|---|---|---|
| «…no se ha introducido ninguna clave de licencia…» | Clave vacía | Ajustes del sitio, sección Licencia |
| «…la clave de licencia no corresponde a este sitio…» | Clave de otra dirección, incompleta o alterada | Comparar la dirección que cita el mensaje con la de la licencia |
| «…la licencia caducó el…» | Caducidad | Renovar con el proveedor del plugin |
| «Esta actividad se abre el…» / «…se cerró el…» | Fechas de la actividad o de una excepción | Disponibilidad y excepciones |
| «Has agotado los intentos permitidos…» | Intentos gastados | Intentos máximos y excepciones |

### El profesor no puede empezar la sesión
Causa confirmada por diseño: solo el rol de estudiante puede participar. Comprobación: probar con una cuenta de alumno matriculada.

### La sesión no arranca tras pulsar «Iniciar juego de roles»
1. «El plugin AI Roleplay no tiene configurada una clave API de… utilizable»: falta la clave del proveedor del modelo de esa actividad, o no se puede descifrar (por ejemplo, tras migrar el sitio): volver a pegarla.
2. «El servicio de IA no está disponible temporalmente»: error del proveedor. Ejecutar la prueba de conexión; causas habituales: clave incorrecta, saldo, modelo no disponible para la cuenta, caída.
3. «Debes dar tu consentimiento…»: el alumno no ha aceptado el aviso.
4. Límite de peticiones del sitio alcanzado.
Hecho: si la apertura falla, el intento no se gasta.

### El avatar contesta por escrito pero no suena
| Causa | Comprobación |
|---|---|
| Proveedor de TTS «Sin voz» | Ajustes del sitio |
| TTS de OpenAI o Gemini sin clave válida | Fila de voz de la prueba de conexión |
| Límite de llamadas por usuario alcanzado justo en la voz | Coincide con ritmo alto de turnos |
| Navegador sin sonido o bloqueando la reproducción | Probar otro navegador o dispositivo |
| TTS del navegador sin voces instaladas en ese idioma | Probar en otro equipo |

### El alumno tiene que escribir en vez de hablar
La página indica el motivo: micrófono bloqueado, sin micrófono, sitio sin https o navegador sin reconocimiento de voz. Comprobar navegador (Chrome, Edge, Safari), permiso del sitio y https. Redes que bloquean el servicio de voz del fabricante del navegador también lo impiden («No se ha podido acceder al servicio de reconocimiento de voz…»).

### La respuesta se envía antes de terminar o no se entiende
Manos libres envía tras unos 2 segundos de silencio; el ruido también interfiere. Cambiar «Micrófono» a «Pulsar para hablar y pulsar para enviar». Si el navegador cierra el micrófono repetidamente, el plugin cambia solo a pulsar para hablar. La calidad de la transcripción depende del navegador, no del plugin.

### «Has realizado demasiadas solicitudes» o límite de todo el sitio
Contar intervenciones por minuto y multiplicar por las llamadas por intervención (ver límites). Subir el límite por usuario o el del sitio. Hipótesis a comprobar: varias pestañas o varios alumnos con la misma cuenta.

### «El contenido fue marcado por el filtro de seguridad de la IA»
Moderación de OpenAI (si está activa y el modelo es de OpenAI) o filtro propio del proveedor. Revisar qué dijo el alumno y si el escenario lo propicia.

### La evaluación no llega
1. Estado «Pendiente de evaluación» persistente: el navegador no la pidió o falló, y el cron no se ejecuta. Comprobar el cron y la tarea de evaluación.
2. Fallo repetido del proveedor en la evaluación: prueba de conexión; valorar subir el tiempo de espera o cambiar el modelo de evaluación.
3. «Evaluándose» durante mucho tiempo: puede retomarse pasados 30 minutos; un profesor no puede recalcular mientras está en ese estado.
4. Licencia caducada entre la sesión y la evaluación: las tareas no llaman a la IA.

### Nota 0 o muy baja
| Evidencia en el detalle del intento | Interpretación |
|---|---|
| Aviso «El estudiante no dijo nada…» | No se registró ninguna palabra del alumno; no se llamó a la IA. Muy probable problema de micrófono o de reconocimiento |
| Aviso «El estudiante habló muy poco…» | Menos de 20 palabras; poca evidencia |
| Muchas palabras de avatares y pocas del alumno | La nota solo valora al alumno |
| Conversación correcta y nota baja | Revisar desglose, «Perfil de la evaluación» y comentarios; valorar las indicaciones extra para la corrección |
| Sin conversación y texto de consentimiento retirado | El alumno retiró su consentimiento; la nota se conserva y no se ofrece recalcular. En versiones anteriores a la 1.1.1 el botón sí aparecía y recalcular dejaba la nota en 0: si ocurrió, el profesor debe restituir la nota a mano |

### El alumno no ve su nota o no está en el libro de calificaciones
«En revisión»: falta publicar, la revisión está activada o bloqueada por el administrador, o el intento tiene avisos. Solo las notas publicadas llegan al libro, y llega la mejor. Si el alumno retiró su consentimiento, no ve resultados hasta aceptarlo de nuevo.

### La nota no encaja con la escala
La nota se guarda convertida a la «Calificación máxima» de la actividad. Desde la 1.1.1, al cambiar esa escala las notas guardadas se convierten solas. Si la escala se cambió con una versión anterior, las notas de entonces quedaron en la escala antigua y no se corrigen solas: comprobar fechas del cambio y de los intentos, y corregir a mano.

### El tiempo real no se activa o se corta
Requisitos: motor elegido en el sitio o, desde la beta 4, en el «Modo de voz» de la actividad (con la elección del profesorado activada), clave de ese proveedor y un solo avatar. Si el administrador desactiva la elección, la actividad vuelve al motor del sitio aunque tenga guardado otro. Si falla la conexión, la sesión sigue por turnos con un aviso. Comprobar nombre del modelo de tiempo real, saldo y red del alumno. Gemini Live no está declarado como probado de extremo a extremo.

### El avatar habla en un idioma inesperado o se sale del papel
Idioma: el de Moodle del alumno en ese momento (o el forzado del curso). Papel: revisar personalidad, escenario y límites para los personajes; un escenario vacío produce conversación genérica.

### El avatar dice la primera frase (o la despedida) en otro idioma que el resto (desde la beta 4)
Causa por diseño: la «Primera frase» y la «Frase de despedida» del avatar 1 se dicen tal como las escribió el docente, sin traducir; el resto de la conversación sigue el idioma de Moodle del alumno. Comprobación: ver si esas frases están rellenas y en qué idioma, y en qué idioma usa Moodle el alumno. Ajuste: reescribirlas en el idioma de la actividad, forzar ese idioma en el curso o dejarlas vacías para que las redacte la IA. Si el estudio de diseño las rellenó, revisarlas también.

### El avatar no dice la frase fija exacta
Por turnos se dice palabra por palabra. Con voz en directo se le indica al modelo de voz que la diga exacta, pero no está garantizado de la misma forma: comprobar el motor real de la actividad.

### El profesor no ve «Modo de voz» en el formulario (desde la beta 4)
| Causa | Comprobación |
|---|---|
| El administrador no activó «El profesorado elige el motor de voz de cada actividad» | Ajustes del sitio › Voz en tiempo real |
| El sitio se actualizó desde la 1.2 o desde una beta anterior: el ajuste empieza desactivado a propósito | Fecha de la actualización; activar si se quiere |
| Versión anterior a la 1.3.0 beta 4 | Versión instalada |
Si solo faltan los motores en directo en la lista: el sitio no tiene la clave de OpenAI o de Gemini. Con la elección desactivada, todas las actividades usan el motor del sitio.

### No aparece el diagrama de araña o el resumen de la clase (desde la beta 4)
| Causa | Comprobación |
|---|---|
| Menos de tres áreas (una o dos áreas personalizadas) | Áreas de evaluación de la actividad; con menos de tres solo hay barras |
| Ningún intento calificado todavía (pendiente o evaluándose) | Estado de los intentos en «Entregas» |
| Grupo seleccionado sin intentos calificados, o profesor de grupos separados sin alumnos en sus grupos | Selector de grupo y grupos del profesor |
| En el intento, sin la línea de la media: alguna área no tiene media (nombre cambiado) | Comparar nombres de las áreas; se juntan por nombre |
| Versión anterior a la 1.3.0 beta 4 | Versión instalada |

### Los campos de un área o de los avatares 2 y 3 no se dejan editar
Fallo de la beta 3 (solo se podía editar la última área; los campos de los avatares 2 y 3 podían quedar bloqueados), corregido en la beta 4. Actualizar a la beta 4.

### Un profesor no ve a un alumno en «Entregas»
Grupos separados sin acceso a todos los grupos, o filtro de grupo activo.

### El asistente de IA no puede crear o cambiar la actividad (Pluginia Connect)
Comprobar en orden: Pluginia Connect es 0.5.0 o posterior y el administrador activó su conexión de construcción de cursos; AI Roleplay es 1.2.0 o posterior (si no, el asistente no lo ofrece como tipo de actividad); la persona puede gestionar actividades en el curso y añadir AI Roleplay; la acción se confirmó en el asistente o se aprobó en Moodle. Si el asistente recibe un error de validación, cita el campo: escenario sin texto, avatar sin nombre, más de 3 avatares, cierre no posterior a la apertura, nota fuera de 1 a 10.000, duración o intentos fuera de la lista, modelo o voz no permitidos en el sitio, fondo fuera de la lista, finalización por sesión sin finalización automática, revisión del profesor bloqueada por el administrador, modo de voz en directo sin que el administrador deje elegir el motor por actividad, o texto por encima de su máximo. Una imagen personalizada de avatar o un fondo propio se suben a mano en el formulario. Si la actividad se creó pero los alumnos ven un aviso, revisar la licencia.

## Cierre del diagnóstico
Indicar causa confirmada, probable o no comprobable; el ajuste propuesto; la prueba y quién la ejecuta. Si se sospecha un defecto del plugin, redactar para el mantenedor: versión, pasos exactos, resultado esperado y obtenido, mensajes literales y capturas sin datos personales.
