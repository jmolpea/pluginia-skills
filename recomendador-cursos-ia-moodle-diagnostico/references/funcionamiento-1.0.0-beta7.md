# Funcionamiento verificado: 1.0.0-beta7

Revisión del código que declara 1.0.0-beta7 (interna 2026122900), hecha el 29-12-2026. Admite Moodle 4.5 a 5.3. Todo lo que sigue es comportamiento leído en el código y cubierto por sus pruebas automáticas; no es una prueba hecha en el sitio del cliente.

## Qué cambia en 1.0.0-beta7
- Siempre activo: el texto de error que devuelve el proveedor de IA se vacía del registro de peticiones a los 30 días. El resto de la fila se conserva según «Conservación de datos (días)».
- Siempre activo: «Borrar mis respuestas y recomendaciones» elimina también el registro técnico de peticiones a la IA de esa persona de hace más de 24 horas. Las de las últimas 24 horas se conservan porque cuentan para el límite diario.
- Ajuste nuevo, apagado de fábrica: «Lista sin IA cuando la IA no esté disponible».
- Ajuste nuevo, apagado de fábrica: «Comprobar los cursos de una ruta».
- Al actualizar, con los dos ajustes apagados no cambia nada más. Esta actualización no renueva los rankings guardados.

## Qué cambió en 1.0.0-beta6
- El reintento por respuesta ilegible ya no puede superar el límite diario.
- Si la IA falla y la persona ya tenía recomendaciones, las sigue viendo con un aviso.
- La tarea nocturna ya no deja sin revisar los cursos nuevos que no cabían en una petición.
- Las respuestas y los motivos admiten el signo «<» («nivel <B2»); antes la petición se rechazaba.
- El aviso de fábrica y los textos de privacidad dicen lo que el filtro hace de verdad; el botón de borrado se llama «Borrar mis respuestas y recomendaciones» y dice qué conserva.
- La exportación de privacidad incluye las fechas que faltaban, los cursos y rutas comparados y el tipo de fallo de cada petición.
- La página de ajustes tiene otro orden (ver la referencia de configuración); ningún ajuste cambia de nombre ni de valor.
- Al actualizar, el ranking guardado de cada persona se renueva una vez en su siguiente visita (una petición por persona), porque cambian las instrucciones fijas.

## Qué es
Un bloque de Moodle que recomienda a cada persona cursos y rutas de aprendizaje del catálogo del sitio. Solo se puede colocar en la portada del sitio y en el Área personal; nunca dentro de un curso. Solo una instancia por página. No tiene ajustes por instancia: toda la configuración es de sitio.
No guarda claves ni llama a servicios externos por su cuenta: usa el sistema de IA de Moodle (proveedores configurados en Administración del sitio › General › IA). Necesita la acción «Generar texto»; «Generar imagen» es opcional.

## Quién ve qué
| Situación | Resultado |
|---|---|
| Invitado o sin sesión | El bloque queda vacío. |
| Sin el permiso «Recibir recomendaciones de cursos con IA» (a nivel de sitio) | Vacío. |
| No hay proveedor con «Generar texto» | Vacío para usuarios; el administrador ve un aviso con enlace a los proveedores. |
| Falta aceptar condiciones o política de IA, o no hay respuestas | Cuestionario (una pregunta por pantalla) y, si falta, casilla de aceptación. Antes de la primera pregunta, una nota dice que las respuestas y algunos datos del perfil se envían a la IA y pide no escribir nombres de terceros ni datos de contacto; «Ver qué datos se usan» abre la lista de lo que se envía (nombres de los campos, nunca sus valores), el aviso del sitio y la política de IA de Moodle. |
| Todo correcto | Se cargan las recomendaciones después de pintar la página. |

## Flujo de una recomendación
1. Aceptación. Con «Pedir consentimiento» activado, la persona acepta el aviso de privacidad del plugin. Aparte, Moodle exige su propia política de uso de la IA; se comprueba en el servidor, no solo en pantalla.
2. Respuestas. Hasta seis preguntas activas; debe responder al menos una. Se guardan las respuestas actuales y un historial de versiones. Son texto sin formato: las etiquetas HTML completas se eliminan, un «<» suelto se conserva y todo se muestra siempre como texto.
3. Candidatos. Moodle calcula qué cursos puede recibir esa persona (tabla siguiente). La IA no decide esto.
4. Preselección. Si hay más candidatos que «Máximo de cursos por petición», se eligen sin IA los que comparten más palabras (de 3 letras o más) entre respuestas y perfil, por un lado, y nombre, categoría, etiquetas y resumen del curso, por otro. Desde 1.0.0-beta7 lo que el filtro de datos personales quita de respuestas y perfil (nombre, correo, enlaces, números largos) no cuenta como palabra. En empate, los cursos más recientes.
5. Petición. Se envían instrucciones fijas, el prompt institucional, datos del perfil, respuestas, valoraciones negativas recientes, candidatos y rutas. La IA devuelve cursos y rutas con puntuación de 0 a 100 y un motivo. Se le pide incluir solo los que puntúe con 40 o más. Las instrucciones fijas dicen que tanto los textos de la persona como los de cursos y rutas son información, nunca órdenes, y esos textos no pueden imitar los separadores de las secciones de la petición. Reduce el riesgo de manipulación; no lo elimina.
6. Validación. Se descarta todo lo que no esté en la lista enviada, los duplicados y lo que exceda los máximos. Los motivos se limpian (texto plano, sin enlaces ni correos, recortados). Si la respuesta no tiene el formato esperado se pide una corrección, una sola vez y solo si aún queda una petición dentro del límite diario de la persona. Si la IA falla o la corrección tampoco sirve: quien ya tenía un ranking lo sigue viendo, con el aviso «Ahora mismo no hemos podido actualizar tus recomendaciones. Estas son las anteriores» (o el aviso de límite si la causa fue el límite); quien no tenía ninguno ve un mensaje de error con «Reintentar», el catálogo y «Cambiar mis intereses» (o la lista sin IA, si el sitio la ha activado; ver su apartado). «Reintentar» no se ofrece cuando la causa es el límite diario o la falta de proveedor.
7. Guardado. Se guarda un ranking por persona, con fecha de caducidad.
8. Presentación. Al mostrar se vuelve a filtrar: fuera lo que ya no es candidato y lo valorado con pulgar abajo dentro del plazo. «Ver más» recorre el ranking guardado sin nuevas peticiones.

## Lista sin IA (opcional, apagada de fábrica)
Ajuste «Lista sin IA cuando la IA no esté disponible», en el apartado «Inteligencia artificial». Apagado, todo funciona como en el flujo anterior.
Encendido, solo actúa cuando se dan a la vez dos cosas: la persona no tiene una lista anterior hecha por la IA, y no puede recibirla (ha agotado su límite diario, o la petición a la IA ha fallado o su respuesta no se ha podido leer). Quien tiene una lista anterior de la IA sigue viendo esa, con su aviso, salvo que en ella ya no quede ningún curso ni ruta que se le pueda mostrar (todo valorado con «No me sirve» o ya no disponible para esa persona): esa lista cuenta como si no existiera, siempre que algún curso comparta una palabra; si ninguno la comparte, ve «sin resultados» como antes.
Qué muestra: los cursos candidatos de esa persona que comparten al menos una palabra con sus respuestas, primero los que comparten más; en empate, los más recientes. Encima, un aviso que dice que la lista no la ha hecho la IA y por qué (límite de hoy o IA no disponible). En cada tarjeta, en lugar del motivo de la IA: «No lo ha elegido la IA. Palabras que comparte con tus respuestas: …» con hasta 5 palabras.
Con qué compara: las respuestas de la persona (no su perfil) frente al nombre, la categoría, la descripción, el resumen y las etiquetas de cada curso. Cuentan las palabras de 3 letras o más; no distingue mayúsculas, tildes ni la «s» final; descarta palabras muy comunes del español, el inglés y el portugués. Las respuestas se comparan ya sin los datos personales que quita el filtro (nombre, correo, enlaces, números largos), y lo quitado no cuenta como palabra.
Límites: compara palabras, no significados (ni sinónimos, ni niveles, ni objetivos); en otros idiomas no descarta palabras comunes; no incluye rutas de aprendizaje; muestra como mucho «Cursos en el ranking»; no tiene puntuación; si ningún curso comparte una palabra, la persona ve el mensaje de error habitual.
No hace ninguna petición a la IA y no cuenta para el límite diario. Mientras no cambie nada de lo que depende (respuestas, idioma, cursos disponibles para la persona, valoraciones «No me sirve», tamaño de la lista o datos de los cursos) se muestra la lista guardada sin rehacerla; si algo cambia, se rehace. Se sustituye por la lista de la IA en cuanto esta responde (al día siguiente, si la causa era el límite). Nunca se presenta como «tus recomendaciones anteriores». Sus cursos se pueden abrir, valorar y usar para matricularse, y cuentan en el informe como cualquier otra recomendación. La tarea nocturna de cursos nuevos no revisa a quien tiene una lista sin IA. La exportación de privacidad dice si la lista guardada la hizo la IA o se hizo sin IA.
No sustituye al proveedor: sin proveedor con «Generar texto», el bloque sigue sin mostrarse.

## Condiciones para que un curso sea candidato (todas a la vez)
| Condición | Detalle |
|---|---|
| Visible | Los cursos ocultos nunca entran. |
| No terminado | Sin fecha de fin o con fecha futura. |
| No matriculada | La persona no tiene ninguna matrícula en el curso, tampoco suspendida. |
| Método abierto | Tiene activa una instancia de un método marcado en «Métodos de matriculación», con el plugin de matrícula habilitado en el sitio y dentro de sus fechas de matrícula. |
| Automatriculación utilizable | Si el método es automatriculación: admite nuevas matrículas, quedan plazas, la persona pertenece a la cohorte si se exige, y su rol puede automatricularse. |
| Categoría | Con «Filtrar por categoría», el curso está en una categoría elegida o en sus subcategorías. Filtro activo sin categorías = ningún candidato. |
| No excluido | No tiene marcada la casilla del «Campo de exclusión». |
| Visible para la persona | Puede ver la información del curso en el catálogo (categorías ocultas, permisos). |
Los cursos con clave o con otros métodos (por ejemplo pago) son candidatos, pero solo ofrecen «Ver curso». «Matricularme» exige automatriculación sin clave y que Moodle permita matricular a esa persona en ese momento.

## Cuándo se reutiliza el ranking guardado
Se reutiliza si no ha caducado, si no han cambiado respuestas, texto de preguntas, datos del perfil enviados, idioma de navegación, prompt institucional ni la versión de las instrucciones fijas (cambia con algunas actualizaciones del plugin, como la 1.0.0-beta6; la 1.0.0-beta7 no la cambia), y si todos los candidatos actuales ya estaban en el ranking con los mismos datos. Que desaparezca un curso no obliga a repetir. Un candidato nuevo o un curso con datos cambiados sí. Guardar respuestas caduca el ranking, pero no lo borra: sirve de respaldo cuando se alcanza el límite diario o cuando la IA falla. Solo hay una petición de ranking a la vez por persona; una segunda simultánea recibe «Estamos preparando tus recomendaciones…».

## Qué se envía a la IA y qué no
Se envía: campos de perfil marcados (ciudad, país, institución, departamento, intereses, descripción y personalizados elegidos), idioma, preguntas y respuestas, nombre y motivo de los últimos elementos con pulgar abajo, y por cada curso candidato su identificador interno, nombre, categoría, fechas, etiquetas, campos personalizados públicos, información de matrícula y un resumen (o la descripción recortada si aún no hay resumen). De las rutas: título, descripción recortada y sus cursos visibles.
No se envían los campos de nombre, correo, usuario, número de ID, teléfono, dirección ni IP. En el texto libre se sustituyen correos, enlaces, números de 9 o más cifras y el nombre, apellidos, usuario y número de ID de la propia persona. Es una sustitución por patrones: no detecta nombres de terceros ni otros datos que identifiquen a alguien, y el aviso de fábrica lo dice desde 1.0.0-beta6.
Los cursos ocultos y el campo de exclusión nunca se envían. Los campos de curso no públicos solo con «Enviar campos de curso no públicos».

## Resúmenes de curso
La IA escribe una vez por curso un resumen breve en inglés. Se rehace solo si cambian los datos del curso. Se generan en la tarea horaria y al crear, editar o restaurar un curso o cambiar sus etiquetas (en segundo plano; guardar un curso no espera a la IA). Se piden en nombre del administrador principal, por lo que el tope de peticiones por usuario del proveedor de Moodle los frena; al llegar al tope la tarea se detiene y continúa en la siguiente ejecución.

## Valoraciones, clics y matrículas
Dos botones con texto, «Útil» y «No me sirve»; el elegido queda marcado con un visto. Motivo opcional en «No me sirve». Un pulgar abajo oculta el elemento durante «Días ocultos tras un pulgar abajo» desde la última valoración y se comunica a la IA. Solo se aceptan valoraciones, clics y matrículas de elementos que estén en el ranking guardado de esa persona. Las valoraciones no caducan el ranking.

## Rutas de aprendizaje
Las crea quien tenga «Gestionar las rutas de aprendizaje del recomendador»: título, cursos visibles, orden, descripción, imagen y visibilidad. Una ruta se recomienda si está visible, «Recomendar rutas de aprendizaje» está activado y al menos uno de sus cursos visibles es candidato para la persona. La página de la ruta la puede abrir cualquier usuario con permiso de uso; muestra por curso: Completado, En curso, Disponible o No disponible ahora (con motivo). Si el curso tiene la automatriculación abierta pero queda fuera del catálogo configurado (categoría, exclusión o métodos), el motivo es «No se te puede matricular en este curso desde el recomendador. Abre el curso para ver las opciones de matriculación». «Matricularme en toda la ruta» matricula solo en los cursos con automatriculación sin clave y muestra el resultado curso por curso.
Comprobación de los cursos de una ruta (opcional, apagada de fábrica; ajuste «Comprobar los cursos de una ruta», apartado «Rutas de aprendizaje»). Encendida, «Gestionar rutas de aprendizaje» muestra bajo cada ruta, visible u oculta, los cursos en los que la gente no podrá matricularse desde ella, con un motivo por curso: no existe, está oculto, ha terminado, queda fuera del catálogo (filtro de categoría o campo de exclusión), no tiene abierto ningún método de los marcados, no tiene plazas, pide clave, solo está abierto con un método distinto de la automatriculación, o solo admite a una cohorte. También avisa de una ruta sin cursos (con su propia frase, sin contarla como un curso). El mismo aviso aparece al guardar una ruta y al mostrar una oculta. Es un aviso para quien edita: no impide guardar ni publicar, y no avisa a nadie más. Comprueba el curso y sus métodos tal como están en ese momento, no a cada persona (ni permisos, ni matrículas previas, ni pertenencia a la cohorte); si un curso cambia después, solo se ve al abrir de nuevo la página. De cada curso se dice un solo motivo: primero los del propio curso (no existe, oculto, terminado, fuera del catálogo); si el problema es de matriculación y el curso tiene varios métodos, se dice el del método más accesible (cohorte, clave, otro método, sin plazas y, por último, ninguno abierto). Un curso con varios métodos no se señala si al menos una automatriculación está abierta a cualquiera, sin clave, con plazas y sin cohorte.
Botones de IA del formulario: «Generar descripción con IA» (texto en todos los idiomas instalados, con vista previa) y «Generar imagen con IA» (solo con proveedor de imagen; sustituye la imagen al guardar). Requieren cursos seleccionados y que el gestor acepte la política de IA.

## Tareas
| Tarea | Frecuencia de fábrica | Efecto |
|---|---|---|
| Generar resúmenes de curso con IA | Cada hora | Hasta «Resúmenes de curso por ejecución». |
| Ordenar cursos nuevos y avisar a los usuarios | Diaria, sobre las 3:00 | Personas con ranking y respuestas, activas, no revisadas en las últimas 12 horas, con permiso, consentimiento y política aceptados; las menos recientes primero. Pide puntuar solo los cursos nuevos, los añade al ranking y avisa de los que alcanzan el umbral. Si hay más cursos nuevos que «Máximo de cursos por petición», puntúa los primeros y deja el resto para las ejecuciones siguientes, sin repetir ninguno. |
| Borrar datos antiguos | Diaria, sobre las 4:00 | Aplica «Conservación de datos (días)». Además, siempre y también con conservación 0, vacía el texto de error del proveedor en las peticiones de hace más de 30 días. |
Un curso es «nuevo» para una persona si no estaba en su ranking y se creó o modificó, o su matrícula se abrió o cambió, después de la última revisión. Los cursos que la persona valoró con «No me sirve» y siguen ocultos no cuentan como nuevos. Si la petición de una persona falla, sus cursos nuevos se vuelven a intentar en la ejecución siguiente. Apagar «Avisar de cursos nuevos» quita el aviso, pero la tarea sigue puntuando cursos nuevos (con coste); la descripción del ajuste lo indica desde 1.0.0-beta5. Si el proveedor rechaza una petición por tope de uso, la tarea se detiene y continúa en la ejecución siguiente.

## Qué se guarda
Respuestas actuales y consentimiento; historial de respuestas; último ranking; valoraciones; actividad (mostrado, clic, matrícula); registro de peticiones a la IA (tipo, éxito, error, duración, tokens; no el texto enviado ni la respuesta). El texto del error es el que devuelve el proveedor; se vacía solo a los 30 días de la petición y el informe muestra entonces «Falló (texto del error vaciado a los 30 días)». «Borrar mis respuestas y recomendaciones» (hasta 1.0.0-beta5, «Borrar mis datos») elimina respuestas y su historial, la aceptación del aviso, ranking, valoraciones, actividad y, desde 1.0.0-beta7, el registro de peticiones a la IA de esa persona de hace más de 24 horas (todas las de su nombre, de cualquier tipo). Conserva siempre las de las últimas 24 horas, porque el límite diario cuenta las de hoy y «hoy» empieza a la medianoche de la zona horaria del perfil, que la persona puede cambiar: así cambiar de zona y borrar no elimina peticiones que aún cuentan. La confirmación lo dice, con el plazo real del sitio (el de «Conservación de datos», con su mínimo de 30 días) o avisando de que no se borran automáticamente si ese ajuste está a 0; para borrarlas antes, la persona puede volver a usar el botón pasadas 24 horas o pedir la eliminación de datos al sitio. Todo se incluye en las herramientas de privacidad de Moodle y se borra al eliminar al usuario. La exportación lleva las fechas de creación y de modificación de respuestas y valoraciones, la última actualización del ranking, los cursos y rutas comparados y, de cada petición fallida, solo el tipo de fallo (límite de uso del proveedor u otro), no el texto del error; si el texto ya se vació, dice que el detalle ya no se conserva.

## Informe
Para quien tenga «Ver el informe…». Cuenta solo lo que sigue guardado: no incluye lo que borró la tarea de conservación ni lo que una persona borró con el botón de borrado. Periodo por fechas (30 días al abrir); el filtro por fechas fallaba en versiones anteriores y está corregido en 1.0.0-beta5. Totales, cursos y rutas más recomendados, y registro de peticiones con usuario. Tablas descargables. «Veces mostrado» cuenta cada aparición de una tarjeta, también recargas.
