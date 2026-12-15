# Funcionamiento de AI Viva 1.4.0

Documentación funcional derivada de una revisión estática de la versión 1.4.0 (versión interna 2026121401), revisada el 15-12-2026. Todo lo que sigue es «hecho verificado en el código» salvo que se marque como hipótesis. No se ha ejecutado en un Moodle para escribir este documento.
Manual público: https://claude.ai/artifact/RckemidnHhdYikr8HM2XHQ

## Qué es
Actividad de Moodle (aparece como «AI Viva») para Moodle 4.5 a 5.3. El alumno defiende un trabajo en tres pasos: documento PDF, videopresentación con pantalla compartida y tribunal oral con tres examinadores de IA. La IA propone una nota con comentarios y el profesorado la revisa y publica.
Único proveedor de IA: OpenAI (modelos de texto, transcripción de voz y voces). No hay opción de otro proveedor ni de servidor propio.
Requisitos: sitio con HTTPS, cron de Moodle cada minuto, navegador de escritorio actual con micrófono y altavoces. No necesita programas adicionales en el servidor.

## Licencia
Sin clave, el plugin funciona completo durante un periodo de evaluación de 15 días desde su primer uso. Gestores y administradores ven un aviso con los días restantes; los alumnos no.
La clave está ligada a la dirección web exacta del sitio y se valida sin conexión. Puede tener fecha de caducidad o ser permanente.
Sin licencia válida (evaluación terminada, clave caducada o de otra dirección) la actividad muestra un mensaje de bloqueo en lugar de la defensa y no se hace ninguna llamada a la IA, tampoco desde tareas en segundo plano. Los datos ya guardados no se borran.

## Flujo del alumno
1. Aviso de privacidad. Se muestra antes de cada intento. Al marcar la casilla y pulsar el botón de inicio se crea el intento. Sin consentimiento no se puede subir nada. El aviso incluido dice qué se envía a OpenAI (documento, audio, capturas y, de vuelta, las transcripciones y los análisis que escribe la IA). Al final, también con un aviso propio del sitio, se añaden solos dos datos de la actividad: cuándo se borran las grabaciones (días después de publicarse la nota; se guardan mientras la nota espera revisión) y si un docente revisa la nota de la IA antes de publicarla o se publica sola.
2. Paso 1, documento. Sube un PDF y confirma; no puede cambiarlo en ese intento. El análisis se hace nada más subirlo; si el servidor no puede hacerlo en ese momento o falla, queda en cola para el cron. Además, desde 1.3.1 queda programada una tarea de respaldo que repite el análisis a los 30 minutos si se interrumpió sin dar error (lo mismo en la presentación); si el intento ya avanzó, no hace nada. La página consulta el estado cada pocos segundos y avanza sola.
3. Paso 2, presentación. El navegador pide micrófono y después la pantalla o ventana a compartir. Cuenta atrás de 5 segundos, grabación con cronómetro y avisos cuando quedan 2 minutos y 1 minuto; al agotarse el tiempo se detiene sola. El alumno revisa la grabación y la envía o vuelve a grabar. Se suben tres cosas: el vídeo (para el docente), el audio en partes de 4 minutos (para transcribir) y capturas de pantalla periódicas (para el análisis visual). No se graba la cámara.
4. Paso 3, tribunal. Pantalla previa con prueba de micrófono obligatoria. Al iniciar, el presidente (miembro 1) da la bienvenida y pide un resumen. Después los examinadores preguntan por turnos en orden 1, 2, 3, 1… El alumno responde pulsando un botón, hablando y volviéndolo a pulsar. Cada respuesta se transcribe, se muestra en pantalla y genera la siguiente pregunta, que se oye con la voz del examinador. Si el audio no llega se reintenta y, si sigue sin llegar, la pregunta se muestra solo como texto.
5. Cierre. Al acabar el tiempo, el presidente se despide, el intento queda entregado y la evaluación se pone en cola. La página espera y se actualiza sola.
6. Resultados. Con la nota en revisión ve un mensaje de espera. Con la nota publicada ve la calificación sobre el máximo, los comentarios y, solo si ningún docente editó la nota, la tabla de puntuación de cada paso.

## El reloj del tribunal
Lo lleva el servidor. Empieza cuando el tribunal tiene lista su primera intervención (una caída de la IA antes de empezar no consume tiempo) y no se detiene ni se puede pausar.
Recargar la página o volver a entrar reanuda la misma sesión con la conversación y el tiempo restante; no la reinicia.
La sesión dura siempre el tiempo configurado: no hay botón para terminar antes y el cierre solo se acepta cuando el tiempo está prácticamente agotado.
Una respuesta enviada hasta 2 minutos después del final todavía se acepta.
Si el alumno se fue, una tarea programada (cada 10 minutos) cierra las sesiones cuyo tiempo terminó hace más de 15 minutos y pide su evaluación con lo que haya.
La ventana de apertura y cierre de la actividad no corta un tribunal ya iniciado.

## Estados de un intento
«Sin empezar» (consentimiento dado), «Analizando documento», «Paso de presentación» (pendiente de grabar o analizándose), «Paso de tribunal», «Pendiente de evaluación», «Evaluándose», «Calificada».
Estado de revisión de un intento calificado: «En revisión» (el alumno no ve la nota, no está en el libro de calificaciones) o «Publicado».
Si el análisis del documento o de la presentación falla en la tarea en cola, el intento avanza igualmente al paso siguiente con ese análisis vacío; el alumno no queda bloqueado por ello.

## Qué se envía a OpenAI y qué no
Se envía: el PDF completo tal como lo subió el alumno; el audio de la presentación y de cada respuesta al tribunal (para transcribirlos); hasta 40 capturas de la pantalla; las transcripciones y análisis resultantes; los textos del docente (nombre y descripción de la actividad, instrucciones y prompts de cada paso, personalidad de los examinadores, restricciones adicionales); el texto de cada intervención de los examinadores (para ponerle voz).
No se envía: el nombre ni el correo del alumno en Moodle (se usa un código seudónimo estable por sitio), ni el archivo de vídeo.
El contenido puede identificar al alumno (portada del PDF, lo visible en pantalla, la voz). El plugin no lo anonimiza.
Cada instrucción a la IA marca el contenido del alumno como datos y pide ignorar órdenes incluidas en él. Es una mitigación, no una garantía.
El idioma de análisis, preguntas y comentarios es el del perfil de Moodle del alumno.

## Cómo se construye la evaluación
Análisis del documento: la IA recibe el PDF entero con el encargo y el prompt del paso 1. Si ese envío falla (por ejemplo, el PDF supera los límites del servicio), se recurre a extraer solo el texto del PDF, que es menos fiable y casi vacío en PDF escaneados.
Análisis de la presentación: transcripción completa más capturas, con el encargo y el prompt del paso 2.
Informe para el tribunal: antes de empezar, la IA resume tesis, temas a explorar, puntos fuertes, debilidades y líneas de pregunta a partir de los análisis. Los examinadores lo usan como guía y no deben revelarlo.
Evaluación final: recibe el encargo, los prompts de los pasos 1 y 2 como criterios, el prompt de evaluación final, el PDF original si sigue guardado, los dos análisis, la transcripción de la presentación y la conversación completa. Puntúa cada paso de 0 a 100 con un comentario, redacta comentario general, puntos fuertes, aspectos a mejorar y, si procede, alertas de integridad académica.
La nota no la calcula la IA: el plugin aplica los tres pesos a las tres puntuaciones y lo convierte a la calificación máxima.
Si al evaluar falta un análisis pero los archivos siguen guardados, se intenta generarlo de nuevo antes de evaluar.
La evaluación siempre se hace en segundo plano (cron). Si falla, Moodle la reintenta más tarde y el intento vuelve a «Pendiente de evaluación»; mientras tanto un docente puede calificar a mano.

## Retención y publicación de la nota
Con «Retener las calificaciones para revisión del profesor» activado (valor de fábrica), la primera evaluación deja la nota «En revisión» y avisa a los docentes que pueden calificar a ese alumno.
Desactivado, la nota se publica sola y se avisa al alumno, excepto en dos casos que siempre esperan a un docente: la IA no pudo leer parte del trabajo, o señaló alguna alerta de integridad académica.
Al libro de calificaciones solo llegan notas publicadas; con varios intentos, la más alta de las publicadas.
Un intento nuevo solo puede empezar cuando el anterior está calificado y publicado, la actividad está abierta para ese alumno y no se ha alcanzado su máximo de intentos.

## Qué puede hacer el profesorado (página de entregas)
Ver cada intento: PDF, vídeo, transcripción, análisis, conversación con el audio de cada respuesta, puntuación por paso y alertas. El PDF se descarga, no se abre dentro de Moodle (medida de seguridad); el vídeo y los audios se reproducen en la página. El documento se guarda siempre con extensión .pdf, aunque el alumno lo subiera con otro nombre, y solo se acepta si su contenido es un PDF.
Guardar una nota y comentarios editados (queda marcada como editada), publicar, retirar una nota publicada. Eliminar el intento solo puede hacerlo quien además puede gestionar la actividad (profesor con edición y gestor, de fábrica); el profesor sin edición no ve el botón.
Regenerar: solo el análisis del documento, solo el de la presentación, solo la evaluación final, o todo. Cualquier opción termina repitiendo la evaluación final. Solo en intentos ya entregados.
Efectos de regenerar: no se notifica al alumno; una nota o comentarios editados por un docente se conservan (solo se actualizan la propuesta de la IA y el desglose); el estado de revisión no cambia nunca (desde 1.3.1 una regeneración no publica por sí sola una nota retenida o retirada: la publica un docente, y entonces se avisa al alumno).
Con grupos separados, un docente sin acceso a todos los grupos solo ve, descarga y regenera intentos de alumnos de sus grupos, y en las excepciones solo ve, crea, cambia y borra las de sus grupos y las de los alumnos de sus grupos.
Registros de Moodle: quedan anotados la consulta del detalle de un intento, guardar una nota, publicarla, retirarla, regenerar el análisis, la evaluación de la IA (a nombre de quien la lanzó: el alumno, el docente que regenera o el sistema), eliminar un intento y crear, cambiar o borrar una excepción.

## Tareas programadas
Cierre de tribunales abandonados: cada 10 minutos.
Borrado de grabaciones antiguas: cada noche a las 02:30. Borra vídeo, audios de la presentación, capturas y audios de las respuestas. Nunca borra el PDF, las transcripciones, los análisis ni las notas. Ver condiciones en el documento de límites.
Tareas en cola: análisis del documento, análisis de la presentación (solo cuando no pudieron hacerse al subir) y evaluación final (siempre).

## Qué se guarda
Por intento: consentimiento y su fecha, estado, número de intento, análisis del documento, transcripción y análisis de la presentación, informe para el tribunal, hora de inicio del tribunal, cada turno de la conversación con su hora, nota propuesta por la IA, nota final, comentarios, desglose por paso, respuesta completa de la evaluación, quién editó la nota, estado de revisión y fechas.
Archivos: PDF, vídeo, partes de audio, capturas, audio de cada respuesta e imágenes de avatar personalizadas.
No se guarda un historial de las instrucciones enviadas a la IA ni de cada llamada. El detalle de un error del servicio de IA solo va al registro del servidor; el alumno ve un mensaje genérico.

## Permisos de fábrica (nombres visibles en Moodle)
«Añadir una actividad AI Viva»: profesor con edición y gestor.
«Ver la actividad AI Viva»: alumno, profesores y gestor; invitados no.
«Enviar una presentación»: solo alumno; denegado a profesores y gestores, que por eso no pueden hacer la defensa con su cuenta.
«Ver todas las entregas» y «Calificar entregas»: profesores (con y sin edición) y gestor. Calificar incluye publicar, retirar y regenerar. Eliminar un intento exige además el permiso general de Moodle «Gestionar actividades», que de fábrica tienen el profesor con edición y el gestor.
«Gestionar anulaciones de usuario y grupo»: profesor con edición y gestor.
«Gestionar la configuración del plugin»: gestor; solo sirve para ver el aviso del periodo de evaluación. La página de ajustes del sitio la controla el permiso general de administración de Moodle.

## Privacidad, copias de seguridad y finalización
Implementa la API de privacidad de Moodle: declara todos los datos que guarda y lo que se envía a OpenAI (incluidos los análisis que la IA escribe, que se le vuelven a enviar); exporta y borra intentos (con sus fechas de tribunal, de último cambio y de calificación), conversaciones, archivos y excepciones de usuario; de un docente exporta las notas que editó y, al borrar sus datos, la nota se conserva marcada como editada.
Copia de seguridad: la configuración de la actividad, los avatares personalizados y las excepciones de grupo viajan siempre; intentos, archivos y excepciones de usuario solo si se incluyen datos de usuario. Las claves de API y la licencia no viajan.
Finalización: condición propia «completar los tres pasos», que se cumple al terminar el tribunal aunque la nota no esté publicada. También admite las condiciones estándar por calificación.
Notificaciones: «Calificación de AI Viva publicada» (alumno) y «Entrega de AI Viva pendiente de revisión» (docentes); cada usuario las gestiona en sus preferencias.

## Reinicio del curso (nuevo en 1.3.1)
El formulario de reinicio de curso de Moodle incluye un apartado de AI Viva con tres casillas: eliminar todos los intentos (con archivos, conversaciones y notas; marcada de fábrica), eliminar las excepciones de usuario (marcada) y eliminar las excepciones de grupo (sin marcar). Al eliminar los intentos se quitan sus notas del libro de calificaciones. Si el reinicio desplaza fechas, se desplazan igual la apertura y el cierre de las actividades y de las excepciones. La configuración de la actividad no se toca. En versiones anteriores a 1.3.1 el reinicio no eliminaba nada de AI Viva.

## Cambio de la calificación máxima (nuevo en 1.3.1)
Al guardar la actividad con otra calificación máxima, las notas ya guardadas (propuesta de la IA y nota final) se convierten a la escala nueva manteniendo la proporción y se actualiza el libro de calificaciones. En versiones anteriores quedaban en la escala antigua.

## Resumen de actividades del curso (nuevo en 1.3.2)
Solo en Moodle 5.0 o posterior: la página del curso que resume todas las actividades de un tipo (Curso › Actividades) muestra columnas propias de AI Viva; antes mostraba «Información no disponible». En Moodle 4.5 esa página no existe.
Profesores y gestor (quien tiene «Ver todas las entregas»): «Fecha de cierre» (la de la actividad); «Estudiantes que terminaron», en forma «N de M»: alumnos con al menos un intento con el tribunal terminado (pendiente de evaluación, evaluándose o calificado) sobre el total de usuarios activos matriculados que pueden hacer la defensa; «Pendientes de revisión»: alumnos con un intento calificado cuya nota aún no está publicada (en revisión o retirada); y «Acciones», con un botón «Ver» que abre la página de entregas y un globo con ese mismo número.
Alumnos: «Fecha de cierre» (la suya, con excepciones), «Tu estado» (estado de su último intento: «Sin empezar» si no tiene ninguno, el paso en que está, «Pendiente de evaluación», «Evaluándose», «En revisión» si hay nota sin publicar, o «Calificada» si está publicada) e «Intentos» («usados de máximo», con «Ilimitado» si no hay límite; cuenta todos los intentos empezados).
Moodle añade por su cuenta las columnas de calificación y finalización. Con grupos separados, un docente sin acceso a todos los grupos solo cuenta a los alumnos de los grupos que puede ver; si no está en ningún grupo, los contadores salen a cero.

## Crear o cambiar la actividad desde un asistente de IA (nuevo en 1.4.0)
Si el sitio tiene Pluginia Connect 0.5.0 o posterior (otro plugin de Pluginia que conecta Moodle con asistentes como Claude, ChatGPT o Copilot) y el administrador ha encendido su conexión de construcción de cursos, que viene apagada, un asistente puede crear una actividad AI Viva dentro de un curso o cambiar una existente. Sin Pluginia Connect no cambia nada.
Requisitos: AI Viva 1.4.0 o posterior (con una versión anterior el asistente no ofrece este tipo de actividad) y, para la persona conectada, los mismos permisos que el formulario: gestionar actividades en el curso y «Añadir una actividad AI Viva». El asistente actúa como esa persona.
Control: cada cambio se confirma en el asistente o se aprueba dentro de Moodle, según el tipo de cambio y la política del sitio, viendo antes un resumen de los ajustes que se van a poner.
Qué puede poner: los mismos ajustes que el formulario de la actividad (ver configuracion.md y los valores admitidos en limites-1.4.0.md). Lo que no indique toma el valor de fábrica del formulario en una actividad nueva, o conserva el actual en una existente. Nombre, descripción, visibilidad, restricciones de acceso y modo de finalización los pone Pluginia Connect como en cualquier actividad; la condición «El estudiante debe completar los tres pasos» solo cuenta con finalización automática.
Qué no puede: ningún ajuste del sitio (licencia, claves, modelos permitidos, máximo global de vídeo, aviso RGPD, moderación, tokens), ninguna clave; no sube archivos, así que no puede poner una imagen personalizada de avatar (sí conservar una ya subida; si se elige imagen personalizada sin archivo, se ve un avatar incluido); no gestiona excepciones, entregas, notas ni su publicación.
Reglas: las mismas comprobaciones que el formulario, con sus mismos motivos, más unos techos propios de esta vía (ver límites). Cambiar la calificación máxima con intentos calificados convierte las notas igual que al guardar el formulario.
Borrado: Pluginia Connect solo puede borrar una actividad que creó él mismo y que no tenga intentos ni notas de alumnos, siempre con aprobación en Moodle.
Formulario: sus comprobaciones se trasladaron a una pieza compartida con el asistente, sin cambios: mismos valores admitidos y mismos mensajes de error que en 1.3.2.

## Lo que la versión 1.4.0 no hace
No tiene entregas en grupo, ni eventos de calendario para las fechas, ni informe de costes o de uso, ni exportación de evaluaciones.
No detecta plagio ni compara trabajos entre alumnos: las alertas de integridad salen solo de incoherencias entre el documento y lo dicho.
