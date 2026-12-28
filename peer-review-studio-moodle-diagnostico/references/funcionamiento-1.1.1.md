# Funcionamiento verificado de Peer Review Studio 1.1.1

Base: revisión del código que declara la versión 1.1.1 (versión interna 2026122800, Moodle 4.5 a 5.3), el 28-12-2026. Lo descrito en «Corregido en 1.1.1» se comprobó con las pruebas automáticas del plugin en un Moodle 5.3 de pruebas, con una IA simulada; el resto es lectura del código. No se comparó con el ZIP instalado. Todo lo que sigue es hecho verificado en el código salvo donde se indica «hipótesis» o «estimación».

## Qué es
Actividad de Moodle de evaluación entre pares. Cada alumno entrega un trabajo, revisa con una rúbrica los trabajos de otros alumnos que el plugin le asigna y recibe comentarios anónimos y una nota. El tutor supervisa desde un panel. Opcionalmente, la IA del sitio da una segunda opinión.
No tiene licencia, clave ni ajustes propios a nivel de sitio: la página de administración solo informa de si la IA está disponible y enlaza a la prueba.

## Modos y fases
- Programado por fechas: fase Entrega hasta «Cierre de entregas» (si hay «Apertura de entregas», no se puede entregar antes); fase Revisión hasta «Fecha límite de revisión»; después, fase Feedback. No existen las fases Asignación ni Cerrada.
- Manual: la fase la elige el docente en «Fase manual» (Entrega, Asignación, Revisión, Feedback, Cerrada) abriendo la configuración y guardando. Las fechas se ignoran.
- Abierto / autoformativo: no hay fases; siempre se puede entregar, se empareja continuamente y se revisa en cuanto hay algo asignado. El autor ve su feedback cuando su entrega llega a «Revisiones completas».
Cuándo se emparejan revisores: Programado, solo en la fase Revisión (tras el cierre); Manual, en Asignación y Revisión; Abierto, siempre.
Cuándo se puede revisar: Programado y Manual, solo en la fase Revisión; Abierto, siempre.
Cuándo se ve el feedback: Programado, tras la fecha límite de revisión; Manual, en Feedback y Cerrada; Abierto, por entrega, al completarse sus revisiones.

## Entrega
Un alumno tiene una única entrega por actividad. Según «Tipo de entrega» lleva ficheros, texto en línea o cualquiera de los dos.
Se puede editar mientras la fase admita entregas y la entrega no tenga ningún revisor asignado ni revisión recibida. Con el primer revisor asignado queda congelada; en modo Abierto esto puede ocurrir segundos después de entregar.
Al entregar por primera vez se envía la confirmación al autor. Editar no reenvía la confirmación.
Los ficheros se sirven siempre como descarga y solo al autor, a los revisores asignados (con revisión abierta o completada) y a los tutores que pueden ver a ese alumno.

## Estados de una entrega (se calculan solos)
Entregada: sin cola ni revisores. Esperando revisores: en cola de emparejamiento. En revisión: tiene revisores asignados y ninguna revisión enviada. Revisada parcialmente: alguna revisión, menos que el objetivo. Revisiones completas: alcanzó el objetivo, o la calificó la IA de respaldo.
El estado describe solo lo que la entrega ha recibido; lo que su autor revisa a otros se muestra aparte.

## Emparejamiento de revisores
Solo son candidatos los alumnos que ya han entregado en esa misma actividad, siguen matriculados y activos, y tienen permiso para revisar. Quien no entrega no revisa.
Nunca se asigna la propia entrega ni una entrega que ese revisor ya tuvo asignada antes, aunque se le retirase.
Si «Evitar revisiones recíprocas» está marcado, no se asigna a A la entrega de B mientras B tenga asignada (o haya hecho) la de A.
«Modo del grupo de revisores»: cualquiera, solo quien comparte algún grupo con el autor, o solo quien no comparte ninguno. Se usan los grupos del curso, limitados al agrupamiento de la actividad si lo tiene. Con «mismo grupo», un autor sin grupo no tiene candidatos.
Con el modo de grupo «Grupos separados» en la actividad (revisado el 15-12-2026, 1.1.0), «cualquiera» se limita a quien comparte grupo con el autor, y los alumnos sin grupo se revisan entre sí; las entregas ya emparejadas no cambian. «Grupos distintos» elegido a propósito se respeta tal cual. Si en grupos separados un alumno no tiene revisores, mirar primero si está solo en su grupo o sin grupo.
Siempre se elige a los candidatos con menos revisiones asignadas hasta cubrir el «Objetivo de revisiones recibidas por entrega». Desde 1.0.1 hay dos formas de recorrer la cola. Sin regla de grupos ni de recíprocas (la configuración de fábrica), toda la cola se reparte junta: un revisor por entrega en cada vuelta y, a igualdad de carga, primero quienes entregaron después del autor; así la carga queda igualada. Con «mismo grupo», «grupos distintos» o «Evitar revisiones recíprocas», el reparto sigue siendo secuencial, entrega a entrega por orden de llegada (a igualdad, menos retiradas y entrega más antigua).
En los dos casos cada entrega recibe el mismo número de revisores, y las asignaciones que ya existen nunca se cambian.
«Revisiones que cada alumno debe completar» no interviene en el reparto: no limita ni garantiza cuántas se asignan a cada alumno.
Con asignación automática desmarcada no se encola ni se reparte nada automáticamente; el tutor asigna desde la página de cada entrega.
El emparejamiento se ejecuta al entregar (si la fase lo permite), en la tarea programada, al guardar la configuración y con el botón «Emparejar revisores ahora». Solo una ejecución a la vez por actividad, y cada ejecución se guarda entera o no se guarda: si falla a mitad no deja asignaciones sueltas y la siguiente lo reintenta.
Al revisor se le avisa cuando ya puede empezar: al asignar si la fase es de revisión, o al abrirse esta.

## Revisión
El revisor ve el trabajo sin nombre del autor en pantalla (los ficheros pueden contener datos que lo identifiquen), elige un nivel por cada criterio, puede comentar cada criterio y debe escribir un comentario general. Los comentarios se guardan tal como se escriben y se muestran como texto sin formato; hasta 1.1.0 se perdía lo escrito detrás de un signo «<» (fórmulas, código).
Los ficheros de la entrega solo los descarga el revisor emparejado cuando puede revisarla (fase de revisión abierta) o después de haberla revisado; durante la fase Asignación el enlace no funciona, igual que la pantalla no muestra el trabajo.
Una revisión enviada es definitiva: no hay borrador ni edición posterior.
La revisión propone una nota: suma de (puntos del nivel elegido × peso) dividida por la suma de (puntos máximos del criterio × peso), aplicada a «Calificación máxima de la entrega». El nivel más bajo no vale cero salvo que tenga 0 puntos.
El autor ve las revisiones como «Comentarios del revisor N», sin identidad. El tutor ve quién escribió cada una.

## Seguimiento automático (tarea programada cada 10 minutos)
En cada pasada, por cada actividad con cola pendiente, revisiones abiertas o plazo de revisión vencido sin publicar: empareja, avisa a revisores pendientes de aviso, envía recordatorios, retira y reasigna, escala y, en Programado, publica el feedback.
Recordatorio: uno solo por revisión asignada, pasados los días configurados.
Reasignación: pasados los días configurados se retira la revisión (el revisor recibe aviso) y la entrega vuelve a la cola mientras no acumule más de 3 revisiones retiradas y siga necesitando revisores.
Reloj de inactividad: en Programado cuenta desde el cierre de entregas (o desde la asignación si es posterior); en Manual, desde que se avisó al revisor de que ya podía revisar, es decir, al abrirse la fase Revisión o al asignarle la revisión si es posterior (corregido en 1.0.1; antes contaba desde la asignación); en Abierto, desde la asignación. Solo corre mientras se puede revisar.
En Programado, al vencer la fecha límite de revisión se cancelan sin aviso las revisiones abiertas.

## Escalado y respaldo
Solo se escalan entregas con cero revisiones recibidas, sin revisiones abiertas, sin nota fijada por el docente y no escaladas antes, cuando ocurre una de estas cosas: terminó el plazo de revisión (Programado), se alcanzaron 3 revisiones retiradas, o la entrega lleva en cola más días que el umbral de reasignación.
Escalar significa: si el respaldo por IA está activo y disponible, encargar a la IA la nota de la entrega; si no, enviar a los tutores un resumen con los alumnos afectados. La entrega aparece en «Requiere atención».
En Manual, el escalado solo ocurre en las fases Asignación y Revisión. Una vez en Feedback o Cerrada, las entregas sin revisar ya no se escalan solas.
Una entrega con alguna revisión pero sin llegar al objetivo nunca se escala: ni aviso a tutores ni respaldo por IA. Desde 1.0.1, si además no le queda ningún revisor asignado mientras el emparejamiento está permitido, aparece en «Requiere atención» como «Revisada parcialmente; sin revisores pendientes».
Si un tutor asigna a mano o vuelve a emparejar, la entrega sale del estado escalado y el ciclo puede repetirse.

## Nota
Nota de la entrega: media de las notas propuestas por las revisiones recibidas. Con IA activa y nota de IA disponible: media de pares × (100 − peso) % + nota de IA × peso %. Sin ninguna revisión: sin nota, salvo respaldo por IA con nota de IA, que entonces vale al 100 %.
Nota de revisión: (revisiones hechas ÷ requeridas, con tope 1) × «Calificación máxima de revisión». Con IA activa y valoraciones disponibles, se multiplica por la calidad media (0–100 %) de sus revisiones.
Nota final: entrega + revisión. Si la entrega no tiene nota, no hay nota final aunque el alumno haya revisado. Si el docente fija una nota, esa es la final.
Al cambiar máximos, pesos, puntuaciones, número de revisiones o ajustes de IA y guardar, todo se recalcula.

## Publicación
La nota llega al libro de calificaciones solo cuando el feedback está publicado para ese alumno; antes, el libro muestra vacío. La nota fijada por el docente se publica siempre al momento: el alumno la ve en el libro y, desde 1.1.1, también en la actividad, con la etiqueta de nota fijada; los comentarios y las notas propuestas por sus revisores siguen cerrados hasta que se publique el feedback.
El autor recibe un único aviso de «Feedback y nota disponibles», y solo cuando ese feedback puede leerse de verdad. Si el docente fija la nota antes, el alumno recibe otro aviso distinto, que habla solo de la nota («Tu docente ha fijado tu nota…»); guardar otra vez la misma nota no lo repite, y quitar la nota fijada no avisa.
En Programado la publicación la hace la tarea programada tras la fecha límite; sin cron, no se publica.

## Revisión por IA (opcional)
Usa el subsistema de IA de Moodle con la acción «Generar texto». El plugin no tiene clave, modelo ni conexión propia: proveedor, modelo, límites y registros son los del sitio.
Condiciones para que actúe: proveedor disponible, herramientas de IA permitidas en el curso (Moodle 5.1 o posterior), casilla activada en la actividad y política de IA aceptada por quien escribió el contenido.
Cuándo: tras cada revisión enviada, en segundo plano. Hace dos evaluaciones: la entrega revisada (una sola vez por entrega, a nombre del autor) y la calidad de esa revisión (a nombre del revisor). Ambas devuelven una nota de 0 a 100 y un comentario. Desde 1.1.1 una respuesta sin una nota válida dentro de esa escala (140, −5, un texto, nada) no se guarda: cuenta como un fallo, se reintenta más tarde y, si se agotan los reintentos, la nota queda sin la parte de IA. Nunca se convierte en 100 ni en 0.
Qué se envía: instrucciones del docente (o las de fábrica), nombre y descripción de la actividad, rúbrica con pesos y niveles; para calificar la entrega, su texto y el texto de sus ficheros legibles (desde 1.1.1 sin el nombre del fichero: solo su posición y su tipo); para valorar la revisión, los niveles elegidos y los comentarios del revisor y, solo con «Mostrar a la IA el trabajo revisado al valorar las revisiones» activado, también la entrega revisada (si es legible y su autor aceptó la política). El contenido de alumnos va marcado como no fiable, con orden de no obedecerlo.
«Mostrar a la IA el trabajo revisado al valorar las revisiones» (revisado el 15-12-2026): opción de cada actividad, apagada en las nuevas; al actualizar (y al restaurar copias anteriores a la opción) queda activada solo en las que ya tenían la revisión con IA. Solo tiene efecto si el administrador enciende el ajuste del sitio «Permitir que la IA vea el trabajo revisado al valorar las revisiones», que viene apagado (también tras una actualización por línea de órdenes); con él apagado, la IA nunca recibe el trabajo revisado y el formulario muestra la opción como no disponible, conservando el valor guardado. La descripción de ese ajuste lista las actividades con la opción activada. En Pluginia Connect, el resumen previo a aprobar avisa si la IA verá el trabajo revisado. Activada y permitida: la IA puede juzgar si la revisión se corresponde con el trabajo, pero esa petición se guarda a nombre del revisor con una copia del trabajo del autor, que las solicitudes de privacidad del autor no alcanzan. Apagada: cada petición lleva solo contenido de la persona a cuyo nombre la registra Moodle; la valoración juzga si la revisión es concreta, respetuosa y útil y si los niveles cuadran con sus comentarios, y un prompt que pida comparar con la entrega no tiene efecto. El aviso de privacidad que ven los alumnos indica qué modo usa la actividad.
Qué no se envía: nombres, correos ni identificadores de usuarios, ni (desde 1.1.1) los nombres de los ficheros adjuntos. Si el alumno escribe datos personales dentro de su trabajo, viajan con él.
Entregas no legibles (algún fichero que no es texto, .docx u .odt, texto vacío o demasiado largo): la IA no califica la entrega y no se reintenta. La revisión sí se valora, sin mostrar el trabajo a la IA.
Si el autor no ha aceptado la política, la evaluación queda en espera y se lanza cuando la acepta y abre la actividad.
Qué ve cada uno: el autor, la nota y el comentario de la IA sobre su entrega junto al feedback, con aviso de que es automática; el tutor, además, la valoración de cada revisión. El revisor no ve la valoración de sus revisiones.
Qué se guarda: nota y comentario de la IA por entrega y por revisión, y la fecha del intento. No se guarda la petición enviada ni la respuesta íntegra; el registro de uso de IA es el de Moodle.
Respaldo: si la IA no puede (política no aceptada, trabajo ilegible, fallos repetidos o respuestas repetidas sin una nota válida de 0 a 100), se avisa a los tutores y la entrega sigue sin nota. Si el alumno cambió su entrega mientras la IA la evaluaba, esa respuesta se descarta y se califica la versión nueva en el siguiente intento. Si el autor acepta la política después, el respaldo no se relanza solo.
La nota de respaldo se publica sin que un tutor la revise antes (decisión de producto: el respaldo viene apagado de fábrica y la ayuda del ajuste lo advierte). El tutor la ve en la página de la entrega y puede fijar otra nota. El registro de Moodle anota cada nota puesta por la IA, distinguiendo segunda revisión y respaldo.

## Avisos
Seis tipos, por notificación de Moodle y correo de fábrica: confirmación de entrega, revisión asignada, recordatorio, retirada de revisión, feedback y nota disponibles, y escalado a tutores. El aviso de nota fijada por el docente usa el tipo «feedback y nota disponibles» con un texto propio (desde 1.1.1), así que obedece a la misma preferencia del usuario. No se envían a usuarios suspendidos o borrados ni a quien no puede abrir la actividad.

## Permisos y roles
Estudiante: ver, entregar, revisar y ver su estado. Profesor sin edición, profesor y gestor: ver, panel del tutor, gestionar asignaciones, fijar notas y gestionar modo y fase. Añadir la actividad: profesor con edición y gestor.
La zona del alumno solo aparece a quien tiene asignados los permisos de alumno: un administrador o profesor no puede entregar ni revisar.
Con grupos separados, un tutor sin acceso a todos los grupos solo ve y recibe avisos de los alumnos de sus grupos. En la página de una entrega solo ve y puede elegir revisores de sus grupos; un revisor ya asignado de otro grupo aparece como «un alumno de un grupo que no puedes ver».

## Privacidad, copia y reinicio
Exporta la entrega, el feedback recibido (sin identidad de revisores) y las revisiones escritas, con todas sus fechas y, desde 1.1.1, el paso de la entrega por la lista de espera de revisores (estado, intentos y fechas). Borrar a un autor elimina trabajo y ficheros; borrar a un revisor quita identidad y comentarios y conserva la nota propuesta. Lo que otros alumnos escribieron al revisar el trabajo de un autor borrado se conserva: son datos de esos revisores. Desde 1.1.1, si la IA estaba evaluando algo de la persona borrada, la respuesta que llega después se descarta: no se guarda nota ni comentario, no se anota en el registro, no se avisa a los tutores, y una entrega ya desvinculada no vuelve a calificarse. Lo enviado a la IA lo exporta y borra el propio Moodle con los datos de cada alumno.
Peticiones de IA que guardan el trabajo de otro alumno: las de valoración de revisiones con el ajuste del sitio encendido y «Mostrar a la IA el trabajo revisado al valorar las revisiones» activado en la actividad, y todas las de versiones anteriores a la 1.1.0. Llevan la entrega revisada, y Moodle las conserva en el contexto de la actividad a nombre del revisor; las solicitudes del autor no las alcanzan y el plugin no las borra. Se localizan en el informe de uso de IA del sitio (no existe en Moodle 4.5) y se eliminan con las herramientas de privacidad de Moodle, siempre antes de borrar la actividad o el curso (después ya no las encuentran): borrado de datos del revisor (se lleva todos sus datos y no alcanza contextos con finalidad protegida sin caducar) o borrado del contexto de la actividad al caducar en el registro de datos. Lo explica también la página de ajustes del plugin.
Registro de Moodle: entrega creada o cambiada, revisión enviada o guardada de nuevo, entrega vista por un tutor, asignación manual, reencolado, emparejamiento lanzado por un tutor, nota fijada, cambio de fase, política de IA aceptada desde la actividad, entrega calificada por la IA (segunda revisión o respaldo) y revisión valorada por la IA.
La copia de seguridad incluye ajustes y rúbrica siempre, y entregas, revisiones y notas solo con datos de usuario. El reinicio de curso puede vaciar la actividad y desplaza las fechas.

## Resumen de actividades del curso (Moodle 5.0 o posterior)
Desde 1.0.2 la página de resumen de actividades del curso (Curso › Actividades) muestra una fila por actividad en lugar de «Información no disponible». Con 1.0.1 o anterior en Moodle 5.0+ ese aviso es lo esperado: recomendar actualizar. En Moodle 4.5 esa página no existe. No tiene ajustes.
- Para todos: «Fase» (Entrega, Asignación, Revisión, Feedback, Cerrada o, en Abierto, «Continua (autoformativa)») y «Fecha límite»: solo en Programado, el cierre de entregas durante Entrega y la fecha límite de revisión durante Revisión; en otro caso un guion.
- Profesorado (quien ve el panel del tutor): «Entregas» = alumnos con entrega sobre alumnos activos que pueden entregar; «Revisiones hechas» = revisiones completadas sobre revisiones asignadas no retiradas; «Acciones» = botón «Ver» al panel con un número de entregas que requieren atención, contando solo las escaladas al tutor que no tienen todas sus revisiones ni nota fijada por el docente (no cuenta las demás filas de «Requiere atención», por eso el número puede ser menor que el del panel).
- Alumnado: «Mi entrega» (estado de su entrega o «Sin entregar») y «Mis revisiones» (completadas sobre las requeridas), además de la calificación y la finalización estándar de Moodle.
- Con grupos separados, un profesor sin acceso a todos los grupos solo cuenta a los alumnos de sus grupos; si no pertenece a ningún grupo ve un guion.

## Crear o cambiar la actividad desde un asistente de IA (Pluginia Connect)
Desde 1.1.0. Pluginia Connect es otro plugin de Pluginia que conecta un asistente de IA (Claude, ChatGPT o Copilot) con Moodle. Su conexión de construcción de cursos puede crear actividades Peer Review Studio dentro de un plan de curso o sueltas, y cambiar las existentes, con los mismos ajustes que el formulario.
- Requisitos: Pluginia Connect 0.5.0 o posterior, con la conexión de construcción de cursos activada por el administrador (sus herramientas nacen apagadas), y Peer Review Studio 1.1.0 o posterior. Con una versión anterior el tipo de actividad no aparece entre los que el asistente puede crear.
- Permisos: los mismos que el formulario. Quien conecta el asistente necesita gestionar actividades en el curso y «Añadir una nueva actividad Peer Review Studio» (profesor con edición o gestor). El asistente nunca tiene más permisos que esa persona.
- Control: cada cambio se confirma en el asistente o se aprueba dentro de Moodle antes de aplicarse. El resumen previo lista los ajustes; de los prompts del docente solo muestra su longitud, no el texto.
- Qué puede ajustar: nombre, descripción, visibilidad, restricciones de acceso y finalización (comunes a cualquier actividad) y los ajustes propios: tipo de entrega, modo de flujo de trabajo, fase manual, las tres fechas, revisiones requeridas y objetivo por entrega, asignación automática, modo del grupo de revisores, recíprocas, días de recordatorio y de reasignación, las dos calificaciones máximas, calificación para aprobar, segunda revisión por IA, respaldo, peso de la IA, los dos prompts del docente, las dos condiciones de finalización propias y la rúbrica.
- Al crear, el modo de flujo de trabajo y la rúbrica son obligatorios; lo demás toma los valores de fábrica del formulario. Al cambiar, solo se envía lo que cambia y el resto se conserva tal como está guardado (también la calificación para aprobar y los prompts).
- La rúbrica enviada sustituye a la actual entera. Un prompt vacío vuelve al texto de fábrica del plugin.
- Qué no puede ajustar: nada del sitio (página «Revisión con IA», proveedor de IA de Moodle), el modo de grupo y el agrupamiento, ficheros (ni adjuntos ni imágenes subidas), ni las acciones del panel del tutor (emparejar, asignar a mano, retirar revisiones, fijar notas).
- Qué rechaza: lo mismo que el formulario, con las mismas reglas (ver «Validación» en la referencia de límites), y además los valores fuera de los topes propios del asistente. Si ya hay revisiones con la rúbrica, no deja quitar criterios ni niveles. El error vuelve al asistente indicando el ajuste afectado y el motivo, en inglés.
- Borrado: Pluginia Connect solo puede borrar, con aprobación en Moodle, una actividad que creó él mismo y que no tenga entregas, asignaciones de revisión ni notas.
- Sin Pluginia Connect, nada de esto se carga y el plugin funciona igual que en 1.0.2.

## Corregido en 1.1.1 respecto a 1.1.0
Sin cambios de ajustes, permisos, datos guardados ni del contrato con Pluginia Connect. Comprobado con las pruebas automáticas del plugin.
- IA: una nota fuera de la escala de 0 a 100 ya no se recorta a 100 o a 0; la respuesta se descarta y se reintenta. Las notas de IA guardadas con versiones anteriores no se recalculan: el plugin no conserva la respuesta original, así que no puede saberse cuáles se recortaron.
- IA y privacidad: una respuesta que llega después de borrar los datos de su autor o de su revisor, o de vaciar la actividad, se descarta. Antes podía volver a escribir nota y comentario en una fila ya vaciada.
- IA y privacidad: los nombres de los ficheros adjuntos ya no se envían al proveedor.
- Nota fijada por el docente: aviso propio que habla solo de la nota; el aviso de «Feedback y nota disponibles» ya no se gasta antes de tiempo y el alumno ve la nota fijada en la actividad.
- Revisiones: los comentarios ya no se cortan en un signo «<».
- Privacidad: la lista de espera de revisores figura en la declaración de datos y en la exportación.
Si el cliente tiene 1.1.0, estos comportamientos siguen presentes en su sitio: recomendar actualizar.

## Novedades de 1.1.0
- Creación y cambio de la actividad desde un asistente de IA con Pluginia Connect (apartado anterior).
- Las comprobaciones del formulario pasan a un lugar compartido con Pluginia Connect. Verificado: mismas reglas, mismos mensajes y mismos valores aceptados; el formulario se ve y se comporta igual. Sin cambios de ajustes del sitio, permisos ni datos.

## Novedades de 1.0.2
- Resumen de actividades del curso en Moodle 5.0 o posterior (apartado anterior). Sin cambios de ajustes, permisos ni datos.

## Corregido en 1.0.1 respecto a 1.0.0
- Modo Manual: recordatorios y retiradas ya no se adelantan por los días pasados en la fase Asignación.
- Reparto: con la configuración de fábrica la carga de revisiones queda igualada cuando se reparte una cola entera (por ejemplo, al cerrar las entregas en Programado).
- Entregas «Revisada parcialmente» sin nadie asignado: ahora se ven en «Requiere atención».
- Rúbrica: un peso menor que 0,1 o un criterio con etiqueta y sin niveles dan error en el formulario en lugar de cambiarse en silencio.
- Ayudas de recordatorio y reasignación: indican que en Manual el contador empieza al abrir la fase Revisión.
- Enlace al manual de configuración en los ajustes del sitio y en el formulario de la actividad.
Si el cliente tiene 1.0.0, estos comportamientos siguen presentes en su sitio: recomendar actualizar.

## Comportamientos conocidos de 1.1.1 que conviene tener presentes
Verificados leyendo el código; no reproducidos en Moodle para esta revisión.
- Con regla de grupos o de recíprocas, el reparto sigue siendo secuencial y puede dejar a algún alumno con menos revisiones asignadas que las requeridas y a otro con más. Rodeo: «Asignar manualmente».
- Modo Abierto: una entrega «Revisada parcialmente» que agota las reasignaciones sigue sin publicarse hasta completar el objetivo; no hay aviso por mensaje ni respaldo por IA, solo la fila en «Requiere atención». Rodeo: asignar a mano, bajar el objetivo o fijar la nota.
- El contador de revisiones retiradas de una entrega no se reinicia cuando un tutor vuelve a emparejar: tras 3 retiradas acumuladas, la siguiente revisión que caduque ya no se reasigna sola.
