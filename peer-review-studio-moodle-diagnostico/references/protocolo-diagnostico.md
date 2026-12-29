# Protocolo de casos

## Ficha mínima
Pedir solo lo que haga falta para la consulta; nunca claves ni acceso de administrador. Datos anonimizados.
- Versión de Moodle y del plugin.
- Modo de flujo de trabajo; si es Manual, fase actual; si es Programado, las tres fechas y la fecha de hoy.
- «Revisiones que cada alumno debe completar», «Objetivo de revisiones recibidas por entrega», asignación automática, modo del grupo de revisores, recíprocas, días de recordatorio y de reasignación.
- Máximos de entrega y de revisión; si hay IA: casilla, respaldo y peso.
- Número de alumnos con entrega; grupos y modo de grupo si se usan.
- Del caso concreto: estado de la entrega en el panel, revisiones recibidas y hechas, lo que aparece en «Requiere atención», el desglose de nota de la página de la entrega y el mensaje exacto en pantalla.
- Si el cron funciona: última ejecución de la tarea del plugin.
Para notas: los niveles elegidos en cada revisión recibida, o al menos la nota que propone cada una, y si hay nota de IA o nota fijada por el docente.

## Árbol: síntoma, causas, comprobación

### Nadie tiene revisores asignados
1. Programado y aún no ha pasado el cierre: es lo esperado; se reparte tras el cierre.
2. Manual en fase Entrega, Feedback o Cerrada: no se reparte; pasar a Asignación o Revisión.
3. Cron parado: ver la última ejecución de la tarea; probar «Emparejar revisores ahora».
4. Asignación automática desmarcada: aparece «Pendiente de asignación manual».
5. Menos de dos entregas: no hay a quién asignar.

### Una entrega no consigue revisores («No hay ningún revisor elegible»)
Mirar el resumen de bloqueados en la página de la entrega: no está en el mismo grupo, está en el mismo grupo, recíprocas bloqueadas, ya fue emparejado antes, ya no es participante activo. Causas: grupo pequeño, autor sin grupo con «mismo grupo», recíprocas en grupo pequeño, todos los candidatos ya pasaron por esa entrega, objetivo mayor que los candidatos.

### Un alumno no tiene nada que revisar o tiene menos de las requeridas
1. No ha entregado: no puede revisar.
2. Ha entregado tarde respecto a los demás (Abierto), o la actividad usa regla de grupos o de recíprocas (reparto secuencial), o el sitio sigue en 1.0.0.
3. Objetivo por entrega menor que las requeridas por alumno.
4. Reglas de grupo o recíprocas.
5. No tiene el permiso de revisar o está suspendido en el curso.
Comprobar la columna «Revisiones hechas» y los pendientes del alumno en el panel.

### Al alumno le han quitado una revisión
Superó los días de reasignación, o un tutor volvió a emparejar, o terminó el plazo. En Manual con la versión 1.0.0, comprobar cuánto tiempo pasó la actividad en fase Asignación antes de abrir Revisión (corregido en 1.0.1).

### No llegan recordatorios o avisos
Umbral a 0; ya se envió el único recordatorio; cron parado; correo saliente de Moodle; preferencias del usuario; la actividad está oculta o restringida para ese usuario; en Programado el reloj empieza en el cierre.

### El alumno no ve su nota o su feedback
1. Feedback no publicado: Programado antes de la fecha límite; Manual fuera de Feedback o Cerrada; Abierto con la entrega sin completar sus revisiones.
2. Programado con plazo vencido y cron parado.
3. Entrega sin ninguna revisión: no hay nota; ver si está escalada.
4. Abierto y «Revisada parcialmente» de forma indefinida: falta un revisor posible; mirar si aparece en «Requiere atención» como «Revisada parcialmente; sin revisores pendientes».
5. Ve la nota pero no los comentarios: el docente fijó su nota antes de publicarse el feedback (desde 1.1.1 la nota fijada se muestra sola en la actividad); los comentarios se abren al publicar.
Comprobar en la página de la entrega el texto «Esta nota todavía no es visible para el estudiante…».

### La nota no cuadra
Rehacer: nota de cada revisión por la rúbrica; media; mezcla con IA según el peso si hay nota de IA; nota de revisión por proporción y, con IA, por calidad; suma; o nota fijada por el docente. Causas frecuentes: el nivel más bajo no vale cero; pesos distintos de 1; la IA entró después y cambió la nota; nota de IA de 100 o de 0 guardada con 1.1.0 o anterior a partir de una respuesta fuera de escala (hipótesis: no se puede comprobar, el plugin no guarda la respuesta); revisión con calidad baja de IA; máximos cambiados; nota fijada por el docente; el alumno espera puntos de revisión sin tener nota de entrega.

### El libro de calificaciones está vacío
Mismo origen que el feedback no publicado, o suma de máximos igual a 0.

### No se puede activar la IA o no califica
1. Mensaje bajo la casilla: sin proveedor, o IA desactivada en el curso.
2. Autor o revisor sin aceptar la política de IA: «La revisión con IA está en espera…».
3. Entrega con un fichero no legible, vacía de texto o demasiado larga.
4. La entrega aún no ha recibido ninguna revisión: la IA actúa tras la primera.
5. Fallo o límite del proveedor, o respuestas sin una nota válida de 0 a 100 (desde 1.1.1 cuentan como fallo) o sin comentario (desde 1.2.0): reintentos en curso o abandonados; una calificación abandonada solo se retoma con una revisión posterior si el administrador encendió la función opcional de reanudación (desde 1.2.0); pedir al administrador la prueba de IA y las tareas en segundo plano, y revisar que el prompt no pida otra escala.
6. Respaldo: solo actúa con cero revisiones y tras el escalado. Desde 1.2.0, si el proveedor falla, reintenta solo una vez al día antes de avisar a los tutores, los días del ajuste del sitio (3 en una instalación nueva; ninguno en un sitio que actualizó desde una versión anterior, salvo que el administrador lo haya cambiado): pedir ese valor. Con días fijados, una entrega sin nota y sin aviso durante esos días es lo previsto; con «Ninguno», el aviso llega al abandonar el primer día. Si un docente fijó la nota, el respaldo ya no actúa.

### El asistente de IA no puede crear o cambiar la actividad (Pluginia Connect)
1. Pluginia Connect anterior a 0.5.0, o la conexión de construcción de cursos apagada por el administrador: el asistente no ve herramientas para crear actividades.
2. Peer Review Studio anterior a 1.1.0: el tipo no aparece entre los que puede crear; actualizar.
3. Permisos: quien conectó el asistente no puede gestionar actividades en el curso o no tiene «Añadir una nueva actividad Peer Review Studio».
4. Rechazo de validación (el asistente recibe el ajuste afectado y el motivo): falta el modo de flujo de trabajo o la rúbrica al crear; Programado sin cierre o sin fecha límite de revisión, o con fechas en mal orden; reasignación igual o menor que el recordatorio; calificación para aprobar mayor que la suma de máximas; IA activada con la IA desactivada en el curso o sin proveedor; criterio con menos de 2 niveles o sin nivel por encima de 0; valores fuera de los topes del asistente; quitar criterios o niveles de una rúbrica ya usada.
5. Cambio pendiente: la acción espera la confirmación en el asistente o la aprobación en Moodle.
6. Se quiere cambiar algo que el asistente no alcanza (proveedor de IA, modo de grupo, ficheros, acciones del panel): hacerlo a mano.
Pedir: versiones de Pluginia Connect y del plugin, el mensaje literal que devolvió el asistente y qué se intentaba.

### El profesor no puede entregar ni revisar al probar
Esperado: usar una cuenta con rol de estudiante.

## Grado de certeza
Confirmado: evidencia directa del caso más regla documentada. Probable: mecanismo compatible, pendiente de una comprobación concreta. No comprobable: falta un dato decisivo; decir cuál.

## Escalamiento al mantenedor
Preparar una ficha con versión, modo y ajustes relevantes, síntoma, comportamiento esperado, pasos anonimizados para reproducirlo, ajustes ya probados con su resultado, y criterio de aceptación. Sin código, sin datos personales. No afirmar que se ha enviado.
