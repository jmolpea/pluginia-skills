# Funcionamiento verificado de RSMAX AI Tutor 1.9.0

Base: revisión del código que declara la versión 1.9.0 (versión interna 2026121400), hecha el 14-12-2026. Componente `local_rsmaxtutor`; requiere Moodle 4.5 y declara compatibilidad hasta 5.3. Las pruebas automáticas del plugin se ejecutaron en Moodle 4.5; no se comparó el ZIP instalado en ningún sitio de cliente. Las peticiones de los modelos nuevos de 1.8.1 se probaron contra los proveedores reales; el resto de proveedores y modelos no.
Manual público: https://claude.ai/artifact/FsE6HtPSgw77e3w7uVcKsk

## Qué cambia en 1.9.0 respecto a 1.8.3
- Nuevo: activar y configurar AI Tutor en una tarea desde un asistente de IA (Claude, ChatGPT o Copilot) a través de Pluginia Connect, el conector de Pluginia, cuando el asistente crea o cambia una tarea con su conexión de construcción de cursos. Requiere Pluginia Connect 0.5.0 o posterior con esa conexión encendida por el administrador (sus herramientas vienen apagadas). Sin Pluginia Connect no cambia nada.
- Qué puede poner: los ajustes de la página «Configuración de AI Tutor» de la tarea, con sus mismas reglas: «Activar AI Tutor en esta tarea», «Prompt para AI Tutor», «Método de calificación», «Retrasar la respuesta de la IA 1 hora», «Publicar la calificación directamente», «Publicar también las reentregas», «Umbral mínimo de confianza», «Número máximo de calificaciones por alumno», «Texto de aviso» y «Límite diario de peticiones para esta tarea». Solo cambia lo que envía; lo demás conserva su valor guardado, o el de fábrica si la tarea nunca se configuró. Puede leer los valores actuales (una tarea nunca configurada aparece con los de fábrica y apagada); nunca ve quién firma.
- Quién firma: el asistente no elige el «Usuario que responde como IA». Mientras AI Tutor quede activado, cualquier cambio hecho por el asistente pone como usuario que firma a la persona que usa el asistente, que debe estar matriculada en el curso con permiso para calificar tareas. Ocurre también si solo cambia otro ajuste de una tarea ya activada. Si queda apagado, se conserva el usuario que hubiera. Para volver a una cuenta «AI Tutor» propia, elegirla después en la página de la tarea.
- Qué no puede: nada de los ajustes del sitio (proveedor, claves, modelos, licencia, límites del sitio, cuenta de reserva), ni crear la rúbrica o la guía de evaluación de la tarea, ni usar «Analizar prompt», «Probar corrección» o «Volver a calificar», que siguen solo en la página.
- Qué rechaza (y entonces no guarda nada): una actividad que no es una tarea; una persona sin el permiso «Gestionar la configuración de AI Tutor en una tarea»; encender AI Tutor sin licencia válida ni periodo de prueba (solo al pasar de apagado a encendido); publicar las reentregas sin publicar directamente; dejar AI Tutor activado si la persona no está matriculada con permiso para calificar; valores fuera de rango, textos demasiado largos o ajustes que no existen. El asistente recibe el motivo.
- Cada cambio se confirma en el asistente o se aprueba dentro de Moodle, según lo que se haga y la política del sitio; un curso entero se aprueba siempre en Moodle. El resumen previo da la longitud del prompt y del texto de aviso, no su contenido.
- La página de la tarea comprueba y guarda sus ajustes con las mismas reglas que el asistente. Para el docente no cambia nada: mismos campos, valores de fábrica, mensajes y permisos. Ningún ajuste, permiso ni dato guardado cambia y no hay actualización de la base de datos.

## Qué cambia en 1.8.3 respecto a 1.8.2
- Nuevo: «Volver a calificar». En la página de AI Tutor de cada tarea, debajo del formulario, la lista «Entregas sin calificar por la IA» muestra los trabajos entregados que no tienen calificación: fallo del proveedor, tope alcanzado, corrección interrumpida o entrega aún en cola. Un aviso al principio de la página dice cuántos hay.
- Qué se lista: solo el último intento de cada alumno y solo si está entregado (los borradores no). En tareas con nota, lo que no tiene calificación; en tareas sin nota (solo retroalimentación), lo que no tiene comentario de la IA o solo tiene uno de sus avisos de «no se ha podido…». Una entrega corregida a mano por el docente ya tiene nota y no aparece. Las cuentas que pueden calificar no aparecen. Se muestran como mucho 200.
- Cada fila indica alumno, fecha de entrega y estado: el aviso que dejó AI Tutor, «Aún sin calificar» o «Esperando a ser calificada» (ya en cola; sin botón, para no enviarla dos veces).
- «Volver a calificar» reenvía una entrega; «Volver a calificar todas» (con dos o más pendientes) reenvía todas las listadas. Se corrigen en segundo plano con el cron, con la configuración guardada, sin el retraso opcional de una hora.
- Qué cuenta: el reenvío cuenta para el límite diario de la tarea y para los límites por hora del sitio y por usuario, y se detiene si alguno está alcanzado. No cuenta para el máximo de calificaciones del alumno ni lo comprueba: sirve para un alumno que agotó las suyas.
- Quién: quienes pueden abrir la página de configuración de AI Tutor de la tarea (de fábrica, profesor con edición y gestor; administrador). No hay permiso nuevo ni ajuste nuevo. Solo aparece con AI Tutor activado y guardado en la tarea.
- Respeta la tarea: con calificación anónima no muestra nombres; en tareas por equipos, una fila por grupo; con grupos separados, cada docente ve solo a sus alumnos.
- Cada reenvío queda en el registro de Moodle, con quién lo pidió y para qué alumno.
- No repite la corrección de una entrega que ya tiene nota, y una entrega ilegible vuelve a quedar con su aviso.

## Qué cambia en 1.8.2 respecto a 1.8.1
- Ningún ajuste, permiso ni dato guardado cambia; no hay que reconfigurar nada al actualizar. La actualización solo añade un registro interno de correcciones en curso.
- Topes exactos con entregas simultáneas: la petición se reserva contra el límite diario de la tarea, los dos límites por hora y las calificaciones por alumno justo antes de llamar a la IA, en lugar de contarse al terminar. Hasta 1.8.1, varias correcciones a la vez podían superar un tope por unas pocas. Las correcciones siguen ejecutándose en paralelo.
- Lo que no llega a contar devuelve su reserva: un fallo del proveedor, una nota que no se puede guardar o un error inesperado no gastan cuota ni calificaciones del alumno, igual que antes. Mientras una petición está en curso su reserva cuenta, así que otra entrega simultánea puede quedarse fuera aunque esa petición termine fallando.
- Corrección cortada a medias: mientras una corrección está en curso queda anotada. Si el servidor la interrumpe (error grave, tiempo o memoria agotados, reinicio), la petición reservada se devuelve sola: al momento en la mayoría de los casos y, si el proceso se cortó en seco, a partir de 30 minutos después, antes de la siguiente corrección o en la limpieza nocturna. El alumno no pierde ninguna calificación. Durante esos 30 minutos la reserva sigue contando.
- Privacidad: el usuario que firma las correcciones de una tarea se localiza, se exporta y se borra con las herramientas de privacidad de Moodle. El borrado quita solo esa referencia; el prompt, los topes y el resto de la configuración se conservan y la tarea pasa a firmarse con la cuenta de reserva del sitio. Si no hay reserva válida, AI Tutor se desactiva en esa tarea en la siguiente entrega, como ya ocurría con un usuario eliminado o suspendido.

## Qué cambia en 1.8.1 respecto a 1.8.0
- Modelos nuevos en los desplegables: GPT-6 Luna, GPT-6 Sol, GPT-6.1 Terra y GPT-6 Astra (OpenAI), y Claude Opus 5.5, Claude Sonnet 5.5 y Claude Haiku 5.5 (Anthropic). Los modelos de fábrica no cambian.
- Corregido: en 1.8.0 cualquier modelo GPT-6, elegido de la lista o escrito en «Identificador de modelo personalizado», fallaba en todas las correcciones (el proveedor rechazaba la petición) y la entrega quedaba con la nota «esta entrega no se ha podido calificar automáticamente…». Desde 1.8.1 todos los modelos GPT a partir de GPT-5 se tratan como modelos de razonamiento.
- Claude 5.5 y posteriores razonan antes de responder y ese razonamiento gasta del presupuesto de respuesta; desde 1.8.1 reciben el presupuesto ampliado de los modelos de razonamiento. Los Claude anteriores no cambian.
- Ante un cliente con GPT-6 en 1.8.0 que no corrige nada: la causa es la versión; actualizar a 1.8.1 o volver a un modelo GPT-5.

## Qué cambia en 1.8.0 respecto a 1.7.2
Dos herramientas nuevas en la página de AI Tutor de cada tarea, para comprobar la configuración sin entrar con cuentas de alumno. Ninguna guarda nada y las dos usan la configuración tal como está escrita en la página, guardada o no:
- «Analizar prompt» (apartado «Revisión del prompt», bajo el campo del prompt): la IA valora si el prompt encaja con la tarea y propone uno reescrito.
- «Probar el tutor con una entrega de ejemplo» (al final de la página): corrige un texto o unos archivos de ejemplo y muestra lo que registraría el tutor.
- Ajuste nuevo del sitio «Pruebas por usuario y día» (20 de fábrica), que limita ambas y va aparte de todos los límites de las entregas de alumnos.
La corrección de las entregas reales no cambia. Detalle en «Pruebas desde la configuración de la tarea». En versiones anteriores estas herramientas no existen: la única forma de probar es entregar con una cuenta de alumno.

## Qué cambió en 1.7.2 respecto a 1.7.1
- Una entrega que se leyó pero no se pudo corregir ya no queda en blanco: se deja en los comentarios la nota «esta entrega no se ha podido calificar automáticamente…» cuando el proveedor falla o agota el tiempo, cuando responde sin una nota utilizable (tareas de puntos o escala sin rúbrica) o cuando el usuario que firma no puede calificar en la tarea.
- Se comprueba que el usuario que firma puede calificar antes de llamar a la IA: si no puede, no hay llamada ni coste.
- La página de AI Tutor de la tarea muestra un aviso si la tarea no usa el flujo de trabajo de calificación.
- Los modelos Gemini 2.5 reciben más presupuesto de respuesta (ver límites).
- Una licencia con fecha de caducidad es válida durante todo ese día.
- El mensaje a los administradores por clave rechazada ya no dice que el plugin se ha desactivado.
- Los contadores por hora de cada usuario entran en la exportación y el borrado de datos personales.
- Limpieza: una tarea programada nocturna borra los contadores diarios y por hora de más de 30 días; al borrar una tarea se borran su configuración y sus contadores.
- Una copia sin usuarios dentro del mismo sitio conserva el usuario que firma, aunque sigue llegando desactivada.
- El límite de 16.000 caracteres del prompt se comprueba también en el servidor.
- En los ajustes del sitio, el usuario de reserva y los límites tienen títulos propios: «Usuario AI Tutor» y «Límites de peticiones».
- Enlace «Manual de configuración» al principio de los ajustes del sitio y de la página de AI Tutor de cada tarea.
Si el sitio tiene una versión anterior, estos puntos no se aplican: allí esos casos no dejan nota.

## Qué cambió en 1.7.1
La copia de seguridad y la restauración actúan únicamente sobre tareas. En versiones anteriores, al restaurar un curso, la configuración de AI Tutor de una tarea podía escribirse sobre otra tarea distinta del sitio, sustituyendo su prompt y apagándola. Las copias hechas con versiones anteriores se restauran ya de forma segura. Si se restauraron cursos antes de 1.7.1, revisar la página de AI Tutor de las tareas: una afectada tiene el prompt de otra y puede estar desactivada.

## Dónde se configura
Sitio: una sola página en Administración del sitio › Extensiones › Extensiones locales › AI Tutor (solo administradores).
Tarea: dentro de cada actividad de tipo Tarea, menú «Más» › «AI Tutor», página «Configuración de AI Tutor». La ven quienes tienen el permiso de gestionar la configuración (por defecto, profesor con edición y gestor). No hay ajustes por curso ni dentro del formulario normal de la tarea.
AI Tutor está apagado en todas las tareas hasta que alguien lo activa en cada una.

## Pruebas desde la configuración de la tarea
Quién: quien puede abrir la página de AI Tutor de la tarea (por defecto, profesor con edición y gestor). No hay un permiso distinto para probar.
Requisitos: licencia válida o periodo de prueba, y clave de API en el sitio. Si falta alguno, en lugar de los botones aparece un aviso de «no disponible». Los campos solo se ven con «Activar AI Tutor en esta tarea» marcada; marcarla no activa nada para los alumnos hasta guardar.
Qué configuración se usa: la que está escrita en la página en ese momento (prompt, método de calificación, texto de aviso, umbral de confianza y publicación directa), aunque no se haya guardado. Pulsar los botones no guarda el formulario.

Analizar prompt. Envía a la IA el prompt, el nombre y la descripción de la tarea, las instrucciones de la actividad si las hay (indicando que el tutor no las recibe al corregir), la escala o los puntos y la rúbrica o guía de evaluación, indicando si el tutor está configurado para usarla o no. Devuelve una valoración general, las contradicciones con la tarea, las instrucciones ambiguas o que faltan, los cambios recomendados y un prompt propuesto. El botón «Usar este prompt» copia la propuesta al campo del prompt; no se guarda hasta pulsar «Guardar cambios». Las explicaciones salen en el idioma de la interfaz del docente y el prompt propuesto en el idioma del prompt original. Si el campo del prompt está vacío, se analiza la plantilla de fábrica. Si la respuesta no se puede leer, se avisa y se pide repetir; esa petición sí cuenta.

Probar corrección. Admite un «Texto de ejemplo» y hasta 5 «Archivos de ejemplo» en los formatos que el plugin lee (audio solo si la transcripción está activa). El ejemplo pasa por la misma lectura de archivos, los mismos recortes, el mismo prompt, la misma petición y la misma interpretación de la respuesta que una entrega real. Lo único que no se hace es guardar. Muestra: la calificación; con rúbrica o guía, el nivel o la puntuación de cada criterio, los puntos y la nota que Moodle calcularía; la confianza frente al umbral; los avisos (confianza baja, correspondencia incompleta, nota ajustada, respuesta sin nota utilizable, rúbrica pedida pero inexistente); qué ocurriría con una entrega real (publicada, guardada como borrador para revisión, visible al momento si la tarea no usa el flujo de trabajo, o sin calificar con nota para el profesor); y la retroalimentación con el texto de aviso.
Lo que la prueba no comprueba: el guardado de la nota, que el usuario que firma exista y pueda calificar, el cron, el retraso de una hora, los topes de la tarea, del alumno y por hora, ni el tratamiento de las reentregas (se calcula siempre como primera entrega).
Lo que la prueba no deja: ninguna entrega, calificación, comentario, aviso ni evento en los registros de Moodle; no gasta el límite diario de la tarea ni las calificaciones de ningún alumno. Los archivos de ejemplo quedan en el área privada de borradores del docente, que Moodle vacía sola a los pocos días; su contenido sí se envía al proveedor de IA.
Un ejemplo sin nada legible no hace ninguna petición y no gasta ninguna prueba. Un fallo del proveedor tampoco gasta prueba.
La IA no responde siempre igual: una prueba y una entrega real con el mismo contenido pueden diferir ligeramente.

## Ejecución
Qué la dispara: el envío de una entrega en una tarea con AI Tutor activado. Si la tarea no exige pulsar el botón de envío, cada vez que el alumno guarda cambios en su entrega cuenta como un envío nuevo.
La corrección nunca ocurre durante la entrega: se encola como tarea en segundo plano («Calificación diferida de AI Tutor») y la ejecuta el cron de Moodle. Sin cron no hay corrección. Con el retraso opcional, la espera mínima es de una hora; el momento real depende de la cola.
Una corrección idéntica que ya está en cola no se encola dos veces.
La configuración se vuelve a leer al ejecutar: cuenta la que hay en ese momento, no la del momento de la entrega. Si AI Tutor se apaga antes, la corrección pendiente no se hace.
Las entregas anteriores a la activación no se corrigen.
Si el plugin falla, la entrega del alumno no se ve afectada.

## Comprobaciones previas, en este orden
1. Licencia válida o periodo de prueba en curso.
2. Clave de API del proveedor rellenada.
3. Quien entregó no puede calificar en esa tarea. Las entregas hechas por docentes, gestores o administradores se ignoran; cambiar de rol en pantalla no convierte a un docente en alumno para esta comprobación. Probar con una cuenta de alumno real.
4. Límite diario de la tarea no alcanzado.
5. Límite por hora del sitio no alcanzado (si está activado).
6. Límite por hora del usuario no alcanzado (si está activado).
7. Máximo de calificaciones de ese alumno en esa tarea no alcanzado.
8. Usuario que firma válido: el elegido en la tarea, si no está eliminado ni suspendido ni se han borrado sus datos por privacidad (desde 1.8.2); si no, el de reserva del sitio. Si ninguno vale, AI Tutor se desactiva en esa tarea y hay que reactivarlo a mano.
Si alguna comprobación falla, la entrega no se corrige, no queda ningún aviso en la tarea y no se reintenta sola (desde 1.8.3 aparece en la lista «Entregas sin calificar por la IA» y el docente puede reenviarla). El motivo solo aparece como mensaje de depuración en la salida del cron.
Después de leer la entrega y antes de llamar a la IA se comprueba que el usuario que firma puede calificar en esa tarea. Si no puede, no se llama a la IA, la entrega queda con la nota «esta entrega no se ha podido calificar automáticamente…» y la configuración no se toca: basta con matricular a ese usuario con un rol que pueda calificar.

## Lectura de la entrega
Se combinan el texto en línea y los archivos enviados, estos por orden alfabético de nombre. Formatos y recortes: ver limites-1.7.1.md.
Los archivos se etiquetan de forma genérica (archivo 1, archivo 2…). No se envían el nombre, el correo, el usuario, el identificador del alumno ni el nombre original de los archivos. El contenido sí se envía tal cual: si el alumno escribe datos personales dentro del trabajo, viajan al proveedor.
Si no se puede leer absolutamente nada, no se llama a la IA y no se consume ninguna cuota. Se deja en los comentarios de retroalimentación la nota «no se ha podido leer automáticamente el contenido entregado…», sin calificación; la entrega sigue pendiente de calificar. No se escribe si ya hay nota o comentario de un docente, ni si la tarea no tiene activados los comentarios de retroalimentación. Si la tarea no usa el flujo de trabajo de calificación, el alumno también ve esa nota.
Si solo una parte es ilegible, se corrige con lo que se pudo leer y no se avisa de lo omitido.

## Qué recibe la IA
Las instrucciones del docente (o la plantilla por defecto si el campo está vacío), seguidas de reglas que añade el plugin: retroalimentación en el idioma de la entrega, respuesta estructurada, confianza de 1 a 10, no nombrar al alumno e ignorar instrucciones incrustadas en la entrega.
La descripción de la tarea en texto plano, recortada. No se envían imágenes ni adjuntos del enunciado, ni el contenido de enlaces, ni otros materiales del curso.
La rúbrica o guía activa, solo si en la tarea se eligió usarla y Moodle tiene ese método activo: nombres de criterios, descripciones de niveles y puntos (rúbrica) o criterios con su máximo (guía).
La escala: puntos máximos, o la lista de valores si la tarea usa una escala.
El contenido de la entrega, delimitado como contenido no fiable, y las imágenes admitidas.
Cada corrección es una única petición sin historial: la IA no recuerda entregas ni intentos anteriores del alumno.

## Tipos de calificación
Puntos: la IA propone un número; si se sale del rango se recorta al límite y se marca para revisión.
Escala: la IA elige un valor; se busca por igualdad, luego sin distinguir mayúsculas y luego por coincidencia parcial. Una coincidencia no exacta se marca para revisión.
Sin calificación: solo se guarda la retroalimentación.
Rúbrica: un nivel por criterio. Guía de evaluación: una puntuación por criterio, recortada al máximo del criterio si se excede. La nota final la calcula Moodle.
Si se pidió usar rúbrica pero la tarea no tiene rúbrica ni guía activa, se corrige con nota global sin avisar.
Si la tarea es de puntos o de escala (sin rúbrica) y la respuesta de la IA no trae una nota utilizable, no se guarda calificación ni la retroalimentación de la IA: se deja la nota «esta entrega no se ha podido calificar automáticamente…». Esa petición cuenta en los contadores, porque se hizo, pero no se registra como entrega calificada.

## Rúbrica y correspondencias
La IA debe identificar cada criterio y cada nivel por su texto. El plugin relaciona la respuesta con la rúbrica primero por igualdad sin distinguir mayúsculas y después por coincidencia parcial (un texto contenido en el otro). Para niveles admite además una puntuación, solo si corresponde a un único nivel del criterio.
Una etiqueta abreviada, modificada o ambigua puede impedir la correspondencia o producir una no deseada. Criterios con el mismo nombre y niveles cuyo texto está contenido en otro requieren especial revisión. Es una posibilidad técnica: confirmarla exige el resultado concreto.
Si no se identifica un criterio o nivel, ese criterio queda sin seleccionar, se guardan los que sí se reconocieron y la corrección pasa a revisión con el aviso de correspondencia incompleta. No se inventa el criterio que falta ni se elige el nivel más cercano.
Si la respuesta trae nivel y además una puntuación, manda el nivel. Una cifra escrita en el comentario no demuestra qué nivel se guardó.
La retroalimentación general no es un inventario de los criterios calificados.

## Publicación
El plugin pide a Moodle uno de dos estados del flujo de trabajo de calificación: publicada o pendiente de que un docente la libere. Decide así, en este orden:
1. Es una reentrega (un intento nuevo de Moodle, no una edición del mismo intento) y «Publicar también las reentregas» no está activo: revisión.
2. La confianza es menor que el umbral: revisión, con el aviso de confianza baja añadido al comentario.
3. La nota no encajó limpiamente (correspondencia incompleta, coincidencia aproximada de escala o nota recortada): revisión, con el aviso de correspondencia incompleta.
4. «Publicar la calificación directamente» está activo: publicada. Si no: revisión.
Si la IA no indica su confianza, se toma 5.
Requisito de Moodle: estos estados solo retienen la nota si la tarea tiene activado el flujo de trabajo de calificación. Sin él, toda corrección de la IA es visible para el alumno de inmediato, también las marcadas para revisión. El plugin no lo impide, pero la página de AI Tutor de la tarea muestra un aviso cuando la tarea no lo usa.
Los avisos entre corchetes forman parte del comentario: si el docente publica sin borrarlos, el alumno los lee.
El texto de aviso configurado en la tarea se añade al final de la retroalimentación tras una línea de separación.
La retroalimentación se guarda como texto sin formato en los comentarios de retroalimentación de la tarea; si ese tipo de retroalimentación está desactivado en la tarea, el texto no se guarda.
En entregas en grupo, la nota y la retroalimentación se aplican a todos los miembros; la corrección cuenta para el alumno que envió.
La nota queda registrada a nombre del usuario que firma como IA.

## Proveedor y modelo
Proveedores: OpenAI, Anthropic, Google Gemini y DeepSeek. Solo se usa el desplegable de modelo del proveedor elegido. El identificador de modelo personalizado, si tiene algo, manda sobre todos los desplegables y con cualquier proveedor.
La dirección personalizada solo se aplica a OpenAI; debe ser https y pública. Las direcciones internas o locales se rechazan.
Temperatura 0,3 con Gemini, DeepSeek y los modelos de OpenAI que no son de razonamiento. No se envía con Anthropic ni con los modelos de OpenAI que el plugin trata como de razonamiento (GPT-5 y posteriores, incluidos todos los GPT-6, y serie «o»). No hay garantía de determinismo.
Se pide respuesta estructurada forzada a OpenAI, Gemini y DeepSeek Chat. Con Anthropic y DeepSeek Reasoner depende de que el modelo siga las instrucciones.
DeepSeek: las imágenes se descartan y se corrige solo el texto.
Errores del proveedor: clave rechazada, cuota del proveedor agotada, error del servidor, tiempo de espera agotado o respuesta ilegible terminan la corrección sin calificación y sin reintento automático (desde 1.8.3, reenvío manual con «Volver a calificar»), y dejan en la entrega la nota «esta entrega no se ha podido calificar automáticamente…». Solo la clave rechazada genera además una notificación a los administradores, que indica qué revisar; la configuración no se toca y las entregas siguientes se intentan con normalidad.

## Audio
Opcional y apagado de fábrica. Si el administrador lo activa y hay una clave de OpenAI utilizable (la específica de transcripción, o la principal cuando el proveedor es OpenAI), los audios admitidos se transcriben y se corrige el texto. Siempre con el servicio de OpenAI, sea cual sea el proveedor de corrección. Se evalúa lo dicho, no la pronunciación. Si la transcripción falla, el audio se omite sin aviso.

## Licencia
Prueba gratuita de 15 días desde la instalación, sin clave y con todas las funciones. La clave está ligada a la dirección exacta del sitio y se valida sin conexión. Una clave con fecha de caducidad vale hasta el final de ese día. Una clave no válida no acorta la prueba que quede. Sin prueba ni clave válida no se corrige nada en el sitio; el resto de Moodle no se ve afectado. En la página de la tarea aparece el motivo y la casilla de activar queda bloqueada.

## Contadores, registros y límites probatorios
Las pruebas del docente tienen un contador propio, por persona y día, que sube con cada petición respondida por la IA (análisis o prueba) y no toca ninguno de los demás. Se borra a los 30 días como los otros contadores diarios.
Los contadores (diario por tarea, por hora del sitio, por hora del usuario y por alumno y tarea) suben cuando una corrección termina su guardado sin error y cuando la IA respondió sin una nota utilizable. Las entregas no leídas, los fallos del proveedor y los guardados fallidos no cuentan. Los contadores por hora se llevan siempre, estén o no activados los límites.
El contador por alumno y tarea no se reinicia nunca y no hay botón para ponerlo a cero. Los contadores diarios y por hora de más de 30 días los borra una tarea programada nocturna («AI Tutor: eliminar contadores de peticiones antiguos»). Al borrar una tarea se borran su configuración y todos sus contadores.
Tras cada corrección guardada se registra en los registros de Moodle el evento «AI Tutor ha calificado una entrega», con la confianza, el estado pedido y el tipo de nota.
El plugin no guarda el texto enviado a la IA ni la respuesta completa. No hay informe propio ni exportador. No es posible reconstruir con exactitud una evaluación pasada.
Los motivos de omisión solo aparecen como mensajes de depuración; verlos depende de la configuración del servidor.

## Permisos, privacidad y copias
Gestionar la configuración de AI Tutor en una tarea: profesor con edición y gestor.
Ver la retroalimentación de AI Tutor: está definido para alumnos, profesores y gestor, pero en esta versión no controla nada; la visibilidad la deciden los permisos normales de la tarea.
El permiso de Moodle para calificar tareas decide quién puede ser usuario que firma y a quién no se le corrige.
Privacidad: se declaran los destinos externos y se exportan y borran los contadores de cada alumno, tanto los de alumno y tarea como los de peticiones por hora, y el recuento diario de pruebas de cada docente. Desde 1.8.2 también se exporta y se borra la referencia al usuario que firma en cada tarea (solo esa referencia; la configuración de la tarea se conserva). El contenido de un ejemplo de prueba se envía al proveedor igual que el de una entrega.
Copias: la configuración de la tarea viaja con ella. Si la copia no incluye usuarios (duplicar, importar, restaurar sin datos de usuario), la tarea llega con AI Tutor desactivado. Dentro del mismo sitio conserva el usuario que firma, si sigue activo; si la copia viene de otro sitio, llega sin él. Los contadores y los ajustes del sitio no se copian.
Si el plugin antiguo «AI Tutor» (local_aitutor, hasta 1.4.1) sigue instalado y activo en una tarea, cada entrega se corrige y se cobra dos veces; la página de ajustes del sitio lo advierte.
