# Protocolo de casos

## Ficha mínima
Pedir según la consulta, nunca todo de golpe:
- Versión de Moodle y del plugin (Administración del sitio › Extensiones › Vista general de extensiones).
- Qué opciones de Exam Guard tiene marcadas ese cuestionario y el número de infracciones para bloquear.
- Navegador y sistema del estudiante, y si es un ordenador, un móvil o una tableta.
- El texto exacto del mensaje o del aviso que se ve, y en qué pantalla: página del cuestionario, primera pantalla de la página segura, «Antes de empezar» (qué pasos están en verde) o durante el examen.
- Para un caso ya ocurrido: el estado de la sesión en el informe, cuántas sesiones tiene ese estudiante en ese cuestionario y los textos de la cronología con su nivel y su hora, sin nombres.
- Para una puntuación: los recuentos del «Resumen» de la página de evidencias, el tiempo fuera del examen y la frase con el número de imágenes.
- Para la segunda cámara: qué mensaje muestra el móvil.
- Para problemas del profesorado: su rol en el curso, el modo de grupos del cuestionario y qué ve exactamente (sin enlaces, acceso denegado, lista incompleta).
- Para todo el sitio a la vez: si el sitio va por HTTPS, si hubo cambios recientes en el servidor web o en un proxy, y cuándo se ejecutó por última vez la tarea «Cerrar las sesiones de Exam Guard sin actividad y eliminar las evidencias antiguas».
No pedir imágenes de la cámara, de la pantalla ni de la segunda cámara, fotos de identidad, nombres, correos, direcciones IP ni el código QR de una sesión.

## Árbol síntoma → causas → comprobación → acción

### El estudiante no puede empezar: «Este cuestionario solo se puede hacer en la página segura de examen.»
Causa: se envió el formulario previo al intento fuera de la página segura. Fuera de ella esa comprobación no se supera nunca.
Comprobar: si en ese aviso se ve el botón «Abrir la página segura de examen».
Acción: pulsar «Abrir la página segura de examen». Si junto al aviso aparece también el botón normal de empezar el intento, los scripts de la página no se han cargado (el plugin lo oculta con un script): probar otro navegador o sin extensiones que bloqueen scripts; tras instalar o actualizar, purgar las cachés de Moodle es la comprobación habitual (hipótesis, no un hecho del plugin).

### El estudiante abrió el intento en otra pestaña, desde un enlace directo o desde el historial
Síntomas: vuelve a salir el aviso con «Abrir la página segura de examen», o el navegador salta solo a la página segura, o la página queda en blanco un instante.
Causa: comportamiento previsto. Las páginas del intento solo se sirven dentro de la página segura, aunque esta siga abierta en otra pestaña.
Acción: volver a la pestaña de la página segura si sigue abierta. Si se abre la página segura de nuevo y se pulsa «Continuar», la sesión anterior termina y la primera pestaña dirá «Sesión finalizada»; el intento continúa en la nueva y queda anotado como vuelta a un intento sin terminar.

### «Tu navegador no permite hacer este examen…» y no se puede aceptar
Causas: el navegador no puede hacer algo que el cuestionario pide: abrir una cámara, compartir la pantalla, decir cuántas pantallas hay conectadas o ponerse en pantalla completa. También ocurre si el sitio no va por HTTPS: en una página no segura el navegador no ofrece la cámara ni la pantalla compartida, y la página lo trata como navegador no válido.
Comprobar: navegador y dispositivo; qué opciones tiene el cuestionario; si le pasa a un estudiante o a todos. «Bloquear pantallas adicionales» viene marcada de fábrica y es el motivo más probable en navegadores distintos de Chrome y Edge; «Imágenes de la pantalla», en móviles y tabletas.
Acción: usar una versión reciente de Chrome o Edge en un ordenador. Si la institución quiere admitir otros navegadores, el profesor tiene que desmarcar las opciones que esos navegadores no pueden cumplir, sabiendo que esa protección deja de existir para todos en ese cuestionario.
No afirmar que un navegador concreto funcionará sin haberlo probado.

### «Continuar» está desactivado en la primera pantalla
Causas: no se ha marcado «He leído esta información y acepto hacer el examen en estas condiciones.»; o el navegador no es válido (la casilla está desactivada y se ve el mensaje anterior).

### «No se ha podido iniciar la sesión protegida. Comprueba tu conexión e inténtalo de nuevo…»
Es el mensaje general de la página ante cualquier fallo al pulsar «Continuar». A continuación de él, en el mismo aviso, la página muestra el motivo concreto que da el servidor: pedir el texto completo. Según lo que siga:
- «Has iniciado demasiadas sesiones en este cuestionario en la última hora. Espera un rato o avisa a tu profesor.»: ese usuario ha iniciado 20 en ese cuestionario en la última hora.
- «Pluginia Exam Guard ha bloqueado tu examen por el número de infracciones registradas…»: su sesión más reciente está bloqueada; tiene que desbloquearla un profesor.
- «Pluginia Exam Guard no está activo para ti en este cuestionario.»: el cuestionario dejó de estar protegido para esa persona mientras tenía la página abierta (se desactivó la opción o se le dio el permiso de hacerlo sin Exam Guard). Volver al cuestionario y entrar de nuevo.
- Otro texto de Moodle, o nada: sin conexión con el servidor, sesión de Moodle caducada o un permiso que falta.
Comprobar: si no se tiene el texto, en el informe, cuántas sesiones tiene esa persona en la última hora y si la última está «Bloqueada»; si recargando la página aparece un aviso del cuestionario.
Acción: si son demasiadas sesiones, averiguar por qué se reinicia tanto (recargas, una comprobación que no pasa, otro dispositivo abierto con la misma cuenta) y esperar a que haya menos de 20 en la última hora. Eliminar sesiones de esa persona también baja la cuenta, pero borra sus evidencias sin vuelta atrás: solo como último recurso y por decisión del profesorado.

### La página segura muestra un aviso del cuestionario y solo «Volver al cuestionario»
Causa: el propio cuestionario no permite el intento ahora (fechas, intentos agotados, otra restricción) o la sesión está bloqueada.
Acción: resolver lo que diga el aviso; si es el bloqueo, ver más abajo.

### Cámara: «No se ha podido abrir la cámara. Permite su uso en la barra de direcciones del navegador…»
Causas: permiso denegado en el navegador o en el sistema; otra aplicación usa la cámara; no hay cámara; la cabecera `Permissions-Policy` del servidor no permite `camera`.
Comprobar: si le pasa a un estudiante (su equipo) o a todos (el servidor).
Acción: permitir la cámara para el sitio en el navegador, cerrar otros programas de videollamada y pulsar de nuevo «Permitir la cámara».

### Foto de identidad: «No se ha encontrado ninguna cara…», «…más de una cara…» o «No se ha podido enviar la imagen…»
Causas: con las opciones de caras, la foto debe mostrar exactamente una cara (mala luz, cara fuera de plano, otra persona o un retrato detrás). El envío falla sin conexión, si se repite antes de 2 segundos o si la sesión ya tiene 5 fotos de identidad.
Acción: mejorar la luz, quedarse a solas frente a la cámara y repetir. Tras muchas repeticiones, recargar la página empieza una sesión nueva.

### Pantalla: «La pantalla no se está compartiendo. Pulsa el botón y acepta la petición del navegador.»
Causas: se canceló el diálogo del navegador; el sistema no da permiso al navegador para grabar la pantalla; la cabecera `Permissions-Policy` no permite `display-capture`.
Acción: pulsar «Compartir mi pantalla» y aceptar. Si el diálogo no llega a salir en ningún equipo, revisar el servidor.

### Pantalla: «Has compartido una ventana o una pestaña…»
Causa: se eligió una ventana o una pestaña, o el navegador no dice qué se ha compartido. Solo se acepta una pantalla entera.
Acción: pulsar de nuevo y elegir «Toda la pantalla». Si el navegador no ofrece esa opción, Chrome o Edge en un ordenador.

### «Hay más de una pantalla conectada…» no se pone en verde
Causa: el navegador ve otra pantalla: monitor externo, proyector, televisor o proyección inalámbrica.
Acción: desconectarla o detener la proyección; el paso se actualiza solo cada dos segundos.

### La segunda cámara no conecta
Seguir el mensaje que muestre el móvil:
- «Este enlace de la segunda cámara no es válido, ha caducado o pertenece a otro usuario…»: el móvil entró con otra cuenta; el código es de una sesión anterior (la página del ordenador se recargó o se abrió de nuevo); o la sesión ya terminó o está bloqueada. Acción: entrar en el móvil con la misma cuenta que hace el examen y escanear el código que muestra ahora el ordenador.
- «No se ha podido abrir la cámara…»: permiso de cámara denegado en el móvil, o el navegador del móvil no puede usar la cámara en ese sitio (HTTPS).
- Nada, solo el botón: falta pulsar «Iniciar la cámara».
- «Las imágenes no están llegando. Comprueba la conexión de tu móvil.»: tres envíos fallidos seguidos.
- El móvil no llega a abrir la página: tiene que poder abrir el sitio con la misma dirección que el ordenador (hipótesis a comprobar: sitio solo accesible desde una red interna, lector de códigos que abre un navegador donde no se ha iniciado sesión).
En el ordenador, el paso sigue en «Esperando la primera imagen de tu móvil…» hasta que el servidor recibe una imagen.
El plugin muestra un código QR; no muestra el enlace escrito. No pedir al estudiante que comparta ese código.

### «Empezar el examen» sigue desactivado
Causa: algún paso de «Antes de empezar» no está en verde.
Comprobar paso por paso: «Cámara y foto de identidad» necesita dos pulsaciones, «Permitir la cámara» y después «Hacerme la foto», hasta «Foto de identidad guardada.»; «Compartir pantalla» necesita «Se está compartiendo toda la pantalla.»; «Una sola pantalla», «Solo hay una pantalla conectada.»; «Segunda cámara (tu móvil)», «La segunda cámara está enviando imágenes.».
Un paso puede volver atrás: si se deja de compartir la pantalla o la cámara se corta antes de empezar, o si el móvil deja de enviar imágenes.

### «Todavía no se ha podido abrir el examen…» al pulsar «Empezar el examen»
Causas: el navegador no concedió la pantalla completa (ajuste del navegador o cabecera `Permissions-Policy` sin `fullscreen`); no hay conexión con el servidor; al servidor no le ha llegado alguna imagen exigida; la sesión terminó entretanto (por ejemplo, se abrió otra en otra pestaña).
Acción: pulsar de nuevo. Si se repite, recargar la página y repetir los pasos.

### El examen se queda oculto: «Has salido de pantalla completa»
Causa: se salió de pantalla completa (tecla Escape, cambio de aplicación, un diálogo). Cada salida es una infracción.
Acción: «Volver a pantalla completa».

### El examen se queda oculto: «Segunda pantalla detectada»
Causa: se conectó otra pantalla o una proyección durante el examen. Cada conexión es una infracción.
Acción: desconectarla; el aviso desaparece solo. No tiene botón.

### El examen se queda oculto: «La cámara o la pantalla compartida se han detenido»
Causas: se pulsó «dejar de compartir» en el navegador; se desconectó o se tapó por software la cámara; se retiró el permiso; el equipo entró en reposo (hipótesis). Cada parada es una infracción.
Acción: «Activar de nuevo» y aceptar lo que pida el navegador, eligiendo otra vez toda la pantalla. Si se elige una ventana o una pestaña, el aviso sigue sin dar más explicación.

### «Abriendo el examen…» no desaparece, o sale «Problema al abrir el examen»
Causas: la página del intento no carga (conexión); la página segura tuvo que repetir la comprobación previa o devolver el examen a su sitio más de tres veces en un minuto; la sesión dejó de ser válida para ese intento.
Acción: «Intentar de nuevo». Si persiste, «Volver al cuestionario» y abrir otra vez la página segura. Las respuestas dadas siguen en el intento.
Si le ocurre a todo el mundo desde el principio, anotar versión, navegador y qué se ve, y revisar con quien administra el servidor si algo impide que el sitio muestre sus propias páginas dentro de un marco (hipótesis).

### «Examen bloqueado»: sesión bloqueada tras N infracciones
Causa: la sesión alcanzó el número de «Bloquear al llegar a este número de infracciones». En la página del cuestionario el estudiante ve «Pluginia Exam Guard ha bloqueado tu examen por el número de infracciones registradas…» y no tiene botón para intentarlo.
Comprobar: en el informe, la fila con estado «Bloqueada»; en sus evidencias, qué infracciones la llenaron.
Acción (profesor con el permiso «Desbloquear sesiones de Exam Guard»): «Desbloquear» en la fila del informe o en la página de evidencias, y confirmar. Después el estudiante abre de nuevo la página segura, repite las comprobaciones y continúa el mismo intento con el contador a cero.
Avisar: el tiempo del cuestionario ha seguido corriendo; si procede compensarlo, se hace con las herramientas del propio cuestionario de Moodle, no con el plugin. Si el bloqueo se repite por causas inocentes, valorar un número mayor para ese cuestionario.
Lo que estaba escribiendo: al bloquearse, la página pide al cuestionario que guarde lo escrito desde su último guardado automático y retira el examen unos 2 segundos después. No es una garantía: sin conexión en ese momento, o con el guardado automático de los cuestionarios desactivado en el sitio, queda lo que ya estaba guardado.
Si el profesor no ve «Desbloquear»: le falta el permiso, la sesión no está bloqueada o, con grupos separados, el estudiante no es de sus grupos.

### El estudiante cerró la página, se le apagó el equipo o perdió la conexión
Hechos: el intento sigue en curso con sus respuestas. La sesión queda «Finalizada» si la página pudo avisar al cerrarse; si no, sigue «En curso» hasta que la tarea la cierra como «Abandonada».
Acción: volver al cuestionario, «Abrir la página segura de examen», aceptar y repetir las comprobaciones. Continúa el mismo intento en una sesión nueva.
Qué queda registrado: la sesión nueva anota la advertencia «Volvió a un intento que una sesión anterior dejó sin terminar» (5 puntos menos en esa sesión; no cuenta para el bloqueo). Si la página siguió abierta y el silencio superó el margen, la infracción «La página del examen dejó de responder durante un tiempo» (5 puntos menos, hasta 15; cuenta para el bloqueo).
El tiempo del cuestionario no se detiene. Si las desconexiones son frecuentes en el grupo, valorar subir «Segundos sin señal de actividad».

### «Sesión finalizada» sin haber enviado el examen
Causas: el mismo usuario inició otra sesión en ese cuestionario (otra pestaña, otro navegador u otro dispositivo); alguien eliminó la sesión; la tarea la cerró tras un silencio largo; el examen salió hacia otra página; caducó la sesión de Moodle.
Comprobar: en el informe, las sesiones de ese estudiante y sus horas.
Acción: abrir de nuevo la página segura. Dos sesiones casi simultáneas del mismo usuario merecen una mirada del profesorado.

### No se puede pegar ni copiar en una respuesta
Causa: «Pantalla completa y bloqueo del portapapeles» lo impide también dentro del editor de las preguntas de ensayo. Es lo previsto; cada intento queda como advertencia.
Acción: si el examen necesita pegar texto, desmarcar esa opción en ese cuestionario (se pierde también la pantalla completa obligatoria).

### La segunda cámara se para a mitad del examen o el móvil dice «El examen ha terminado» antes de tiempo
El tope de imágenes no es la causa: al llegar a él el móvil sigue enviando y contando como presente.
Causas: la sesión del ordenador ya no está abierta porque terminó, se bloqueó o se sustituyó por otra (recargar la página segura o abrirla en otro sitio crea una sesión nueva con un código nuevo); el móvil se bloqueó, se quedó sin batería o sin red (entonces no cambia el mensaje, o dice que las imágenes no llegan).
Comprobar: en el informe, las sesiones de esa persona y sus horas; en la cronología, «La segunda cámara dejó de enviar imágenes» y «Sesión bloqueada».
Acción: si hay una sesión nueva, escanear su código con el móvil. Móvil enchufado, con la página abierta y la pantalla encendida.

### Hay menos imágenes de la segunda cámara de las esperadas
Es lo previsto en exámenes largos. El móvil envía una imagen cada «Segundos entre imágenes de la cámara», pero en un cuestionario con límite de tiempo el servidor guarda una por cada intervalo alargado (tabla de la referencia de límites: con los valores de fábrica, más o menos una por minuto en un examen de 2 horas), y ninguna más cuando la sesión llega a «Imágenes de cada tipo en una sesión». Las que no se guardan sirven para saber que el móvil sigue ahí.
Comprobar: límite de tiempo del cuestionario, los dos ajustes del sitio y las horas de la galería «Segunda cámara». Si además hay advertencias «La segunda cámara dejó de enviar imágenes», entonces sí hubo cortes del móvil.
Acción: ninguna si los huecos coinciden con el intervalo alargado. Para tener imágenes más seguidas, subir «Imágenes de cada tipo en una sesión» antes del examen, contando con el espacio en disco.

### Faltan imágenes de la cámara o de la pantalla al final del examen
Causas: se alcanzó «Imágenes de cada tipo en una sesión» (cuestionario sin límite de tiempo, muchas imágenes por incidencias, o un tope bajo); la cámara o la pantalla estuvieron detenidas; fallos de conexión.
Comprobar: la frase del resumen con el número de imágenes frente al tope; huecos en las horas de las galerías. En una sesión antigua, descartar antes que las imágenes se hayan eliminado por su plazo (síntoma «Una sesión ya no muestra imágenes»).
Acción: poner límite de tiempo al cuestionario (el intervalo se reparte solo) o subir el tope. El examen y los eventos no se ven afectados por llegar al tope.

### Un profesor no ve «Informe de Exam Guard» ni el panel, o recibe un error de permisos
Causas: su rol no tiene «Ver los informes y las evidencias de Exam Guard» (de fábrica lo tienen Profesor, Profesor sin permiso de edición y Gestor; un rol propio no lo tiene hasta que se le da); el cuestionario no tiene «Pluginia Exam Guard» en «Sí» (los enlaces solo salen en cuestionarios protegidos).
Acción: dar el permiso al rol o revisar la opción del cuestionario.

### El informe o el panel no muestran a algunos estudiantes, o un enlace a unas evidencias da error de permisos
Causa: el cuestionario usa grupos separados y ese profesor no puede acceder a todos los grupos: solo ve a los miembros de sus grupos, y a nadie si no pertenece a ninguno.
Comprobar: modo de grupos del cuestionario; grupos del profesor; si su rol puede acceder a todos los grupos.
Acción: añadir al profesor al grupo, cambiar el modo de grupos o dar a su rol el acceso a todos los grupos. Es una decisión del centro.

### No aparecen «Desbloquear», «Eliminar» o los botones de descarga
Cada uno pide su permiso. De fábrica, el Profesor sin permiso de edición puede ver y desbloquear, pero no descargar ni eliminar. «Desbloquear» solo sale en sesiones «Bloqueada».

### Las imágenes de las evidencias no se ven
Causas: quien mira no tiene el permiso de ver los informes o, con grupos separados, el estudiante no es de sus grupos (las imágenes se sirven con las mismas reglas que el informe); la sesión ya se eliminó.
Si las galerías no existen: ese cuestionario no tenía marcadas las imágenes, o la sesión no llegó a tomar ninguna.

### Panel en directo vacío, con «Sin respuesta» o con un aviso de error
- «Ahora mismo nadie está haciendo este cuestionario en la página segura de examen.»: no hay sesiones «Lista», «En curso» ni «Bloqueada». Quien está todavía en «Antes de empezar» no aparece.
- «Sin respuesta»: esa página segura lleva más tiempo que el margen sin comunicarse (red, equipo en reposo, navegador cerrado de golpe). La tarjeta sigue hasta que la tarea cierra la sesión o el estudiante vuelve.
- «No se ha podido actualizar el panel. Se volverá a intentar en unos segundos.»: fallo de conexión de quien mira o sesión de Moodle caducada.
- Sin miniatura: el cuestionario no toma imágenes de la cámara o aún no hay ninguna.
El panel no se actualiza mientras su pestaña está en segundo plano.

### Sesiones «En curso» de alguien que ya se fue, o muchas sesiones por estudiante
«En curso» de más: la tarea que las cierra pasa una vez por hora y exige 10 minutos de silencio; comprobar que el cron funciona.
Muchas sesiones: cada «Continuar» crea una. Varias sesiones cortas indican recargas o comprobaciones que no pasaban; mirar sus horas y cronologías.
Sesiones «Pasando las comprobaciones» sin más: alguien aceptó y no llegó a empezar.

### La puntuación de integridad parece baja
Hacer la cuenta con el «Resumen» de la página de evidencias y la tabla de la referencia de límites: recuento, puntos por cada uno, tope y puntos restados; sumar también el tiempo fuera del examen y la parte de imágenes sin cara.
Causas que conviene contrastar antes de sacar conclusiones (hipótesis, el plugin no distingue el motivo): avisos del sistema u otros programas que quitan el foco a la ventana; salidas de pantalla completa por una tecla; cortes de conexión y vueltas al intento; mala iluminación o mirar al teclado o al papel con el recuento de caras; un umbral de similitud alto con la comparación de caras; un móvil de segunda cámara que se quedó sin red, sin batería o con la pantalla bloqueada.
Comprobar: las imágenes de pantalla y de cámara tomadas en el momento de cada salida (se toman a propósito) y la duración de cada ausencia en «Volvió al examen». Si ya pasó el plazo de conservación de las imágenes (7 días de fábrica desde el inicio de la sesión), solo quedan la cronología y los recuentos: decirlo, y no dar por visto lo que ya no se puede ver.
Decir siempre: la puntuación ordena qué sesiones revisar; no es un veredicto y no cambia ninguna calificación.

### La valoración dice «Probablemente automatizado» o «Algunos indicios»
Mirar qué la alimenta en el resumen:
- «Navegador controlado por un programa de automatización» o «Respuestas con la palabra oculta para asistentes de IA»: una sola vez basta para «Probablemente automatizado».
- «Preguntas con entrada generada por un programa»: una, «Algunos indicios»; cinco o más, «Probablemente automatizado».
- «Respuestas que cambiaron sin que nadie escribiera ni hiciera clic»: una, «Algunos indicios»; tres o más, «Probablemente automatizado».
- «Páginas respondidas más rápido de lo que lee una persona»: dos o más, «Algunos indicios».
Comprobar en la cronología en qué preguntas ocurrió y contrastar con las imágenes de pantalla de esos minutos y con las respuestas del intento.
Hipótesis legítimas que el plugin no puede descartar por sí mismo: herramientas de accesibilidad o de dictado que escriben sin el teclado de la página, autocompletado o gestores que rellenan campos, extensiones que añaden elementos a todas las páginas, y páginas de una sola pregunta de opción respondidas de un vistazo. Preguntar al estudiante qué herramientas usa.
La palabra oculta en una respuesta escrita es el indicio más específico: es inventada y distinta en cada sesión. Aun así decide una persona.
Decir siempre: es una orientación, nunca un veredicto, y el plugin no toca la calificación.

### La puntuación del informe y la de la página de evidencias no coinciden, o el informe muestra un guion
Guion: la sesión sigue abierta; la puntuación se guarda al terminar o bloquearse.
Diferencia: la página de evidencias vuelve a calcular con los datos y el umbral de similitud de ahora; el informe conserva lo calculado al cerrar la sesión.

### Una sesión ya no muestra imágenes, o faltan las fotos de una sesión antigua
La sesión sigue en el informe con su cronología y su puntuación, pero no tiene galerías ni «Identidad», o la frase «Imágenes guardadas» da ceros.
Causa más probable: venció «Días de conservación de las imágenes» (7 de fábrica), contado desde el inicio de la sesión. Es lo previsto: se eliminan las imágenes de la cámara, de la pantalla y de la segunda cámara y la foto de identidad, y se conserva todo lo demás; la puntuación no cambia.
Comprobar primero: el valor de ese ajuste y la fecha de inicio de la sesión. En la página de evidencias, «Imágenes ya eliminadas por haber terminado su plazo de conservación: N.» lo confirma.
Otras causas si no aparece esa frase: el cuestionario no tenía marcadas opciones que tomen imágenes, o el estudiante no llegó a pasar las comprobaciones.
Acción: nada recupera esas imágenes desde el plugin; solo una copia de seguridad del sitio, que es asunto de quien administra el servidor. Para los próximos exámenes, revisar las imágenes dentro del plazo o fijar un plazo mayor, con el responsable de protección de datos. Alargar el plazo ahora no devuelve nada.

### Las imágenes no se eliminan cuando deberían
Causas: el plazo se cuenta desde el inicio de la sesión, no desde el final del examen ni desde la última visita; la tarea «Cerrar las sesiones de Exam Guard sin actividad y eliminar las evidencias antiguas» se ejecuta una vez cada hora y necesita el cron de Moodle; «Días de conservación de las imágenes» está en 0 (entonces duran tanto como las evidencias).
Comprobar: el valor del ajuste; la fecha de inicio de la sesión; en la página de evidencias, «Las imágenes se eliminarán automáticamente el (fecha).»; con quien administra el sitio, cuándo se ejecutó la tarea por última vez. Si esa fecha ya pasó y las imágenes siguen ahí, la tarea no se ha ejecutado desde entonces.
Acción: poner en marcha el cron o ejecutar la tarea. Para quitar antes las imágenes de una sesión concreta solo existe «Eliminar la sesión y las evidencias», que se lleva todo y no se puede deshacer: decisión del profesorado.

### Han desaparecido evidencias
Si lo que falta son solo las imágenes y la sesión sigue en el informe, es el síntoma anterior «Una sesión ya no muestra imágenes». Causas de que falte la sesión entera, de más a menos frecuente:
- Plazo de conservación: «Días de conservación de las evidencias» (90 de fábrica), contado desde el inicio de la sesión.
- Se borró el intento del cuestionario: sus sesiones se borran con él. Las de vista previa desaparecen cuando Moodle borra el intento de vista previa.
- Se borró el cuestionario.
- Alguien con permiso eliminó la sesión: el registro de Moodle guarda «Sesión protegida eliminada» con quién y cuándo. Los borrados por plazo o por borrar el intento no dejan ese evento.
- Una solicitud de borrado de datos personales.
- No han desaparecido: quien mira no ve a ese estudiante por los grupos, o el cuestionario se puso en «No» y ya no muestra los enlaces.
Acción: nada recupera una evidencia eliminada desde el plugin; solo una copia de seguridad del sitio, que es asunto de quien administra el servidor. Para el futuro, ajustar el plazo y exportar o revisar a tiempo.

### No aparece «Comparar la cara con la foto de identidad» en el cuestionario
Causa: «Permitir la comparación de caras» está desactivado para el sitio, como viene de fábrica.
Acción: no es un fallo. Solo un administrador puede permitirla, y antes debe revisarse con el delegado de protección de datos: es un tratamiento de datos biométricos. Si aparece pero está atenuada, falta marcar «Imágenes de la cámara».

### Muchas imágenes «sin cara» o que «no se parecen», o imágenes sin dato de caras
Sin cara o varias caras: es el recuento hecho en el navegador del estudiante; mirar las imágenes marcadas antes de concluir nada.
No se parece: similitud por debajo del umbral del sitio; cambios de luz, de postura o de gafas pueden bajarla (hipótesis). Revisar el umbral con varias sesiones delante, no con una.
Sin dato de caras ni de similitud en ninguna imagen: el detector no llegó a cargarse en ese dispositivo, o las opciones de caras no estaban marcadas. El examen funciona igual.

### La trampa para asistentes de IA no ha marcado nada, o ha marcado a alguien
No marca: la palabra se busca en las respuestas al enviar el intento, en todas las versiones de Moodle admitidas; no detecta una foto de la pantalla ni una IA que ignore la instrucción.
Marca: en la cronología, «Una respuesta contiene la palabra oculta destinada a los asistentes de IA». Revisar la respuesta en el intento.

### Nadie puede usar la cámara, compartir pantalla o entrar en pantalla completa, en ningún equipo
Causas: el sitio no va por HTTPS (entonces lo que se ve es «Tu navegador no permite hacer este examen…» en cuestionarios con cámara o pantalla compartida); el servidor web o un proxy envían una cabecera `Permissions-Policy` que no permite `camera`, `display-capture`, `fullscreen` o `window-management` para el propio sitio (entonces se ven los mensajes de cámara, de pantalla o de «Todavía no se ha podido abrir el examen…» aunque el estudiante acepte todo).
Comprobar: con quien administra el servidor, las cabeceras de respuesta del sitio.
Acción: permitir esas cuatro funciones para el propio sitio. Si la segunda pantalla no se detecta en Chrome o Edge en ningún equipo, revisar `window-management` (hipótesis razonada: el plugin no puede distinguir «no hay segunda pantalla» de «el navegador no me deja saberlo»).

### Comportamientos extraños con la seguridad del navegador del cuestionario o con Safe Exam Browser
Causa: la documentación del plugin pide no combinarlos: cada uno quiere ser el dueño de la ventana. El plugin no lo comprueba ni avisa.
Acción: en ese cuestionario, dejar la seguridad del navegador sin ventana emergente y no exigir Safe Exam Browser; o no usar Exam Guard en él.

### Un ajuste del sitio «no hace efecto»
Causas: el valor no llegó a guardarse por estar fuera de rango (la página de ajustes muestra «Escribe un número entero entre (mínimo) y (máximo).» y conserva el anterior); los intervalos entre imágenes solo cuentan para las páginas abiertas después; el intervalo se alarga solo en cuestionarios con límite de tiempo, también para lo que se guarda de la segunda cámara.
Comprobar: volver a abrir la página de ajustes y leer el valor que quedó guardado.

### Las evidencias ocupan mucho espacio
Hechos: cada imagen ocupa hasta 400 KB y una sesión puede guardar, de fábrica, hasta 455.
Hechos: las imágenes se eliminan solas a los «Días de conservación de las imágenes» (7 de fábrica) si el cron funciona; lo que queda después ocupa muy poco.
Acción: comprobar que la tarea programada se ejecuta y que ese plazo no está en 0 ni es muy largo; bajar «Imágenes de cada tipo en una sesión» o subir los intervalos. Acortar el plazo de las imágenes elimina sin vuelta atrás las de sesiones anteriores: avisarlo antes.

## Qué no se puede confirmar desde fuera
- Que un estudiante copió o no copió.
- Qué herramienta concreta produjo un indicio de automatización o un cambio de foco.
- Que no hubiera un segundo dispositivo, una máquina virtual, un escritorio remoto o un duplicador de vídeo.
- Que los controles del navegador no fueran manipulados durante la sesión.
- Qué permisos tenía concedidos el navegador de un estudiante en un momento dado.
- Por qué terminó exactamente una sesión: la pantalla no lo dice; se deduce de la cronología y de las sesiones siguientes.
