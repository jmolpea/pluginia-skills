# Cómo funciona Pluginia Exam Guard 0.10.0-beta

Descripción funcional de la versión 0.10.0-beta (versión interna 2026122201, Moodle 4.5 a 5.3), revisada el 22-12-2026 leyendo el código y la documentación del plugin. Es beta: el propio plugin pide probarla en un sitio de pruebas antes de un examen real. Para escribir esta referencia no se ha ejecutado el plugin.
Probado por el mantenedor, y nada más allá de esto: con una cámara simulada (una foto de prueba) y un micrófono simulado (un tono sintético), en un navegador sin aceleración gráfica, funcionaron de principio a fin las comprobaciones previas, los avisos y los registros de «ninguna cara», de la vuelta de la cara y de «voz»; y el camino de fallo de la revisión con IA se ejercitó con una clave no válida, contra Claude; con ChatGPT, Gemini y DeepSeek no se ha hecho ninguna llamada real (solo pruebas automáticas de la petición y de la respuesta). Sigue sin probar: cámaras, micrófonos y estudiantes reales; la búsqueda de móvil o de otra persona funcionando en vivo sobre una tarjeta gráfica real; la dirección de la cabeza con una persona real que se gira; y una opinión de IA completada con éxito. Ninguno de los umbrales de la vigilancia en vivo está validado con estudiantes reales: hace falta un piloto.

## 1. Qué es y qué no es
Una regla de acceso del cuestionario de Moodle. Un cuestionario protegido se hace dentro de una «página segura de examen» del propio Moodle, que primero comprueba el ordenador, mantiene el examen en pantalla completa, toma imágenes de la cámara y de la pantalla, registra lo que ocurre y da a cada sesión una puntuación de integridad con sus evidencias.
El estudiante no instala nada: basta el navegador. De fábrica no hay servicios externos, licencias ni cuentas: las imágenes y los eventos se guardan solo en el Moodle del cliente y el plugin no descarga nada de otros sitios mientras funciona. La única función que envía datos fuera del sitio es la revisión con IA, que es opcional y viene apagada para el sitio y para cada cuestionario (apartado 22).
No es un navegador bloqueado ni un programa de vigilancia instalado en el ordenador: es una página web, con los límites de una página web (apartado 23).
No califica, no cambia calificaciones, no envía ni cierra intentos y no detiene ni amplía el tiempo del cuestionario. Decide si se sirven las páginas del intento y guarda evidencias para que una persona decida.
No graba vídeo ni sonido: toma imágenes sueltas a intervalos, y el micrófono, cuando se usa, solo mide si hay una voz. Nunca registra lo que se escribe; solo recuentos (cuántas teclas, cuántos clics, con qué ritmo).
Cada cuestionario lo activa por separado. Viene desactivado en todos.

## 2. Qué necesita
- Moodle 4.5 LTS a 5.3, PHP 8.1 o posterior, y PostgreSQL, MariaDB o MySQL.
- El sitio servido por HTTPS: los navegadores solo dan acceso a la cámara y a la pantalla en páginas seguras. Vale también para el móvil que hace de segunda cámara.
- Si el servidor web envía una cabecera `Permissions-Policy`, debe permitir `camera`, `display-capture`, `fullscreen`, `microphone` y `window-management` para el propio sitio. Si no, el navegador deniega esas funciones aunque el estudiante las acepte. `microphone` es nuevo en esta versión: hace falta para «Escuchar si hay voces».
- El cron de Moodle en marcha: una tarea programada cierra las sesiones que dejaron de responder y elimina las imágenes y las evidencias cuando vencen sus plazos de conservación; si se usa la revisión con IA, otras dos tareas ponen en cola y envían las revisiones. El examen en sí no depende del cron.
- El examen se muestra dentro de un marco de la propia página segura, con páginas del mismo sitio.
- La documentación del plugin pide no combinarlo con el ajuste de seguridad del navegador del cuestionario que abre una ventana emergente a pantalla completa, ni con Safe Exam Browser: cada uno quiere ser el dueño de la ventana. El plugin no comprueba esos ajustes ni avisa si están activados.
- En el estudiante: un ordenador con un navegador reciente (apartado 20) y, según las opciones, cámara, micrófono y móvil. «Buscar un móvil u otra persona» necesita además aceleración gráfica en el navegador.

## 3. Qué elige cada cuestionario
En la configuración del cuestionario, apartado «Restricciones extra sobre los intentos», «Pluginia Exam Guard» en «Sí». Entonces aparecen las opciones:
- «Pantalla completa y bloqueo del portapapeles» (marcada de fábrica).
- «Bloquear pantallas adicionales» (marcada de fábrica).
- «Imágenes de la cámara».
- «Imágenes de la pantalla».
- «Comprobar que hay una sola cara» (necesita las imágenes de la cámara).
- «Comparar la cara con la foto de identidad» (solo aparece si el sitio lo permite; necesita las imágenes de la cámara).
- «Vigilar la dirección de la cabeza» (nueva; necesita las imágenes de la cámara).
- «Buscar un móvil u otra persona» (nueva; necesita las imágenes de la cámara).
- «Escuchar si hay voces (no se graba nada)» (nueva; usa el micrófono y no necesita la cámara).
- «Segunda cámara con el móvil».
- «Trampa para asistentes de IA».
- «Marca de agua con el nombre del estudiante».
- «Avisar al estudiante cuando se registra algo» (marcada de fábrica).
- «Bloquear al llegar a este número de infracciones» (0 de fábrica: nunca).
- «Revisión con IA» (nueva; solo aparece si el sitio la ha permitido y ha dado los datos del servicio): «No» de fábrica, «A petición, las sesiones que yo elija», «Cada día, las sesiones con alertas» o «Cada día, todas las sesiones».
Las tres opciones nuevas de vigilancia vienen sin marcar. En el formulario, las que necesitan la cámara quedan atenuadas mientras «Imágenes de la cámara» no esté marcada, y aunque quedaran guardadas no hacen nada sin ella.
Con solo «Sí» y sin ninguna opción marcada, el cuestionario sigue haciéndose en la página segura, que registra las salidas de la ventana del examen y los indicios de automatización.
Quien tiene el permiso «Hacer cuestionarios protegidos sin Exam Guard» hace el cuestionario como uno normal, sin página segura ni registro. Ningún rol lo tiene de fábrica, y ser administrador del sitio no lo da por sí solo.
La vista previa de un profesor también pasa por la página segura; sus sesiones aparecen en el informe marcadas como vista previa.

## 4. Lo que ve el estudiante, paso a paso
1. En la página del cuestionario: «Este cuestionario está protegido por Pluginia Exam Guard: se hace en una página segura de examen que supervisa el examen sin instalar nada.»
2. Al pulsar el botón de Moodle para intentar el cuestionario, un aviso con el título «Pluginia Exam Guard»: «Este cuestionario está protegido por Pluginia Exam Guard. Se hace en una página segura de examen, que primero comprueba tu ordenador y después muestra las preguntas. No hay que instalar nada.» y el botón «Abrir la página segura de examen». El botón normal de empezar el intento queda oculto.
3. La página segura empieza con «Este examen está supervisado. Lee cómo antes de continuar.» y las reglas de ese examen, que cambian con las opciones del cuestionario. A la vista hay cuatro bloques de dibujos, cada uno con una frase corta: «Qué usa este examen» (cámara, micrófono, imágenes de la pantalla, pantalla completa, una sola pantalla, móvil como segunda cámara), «Qué debes hacer», «Qué no debes hacer» y «Qué ocurre si se incumple una regla». Debajo, un desplegable cerrado, «Leer todas las condiciones», contiene el texto completo. Lo relativo a la comparación de caras solo está en ese desplegable, no en los dibujos. La revisión con IA se explica en el desplegable y, desde la versión interna 2026122200, también a la vista, junto a dónde se guarda lo registrado. Hasta la versión interna 2026121702 se veía directamente el texto completo, sin dibujos. El texto completo:
   - «Cómo se supervisa este examen»: una línea por cada cosa que se va a usar (pantalla completa, una sola pantalla, cámara, cara, dirección de la cabeza, búsqueda de móvil o de otra persona, micrófono, pantalla, segunda cámara), la línea fija sobre eventos e indicios de automatización y, si el cuestionario usa la revisión con IA, «Tu profesor puede pedir a un servicio de IA que revise lo registrado (los eventos y algunas imágenes, sin tu nombre) para distinguir las incidencias reales de las falsas alarmas. La opinión de la IA es solo una ayuda para el profesor.».
   - «Qué debes hacer»: prepararse antes de empezar, hacer el examen a solas y, según las opciones, quedarse frente a la cámara, mantener la mirada en la pantalla, guardar silencio y no salir de la pantalla completa.
   - «Qué no debes hacer»: según las opciones, salir de la pantalla completa o cambiar de ventana, copiar, pegar o imprimir, conectar una segunda pantalla, salir de la imagen o tapar la cámara, mirar hacia un lado una y otra vez; y siempre, usar un móvil u otro dispositivo, hablar con nadie y usar asistentes de IA o programas que respondan. Con la trampa para asistentes de IA añade que las notas del examen dirigidas a asistentes de IA no son para el estudiante y debe ignorarlas.
   - «Qué ocurre si se incumple una regla»: primero un aviso en pantalla que dice qué se ha detectado (solo si los avisos están activados: «El sistema puede equivocarse: un aviso no es una acusación.»); si continúa o se repite, queda registrado con la hora y, cuando el examen toma imágenes, con una imagen; mientras falte algo que el examen necesita, las preguntas se ocultan y el tiempo sigue corriendo; con bloqueo, «Tras N infracciones, el examen se bloquea hasta que un profesor lo desbloquee.» y la explicación de qué es infracción y de que lo que detectan la cámara y el micrófono «por sí solo no bloquea el examen», y de que un contador en la parte superior del examen muestra cuántas infracciones lleva; sin bloqueo, «Este examen no se bloquea automáticamente, pero todo lo registrado se revisa después.»; y siempre, «Nada de esto cambia tu calificación por sí solo. Un profesor revisa lo registrado, puede ver las imágenes y decide.».
   Fuera del desplegable, siempre a la vista: dónde se guarda lo registrado (sin revisión con IA en el cuestionario, «únicamente en este sitio»; con ella, que se guarda en el sitio y que los eventos, la puntuación y algunas imágenes, entre las que puede estar la foto de identidad, pueden enviarse al servicio de IA elegido por el sitio), quién lo ve y, si hay plazo, «Se elimina automáticamente al cabo de N días.». A continuación añade «Las imágenes se eliminan al cabo de N días.» cuando el cuestionario toma imágenes (cámara, pantalla o segunda cámara) y las imágenes tienen un plazo propio, mayor que 0 y más corto que el de las evidencias, o las evidencias no tienen plazo. Hasta marcar «He leído esta información y acepto hacer el examen en estas condiciones.» el botón «Continuar» está desactivado y no se pide ningún permiso.
4. Si el navegador no puede hacer lo que pide el cuestionario, en esa misma pantalla aparece «Tu navegador no permite hacer este examen. Usa una versión reciente de Chrome o Edge en un ordenador (no en un móvil ni en una tableta) y vuelve a abrir esta página.» y no se puede aceptar.
5. Si el cuestionario no se puede hacer en ese momento (fechas, intentos agotados, sesión bloqueada), la página segura muestra los mensajes del propio cuestionario y «Volver al cuestionario».
6. Al pulsar «Continuar» se inicia la sesión protegida y aparece «Antes de empezar», con un paso por cada comprobación que pide el cuestionario:
   - «Cámara y foto de identidad»: botón «Permitir la cámara» y después «Hacerme la foto». Mensajes: «No se ha podido abrir la cámara. Permite su uso en la barra de direcciones del navegador, comprueba que ningún otro programa la esté usando e inténtalo de nuevo.», «Preparando la comprobación de la cara…», «No se ha encontrado ninguna cara en la foto. Mira a la cámara, mejora la iluminación e inténtalo de nuevo.», «En la foto aparece más de una cara. Delante de la cámara solo puedes estar tú. Inténtalo de nuevo.», «No se ha podido enviar la imagen. Comprueba tu conexión e inténtalo de nuevo.» y «Foto de identidad guardada.». Con «Buscar un móvil u otra persona» puede aparecer además un consejo que no impide seguir: «En la imagen hay algo que parece un móvil. Si tienes uno a la vista, guárdalo antes de empezar: provocaría avisos durante el examen.».
   - «Micrófono» (con «Escuchar si hay voces»): «El examen escucha si hay voces. No se graba nada: tu navegador solo mide el sonido.», botón «Activar el micrófono» y una barra de nivel. Mensajes: «No se ha podido abrir el micrófono. Permite su uso en la barra de direcciones del navegador e inténtalo de nuevo.», «Di unas palabras para comprobar que el micrófono te oye.» y, cuando llega sonido, «El micrófono funciona.». El paso no se da por hecho hasta que el micrófono oye algo: así se descarta uno silenciado.
   - «Compartir pantalla»: botón «Compartir mi pantalla». El navegador pregunta qué compartir y hay que elegir toda la pantalla. Mensajes: «La pantalla no se está compartiendo. Pulsa el botón y acepta la petición del navegador.», «Has compartido una ventana o una pestaña. Pulsa de nuevo el botón y elige «Toda la pantalla». Si tu navegador no ofrece esa opción, usa una versión reciente de Chrome o Edge en un ordenador.», «No se ha podido enviar la imagen…» y «Se está compartiendo toda la pantalla.».
   - «Una sola pantalla»: sin botón; se comprueba sola cada dos segundos. Mensajes: «Hay más de una pantalla conectada. Desconecta las demás; este paso se pondrá en verde solo.» y «Solo hay una pantalla conectada.».
   - «Segunda cámara (tu móvil)»: un código QR. Mensajes: «Esperando la primera imagen de tu móvil…» y «La segunda cámara está enviando imágenes.».
7. «Empezar el examen» está desactivado hasta que todos los pasos están hechos. Al pulsarlo, la página pasa a pantalla completa (si el cuestionario la pide), el servidor comprueba que le han llegado las imágenes que el cuestionario exige y se abre el examen. Si algo falla: «Todavía no se ha podido abrir el examen. Comprueba que todos los pasos estén hechos y que has permitido la pantalla completa, y pulsa de nuevo el botón.».
8. Durante el examen, una barra superior dice «Examen protegido» y muestra indicadores de «Cámara», «Micrófono», «Pantalla», «Segunda cámara» y «Conexión» (los que correspondan), una miniatura de la propia cámara y, si los avisos están activados y ya hay alguna infracción, el contador «Infracciones: N» (con el número que bloquea el examen al lado, si el cuestionario bloquea). Cuenta solo infracciones, nunca advertencias. Con los avisos activados, sobre el examen aparecen además avisos breves que dicen qué se acaba de detectar (apartado 8). Las páginas del cuestionario se ven debajo, sin la navegación del sitio. Si otra regla del cuestionario pide algo antes de empezar (una contraseña, por ejemplo), su formulario se muestra ahí dentro para que el estudiante lo complete.
9. Al enviar el intento, la sesión termina (lo detectado en los últimos segundos se acepta todavía; apartado 11)y el navegador pasa a la página que el cuestionario muestre después (la revisión, si está permitida). La revisión de un intento terminado no está protegida.
10. Si la sesión termina por otro motivo, la página dice «Sesión finalizada», «La sesión protegida ha terminado. Puedes cerrar esta página.», y vuelve al cuestionario.

## 5. Cómo se impone en el servidor
El plugin no se fía de lo que diga la página del navegador. El cuestionario sirve las páginas del intento solo mientras exista en el servidor una sesión protegida que cumpla todo esto: es del mismo usuario y del mismo cuestionario, ha pasado las comprobaciones con imágenes que llegaron de verdad al servidor, está unida a ese intento o todavía a ninguno, y ha dado señal de actividad hace poco.
- La página segura envía una señal de actividad cada 15 segundos, junto con lo ocurrido desde la anterior. Si el cuestionario usa la segunda cámara, antes de empezar el examen la envía cada 5 segundos, para ver enseguida que el móvil ya está conectado; durante el examen, cada 15 como siempre.
- Si pasan más segundos que «Segundos sin señal de actividad» (90 de fábrica) sin señal, el cuestionario deja de servir el intento: la siguiente página pide de nuevo la comprobación previa, y solo la página segura puede superarla, con el secreto de su sesión. Lo hace sola, sin que el estudiante vea nada más que «Abriendo el examen…».
- Una página del intento abierta directamente en una pestaña o ventana se rechaza, aunque el estudiante tenga la página segura abierta en otra pestaña: el navegador dice al servidor cómo se está cargando la página y un script no puede cambiarlo. Un navegador que no dé ese dato pasa a las demás comprobaciones; además, la propia página del intento permanece oculta hasta confirmar que está dentro de la página segura y, si no lo está, lleva allí al navegador.
- Fuera de la página segura la comprobación previa nunca se supera. Quien envía ese formulario ve «Este cuestionario solo se puede hacer en la página segura de examen.».
- El secreto de cada sesión se genera al azar y el servidor solo guarda su huella: una copia de la base de datos no permite hacerse con una sesión.
Todo lo demás que hace la página (pantalla completa, bloqueo de teclas, imágenes) es disuasión y evidencia.

## 6. Estados de una sesión
Cada vez que un estudiante pulsa «Continuar» en la página segura se crea una sesión. El informe muestra su estado:
- «Pasando las comprobaciones»: desde «Continuar» hasta que el servidor da por completas las comprobaciones.
- «Lista»: comprobaciones completas; el intento todavía no se ha abierto. Normalmente dura un instante.
- «En curso»: unida a un intento.
- «Finalizada»: terminó. Ocurre al enviar el intento, al cerrar o recargar la página segura, al salir del examen hacia otra página, al iniciar el mismo usuario otra sesión en ese cuestionario (la nueva sustituye a la anterior), cuando un profesor desbloquea una sesión bloqueada y cuando el cuestionario da el intento por abandonado.
- «Abandonada»: la cerró la tarea programada porque su navegador llevaba mucho sin responder (10 minutos, o cuatro veces el margen sin señal si eso es más). La tarea se ejecuta una vez cada hora, así que una sesión muerta puede seguir un rato como «En curso».
- «Bloqueada»: alcanzó el número de infracciones del cuestionario. Solo sale de ahí cuando un profesor la desbloquea.
Un usuario solo tiene una sesión abierta por cuestionario. La pantalla no dice por qué terminó una sesión: se deduce de la cronología y de las sesiones siguientes.
Al terminar o bloquearse una sesión se calcula y se guarda su puntuación.

## 7. Avisos que tapan el examen
Mientras alguno está en pantalla, las preguntas no se ven. El tiempo del cuestionario sigue corriendo: el plugin no lo detiene. Si coinciden varios, se muestra el primero de esta lista.
1. «Examen bloqueado»: «El examen se ha bloqueado por el número de infracciones registradas. Un profesor tiene que desbloquearlo para que puedas continuar. Las respuestas que has dado hasta ahora están guardadas.» La cámara, el micrófono y la pantalla compartida se detienen. Antes de retirar el examen, la página pide al cuestionario que guarde lo escrito desde su último guardado automático (detalle en el apartado 10).
2. «Problema al abrir el examen»: «No se ha podido cargar el examen. Las respuestas que has dado hasta ahora están a salvo. Inténtalo de nuevo; si el problema continúa, avisa a tu profesor.», con «Intentar de nuevo» y «Volver al cuestionario». Aparece cuando la página ha tenido que repetir la comprobación previa, o devolver el examen a su sitio, más de tres veces en un minuto.
3. «Segunda pantalla detectada»: «El examen está oculto mientras haya más de una pantalla conectada. Desconecta la otra pantalla para continuar. Ha quedado registrado.» No tiene botón: desaparece solo al desconectarla. Solo con «Bloquear pantallas adicionales».
4. «La cámara, el micrófono o la pantalla compartida se han detenido»: «El examen está oculto hasta que la cámara, el micrófono y la pantalla compartida que usa este examen vuelvan a funcionar. Ha quedado registrado.», con «Activar de nuevo», que vuelve a pedir lo que falte. Al compartir de nuevo hay que elegir otra vez toda la pantalla; una ventana o una pestaña no se aceptan y el aviso sigue.
5. «Has salido de pantalla completa»: «El examen está oculto hasta que vuelvas a pantalla completa. Ha quedado registrado.», con «Volver a pantalla completa». Solo con «Pantalla completa y bloqueo del portapapeles».
6. «Abriendo el examen…»: mientras llega la página del intento, al empezar y cada vez que se pasa de una página del examen a otra, o mientras se repite la comprobación previa. Se retira en cuanto las preguntas de esa página están protegidas, sin esperar a que cargue todo lo demás. Hasta la versión interna 2026122200, al cambiar de página las preguntas se veían antes de activarse el bloqueo y, en un sitio lento, se podían copiar durante unos segundos sin aviso ni registro.
Que la segunda cámara deje de enviar imágenes o que se pierda la conexión no tapan el examen: se registran y cambian el indicador de la barra. Lo que nota la vigilancia en vivo (cara, cabeza, móvil, otra persona, voz) tampoco lo tapa nunca: solo avisa y, si sigue, se registra.

## 8. Qué se registra y con qué nivel
El nivel lo decide el servidor a partir de una lista cerrada de tipos de evento; lo que el navegador diga sobre la gravedad se ignora. La cronología usa estos textos.

Nivel «Infracción» (cuentan para el bloqueo):
- «Salió del examen (otra ventana, pestaña o programa)». Se registra siempre, con cualquier combinación de opciones.
- «Salió de pantalla completa». Solo con «Pantalla completa y bloqueo del portapapeles».
- «Se conectó una segunda pantalla».
- «La cámara se detuvo», «El micrófono se detuvo» y «La pantalla dejó de compartirse».
- «El navegador está controlado por un programa de automatización».
- «La página del examen dejó de responder durante un tiempo»: la señal de actividad volvió después de más tiempo que el margen. Lo anota el servidor.
- «Una respuesta contiene la palabra oculta destinada a los asistentes de IA». Lo anota el servidor al enviar el intento, buscando en las respuestas tal como se enviaron, sin distinguir mayúsculas, las dos palabras de la trampa (la del texto invisible y la de la imagen tenue); funciona igual en todas las versiones de Moodle admitidas.
- «Sesión bloqueada». Aparece con nivel de infracción, pero no suma al contador.

Nivel «Advertencia» (no cuentan para el bloqueo):
- «Intentó copiar», «Intentó cortar», «Intentó pegar», «Intentó abrir el menú contextual».
- «Intentó imprimir o capturar la pantalla».
- «Intentó abrir las herramientas de desarrollo».
- «Una extensión del navegador modificó la página del examen».
- «No hay ninguna cara delante de la cámara» y «Hay más de una cara delante de la cámara»: los anota la vigilancia en vivo cuando la situación dura, y después guarda un periodo de silencio como los demás (apartado 21).
- «La cara no se parece a la foto de identidad»: cuando no se parece en dos imágenes de la cámara seguidas.
- «Apartó la mirada de la pantalla varias veces o durante un buen rato», «En la imagen hay algo que parece un móvil», «Parece que hay otra persona en la imagen» y «Se oyó una voz»: vigilancia en vivo (apartado 21).
- «La tarjeta gráfica parece la de una máquina virtual o una sesión remota» (apartado 15).
- «Una respuesta cambió sin que nadie escribiera ni hiciera clic» y «Entrada generada por un programa, no por el teclado ni el ratón».
- «Intentó abrir otra página del sitio»: el examen vuelve solo al intento.
- «Conexión perdida».
- «La segunda cámara dejó de enviar imágenes».
- «Volvió a un intento que una sesión anterior dejó sin terminar».

Nivel «Información»: «Sesión iniciada», «Volvió al examen» (con el tiempo que estuvo fuera), «Volvió a pantalla completa», «Se desconectó la segunda pantalla», «La cámara vuelve a funcionar», «El micrófono vuelve a funcionar», «La pantalla vuelve a compartirse», «Vuelve a haber una sola cara delante de la cámara», «Conexión recuperada», «La segunda cámara vuelve a enviar imágenes», «La búsqueda de móvil o de otra persona no pudo funcionar en este equipo», «El navegador dibuja sin tarjeta gráfica (aceleración desactivada o un escritorio remoto)», «Abrió una página del cuestionario», «Salió de una página del cuestionario» y «Sesión desbloqueada por un profesor».

De cada evento se guardan el tipo, el nivel, la hora, la pregunta que estaba en pantalla, la duración cuando procede y unos pocos recuentos. Nunca el texto de una respuesta.
Con «Avisar al estudiante cuando se registra algo», sobre el examen aparece un aviso que dice qué se acaba de detectar, para que el estudiante pueda corregirlo, y la barra muestra el contador «Infracciones:», que aparece con la primera infracción y cuenta solo infracciones, nunca advertencias. Hay dos clases de aviso:
- El que solo advierte (unos 6 segundos): lo usa la vigilancia en vivo antes de registrar nada. El mismo aviso no se repite antes de 20 segundos.
- El que dice que ya está registrado (unos 9 segundos), con la línea «Esto ha quedado registrado y tu profesor lo verá.»: al registrarse algo de la vigilancia en vivo, y al salir del examen o de pantalla completa, conectar una pantalla, intentar copiar, cortar, pegar, abrir el menú contextual, imprimir o abrir las herramientas de desarrollo.
Textos de los avisos: «Has salido de la ventana del examen. Quédate en el examen.», «Has salido de la pantalla completa. Vuelve a ella para continuar.», «Hay una segunda pantalla conectada. Desconéctala para continuar.», «En este examen no se permite copiar, pegar ni imprimir.», «Las herramientas del navegador deben estar cerradas durante el examen.», «La cámara no ve tu cara. Colócate frente a la cámara.», «Hay más de una persona frente a la cámara. Tienes que hacer el examen a solas.», «Estás apartando la mirada. Mantén la vista en la pantalla.», «Parece que hay un móvil a la vista. Guárdalo.», «Parece que hay otra persona contigo. Tienes que hacer el examen a solas.» y «Se oye una voz. Guarda silencio durante el examen.».
Por eso un estudiante puede ver un aviso que dice «Esto ha quedado registrado y tu profesor lo verá.» sin que el contador aparezca ni suba: lo registrado era una advertencia (una voz, un móvil, intentar copiar), no una infracción. Es lo esperado.
Sin esa opción la supervisión es silenciosa: no hay avisos ni contador, pero todo se registra igual y los avisos que tapan el examen siguen apareciendo. En ese caso la vigilancia en vivo registra sin haber dado al estudiante la ocasión de corregirse.

## 9. Pantalla completa, portapapeles y pantallas
Con «Pantalla completa y bloqueo del portapapeles»:
- El examen se abre en pantalla completa y se oculta al salir de ella. Donde el navegador lo permite, la tecla Escape queda retenida y salir exige mantenerla pulsada; donde no, basta una pulsación.
- Copiar, cortar, pegar y el menú contextual se impiden y se anotan. También dentro del editor de texto de una pregunta de ensayo: con esta opción no se puede pegar nada en una respuesta.
- Los atajos de imprimir y de las herramientas de desarrollo se impiden y se anotan. El atajo de guardar la página se impide sin anotarlo.
- La tecla de captura de pantalla no se puede impedir: se anota como «Intentó imprimir o capturar la pantalla» y se vacía el portapapeles.
- Arrastrar texto hacia dentro o hacia fuera del examen se impide. Soltar archivos (el adjunto de un ensayo) sigue permitido.
Sin esa opción no se exige pantalla completa ni se bloquea el portapapeles. Salir de la ventana del examen y abrir el diálogo de impresión del navegador se registran igualmente.
Con «Bloquear pantallas adicionales», el examen no puede empezar y se oculta al momento mientras haya más de una pantalla conectada (monitor, proyector, televisor o proyección inalámbrica). Detecta pantallas conectadas al ordenador; no detecta un segundo dispositivo, una máquina virtual ni un duplicador de señal de vídeo.
Sin esa opción, en los navegadores que saben cuántas pantallas hay, conectar una durante el examen se anota igualmente como infracción, pero el examen no se oculta; una pantalla que ya estaba conectada al empezar no se anota.

## 10. Infracciones y bloqueo
Cada evento de nivel «Infracción» suma uno al contador de la sesión (salvo «Sesión bloqueada»). Las advertencias no suman: nada de lo que detectan la cámara y el micrófono en vivo (cara, cabeza, móvil, otra persona, voz) cuenta para el bloqueo. Que la cámara, el micrófono o la pantalla compartida se detengan sí es infracción.
Si «Bloquear al llegar a este número de infracciones» es mayor que 0 y una sesión que ya pasó las comprobaciones alcanza ese número, el servidor la bloquea en la siguiente señal de actividad (las incidencias se envían en un segundo, sin esperar).
- El estudiante ve «Examen bloqueado» y, en la página del cuestionario, «Pluginia Exam Guard ha bloqueado tu examen por el número de infracciones registradas. Un profesor tiene que desbloquearlo para que puedas continuar.». Desaparece el botón de intentar el cuestionario y no puede iniciar otra sesión.
- Al bloquearse, la página pide al cuestionario que guarde lo que el estudiante hubiera escrito desde el último guardado automático y retira el examen de la pantalla unos 2 segundos después. Es un intento, no una garantía: sin conexión en ese momento, o con el guardado automático de los cuestionarios desactivado en el sitio, queda lo que el cuestionario ya tenía guardado.
- El intento sigue en curso con lo guardado hasta entonces. El tiempo del cuestionario sigue corriendo.
- Un profesor con el permiso «Desbloquear sesiones de Exam Guard» pulsa «Desbloquear» en la fila del informe o en la página de evidencias y confirma: «¿Desbloquear la sesión de (nombre)? El estudiante podrá volver a abrir la página segura de examen y continuar con el intento.». Resultado: «La sesión se ha desbloqueado. El estudiante puede volver a abrir la página segura de examen.».
- La sesión bloqueada queda como «Finalizada» con sus evidencias. El estudiante abre de nuevo la página segura, acepta, repite las comprobaciones y continúa el mismo intento en una sesión nueva, cuyo contador empieza en cero y que anota «Volvió a un intento que una sesión anterior dejó sin terminar».
El bloqueo mira solo la sesión más reciente de ese usuario en ese cuestionario.

## 11. Cerrar la página, perder la conexión y volver
- Cerrar o recargar la página segura termina la sesión («Finalizada»). El intento queda en curso en el cuestionario, con sus respuestas guardadas por Moodle como en cualquier cuestionario.
- Lo que el navegador había detectado y aún no había enviado cuando la sesión termina no se pierde: al cerrar la página se envía junto con el aviso de cierre, y el servidor acepta eventos hasta 2 minutos después del final en las sesiones «Finalizada» y «Abandonada» (no en las «Bloqueada»). Por eso la cronología puede mostrar un evento de los últimos segundos que llegó después del envío. Si entre lo que llega tarde hay una infracción, se suma y la puntuación se vuelve a calcular; si solo hay advertencias, quedan en la cronología pero la puntuación no se recalcula por ellas. La sesión ya terminada no se bloquea por esto.
- Si el navegador se cierra de golpe, el equipo se apaga o no hay red, la sesión no recibe el aviso: sigue como «En curso» hasta que la tarea programada la cierra como «Abandonada». En el panel en directo aparece «Sin respuesta» en cuanto supera el margen.
- Para seguir, el estudiante vuelve al cuestionario y abre otra vez la página segura. Se crea una sesión nueva (la anterior, si seguía abierta, se termina), hay que aceptar y repetir las comprobaciones, y el examen continúa en el mismo intento. La sesión nueva anota «Volvió a un intento que una sesión anterior dejó sin terminar» (advertencia): nadie vigiló el intervalo.
- Si la página sigue abierta pero se queda sin red, el indicador «Conexión» cambia y se anota «Conexión perdida»; los eventos esperan en el navegador y se envían al volver. Si el silencio supera el margen, al volver se anota la infracción «La página del examen dejó de responder durante un tiempo» y la página repite sola la comprobación previa. Lo mismo ocurre cuando el ordenador entra en reposo.
- Si el silencio dura tanto que la tarea ya cerró la sesión, al volver la página dice «Sesión finalizada» y hay que abrir de nuevo la página segura.
- Si caduca la sesión de Moodle del estudiante, la página segura se cierra y el navegador va a la página de acceso; tras entrar de nuevo hay que abrir otra vez la página segura, con una sesión protegida nueva.
- Abrir la página segura en otra pestaña, otro navegador u otro dispositivo y pulsar «Continuar» sustituye a la sesión anterior: la primera página dirá «Sesión finalizada».
- Un usuario puede iniciar como mucho 20 sesiones por cuestionario en una hora. Por encima, al pulsar «Continuar» la sesión no se inicia y el motivo que se muestra es «Has iniciado demasiadas sesiones en este cuestionario en la última hora. Espera un rato o avisa a tu profesor.».
- Ante cualquier fallo al pulsar «Continuar», la página segura muestra su mensaje general, «No se ha podido iniciar la sesión protegida. Comprueba tu conexión e inténtalo de nuevo. Si el problema continúa, avisa a tu profesor.», y a continuación el motivo concreto que da el servidor. Los motivos propios del plugin son tres: el de demasiadas sesiones, el de examen bloqueado («Pluginia Exam Guard ha bloqueado tu examen por el número de infracciones registradas. Un profesor tiene que desbloquearlo para que puedas continuar.») y «Pluginia Exam Guard no está activo para ti en este cuestionario.». Si el fallo es de conexión o de Moodle, lo que acompaña al mensaje general es el texto de Moodle, o nada.

## 12. Imágenes
- Con «Imágenes de la cámara»: una foto de identidad al principio e imágenes del estudiante a intervalos («Segundos entre imágenes de la cámara», 30 de fábrica).
- Con «Imágenes de la pantalla»: el estudiante comparte toda la pantalla y se toman imágenes a intervalos («Segundos entre imágenes de la pantalla», 30 de fábrica). El plugin comprueba qué se compartió: si no es una pantalla entera, o si el navegador no dice qué se compartió, no lo acepta.
- Además, cuando el estudiante sale del examen o de pantalla completa, conecta una pantalla o intenta copiar, cortar, pegar o imprimir, se toma una imagen de la cámara y otra de la pantalla en ese momento (como mucho una de cada tipo cada 5 segundos).
- Cada vez que la vigilancia en vivo registra algo (cara, cabeza, móvil, otra persona, voz) se toma una imagen de la cámara en ese momento, si el cuestionario toma imágenes de la cámara. Con solo «Escuchar si hay voces», sin cámara, la voz se registra sin imagen.
- En los cuestionarios con límite de tiempo, el intervalo se alarga solo para que las imágenes alcancen hasta el final (cálculo en la referencia de límites). Vale para la cámara, la pantalla y la segunda cámara.
- Cada sesión guarda como máximo «Imágenes de cada tipo en una sesión» (150 de fábrica) de la cámara, otras tantas de la pantalla y otras tantas de la segunda cámara, y hasta 5 fotos de identidad. Al llegar al tope de la cámara o de la pantalla, la página deja de enviar imágenes de ese tipo sin avisar al estudiante; el examen sigue y los eventos se siguen registrando. La segunda cámara se comporta de otro modo al llegar al tope (apartado 14).
- Las imágenes se reducen en el navegador (640 píxeles de ancho la cámara y la segunda cámara, 1.280 la pantalla) y se comprimen hasta caber en 400 KB. El servidor solo acepta JPEG de tamaño razonable y vuelve a dibujar cada imagen antes de guardarla.
- Imágenes marcadas para revisar en las galerías: las de la cámara y la foto de identidad en las que el recuento de caras no es exactamente una o la similitud queda por debajo del umbral; las de la cámara tomadas porque la vigilancia en vivo registró una cabeza girada, un móvil, otra persona o una voz; y las de la pantalla tomadas por una incidencia.
- Solo ven las imágenes quienes pueden ver el informe de ese cuestionario (apartado 17). Los estudiantes nunca ven evidencias, ni las suyas, salvo en la exportación de datos personales de Moodle.

## 13. Caras: recuento y comparación
Todo el análisis de caras ocurre en el navegador del estudiante, con una biblioteca incluida en el plugin. Ese análisis no envía ninguna imagen ni dato facial a servicios externos, y el servidor no reconoce a nadie. (La revisión con IA, si el sitio la usa, sí envía algunas imágenes guardadas al servicio configurado: apartado 22.)
- «Comprobar que hay una sola cara»: el navegador cuenta las caras de la foto de identidad y de cada imagen de la cámara que guarda, y envía solo el número. Además, durante el examen mira la cámara de forma continua (cada 2,5 segundos) y es esa vigilancia, no cada imagen guardada, la que avisa al estudiante y anota «No hay ninguna cara…» o «Hay más de una cara…» cuando la situación dura, y «Vuelve a haber una sola cara…» cuando se corrige algo que se había registrado (umbrales y periodo de silencio en el apartado 21).
- «Comparar la cara con la foto de identidad»: el navegador compara la cara de cada imagen con la de la foto de identidad, y la foto de identidad con la imagen del perfil si existe. Solo se guarda un porcentaje de similitud junto a la imagen; ninguna plantilla biométrica se guarda ni sale del dispositivo. Por debajo del umbral del sitio (50 de fábrica) la imagen se marca. El evento «La cara no se parece a la foto de identidad» se anota solo cuando eso ocurre en dos imágenes de la cámara seguidas; una imagen suelta por debajo del umbral queda marcada y cuenta en el resumen, pero no genera el evento. Con esta opción también se cuentan y se vigilan las caras.
- Con cualquiera de las dos opciones, la foto de identidad no se acepta sin cara o con más de una.
- La comparación está apagada para todo el sitio de fábrica. Mientras «Permitir la comparación de caras» esté desactivado, la opción no aparece en los cuestionarios y ninguno compara caras, digan lo que digan sus opciones guardadas (por ejemplo, tras restaurar una copia). Es un tratamiento de datos biométricos: en la mayoría de los países requiere base jurídica, evaluación de impacto y aprobación del delegado de protección de datos.
- Si el detector no llega a cargarse en el dispositivo del estudiante, las imágenes se toman y se guardan igual, sin recuento de caras ni similitud, y no se anotan eventos de caras ni de dirección de la cabeza.
- La página de evidencias enseña la foto de identidad junto a la imagen del perfil: «La decisión corresponde siempre al profesorado.».

## 14. Segunda cámara
Es la única opción que cubre un segundo dispositivo o una persona al lado del estudiante, y depende de dónde se coloque el móvil.
- En «Antes de empezar», la página muestra un código QR. El estudiante lo escanea con el móvil, entra en el sitio con su propia cuenta y pulsa «Iniciar la cámara» en la página «Segunda cámara». Empieza con la cámara trasera; «Usar la otra cámara» cambia a la delantera.
- El móvil solo necesita su navegador, poder abrir el sitio por HTTPS y permiso para la cámara.
- El código solo sirve al usuario dueño de la sesión y mientras esa sesión esté abierta. Con otra cuenta, o con el código de una sesión anterior, sale «Este enlace de la segunda cámara no es válido, ha caducado o pertenece a otro usuario. Abre la página segura de examen en tu ordenador y vuelve a escanear el código.». Cada sesión nueva tiene un código nuevo.
- El móvil envía una imagen al poco de empezar y después una cada «Segundos entre imágenes de la cámara», dure lo que dure el examen. El servidor decide cuáles guarda: la primera siempre; después, en un cuestionario sin límite de tiempo, una por cada intervalo de cámara hasta el tope; en uno con límite de tiempo, una por cada intervalo alargado (el mismo cálculo que la cámara y la pantalla, en la referencia de límites). Las que no guarda le sirven igualmente para saber que el móvil sigue ahí.
- Por eso, en un examen largo es normal que la galería «Segunda cámara» tenga menos imágenes que envíos hizo el móvil, y más espaciadas que el intervalo configurado.
- Cuando la sesión ya tiene todas las imágenes de segunda cámara que el sitio permite, no se guarda ninguna más, pero el móvil sigue enviando y sigue contando como presente: no se detiene, no cambia su mensaje y no se anota por ello que la segunda cámara dejó de enviar.
- Mensajes en el móvil: «Enviando imágenes. Deja esta página abierta.», «Las imágenes no están llegando. Comprueba la conexión de tu móvil.» (tras tres envíos fallidos seguidos) y «El examen ha terminado. Puedes cerrar esta página.».
- El paso se pone en verde cuando llega la primera imagen. Durante el examen, si el móvil no envía ninguna en un tiempo (tres intervalos de cámara más 15 segundos), el indicador «Segunda cámara» cambia y se anota «La segunda cámara dejó de enviar imágenes»; el examen no se oculta.
- La página del móvil mantiene la pantalla encendida donde el navegador lo permite. El plugin pide dejarla abierta y el móvil enchufado.
- En el móvil, «El examen ha terminado. Puedes cerrar esta página.» sale cuando la sesión del ordenador ya no está abierta: terminó, se bloqueó o se sustituyó por otra. No sale por haber llegado al tope de imágenes.

## 15. Indicios de automatización e IA
La página mira cómo se producen las respuestas, nunca qué se escribe. Funciona siempre, sin opción que lo active.
- «Entrada generada por un programa, no por el teclado ni el ratón»: una tecla o un clic sobre una respuesta que no viene del teclado ni del ratón del usuario.
- «Una respuesta cambió sin que nadie escribiera ni hiciera clic»: el valor de una respuesta cambia más de 4 segundos después de la última tecla o clic reales, o una respuesta de texto crece de golpe 8 caracteres o más sin que se haya pulsado ninguna tecla ni se haya pegado, arrastrado o dictado texto (así escriben los programas que manejan el navegador). Un gestor de contraseñas o el autocompletado del navegador pueden producir el mismo aviso: por sí solo es un indicio, no una prueba.
- «El navegador está controlado por un programa de automatización»: el propio navegador declara que lo maneja un programa.
- «Una extensión del navegador modificó la página del examen»: aparecen en la página elementos que no son de Moodle (una vez por tipo y como mucho cinco por sesión).
- Páginas respondidas más rápido de lo que lee una persona: páginas con respuestas en las que el tiempo por pregunta no llega a 2,5 segundos.
- Páginas tecleadas con un ritmo mecánico (nuevo): en una página con 60 pulsaciones o más, las pausas entre teclas son demasiado iguales para una persona (su variación no llega a una quinta parte de la pausa media) o demasiado cortas (menos de 40 milisegundos de media). Las pausas de 5 segundos o más no entran en la cuenta. Se guardan el número de teclas, la pausa media y su variación, nunca las teclas.
- Tarjeta gráfica (nuevo): al iniciar la sesión, la página lee el nombre de la tarjeta gráfica que da el navegador. Si es el de una máquina virtual o de una sesión remota conocida, anota la advertencia «La tarjeta gráfica parece la de una máquina virtual o una sesión remota» (una vez por sesión). Si el navegador dibuja sin tarjeta gráfica, anota como información «El navegador dibuja sin tarjeta gráfica (aceleración desactivada o un escritorio remoto)». Es solo un indicio: ese nombre es fácil de falsear, un navegador sin aceleración gráfica se ve igual que algunas sesiones remotas, y hay navegadores que no lo dan.
- Con «Trampa para asistentes de IA», cada pregunta lleva una instrucción invisible que pide a un asistente de IA incluir en su respuesta una palabra inventada, distinta en cada sesión. En esta versión la misma instrucción, con otra palabra, se dibuja además muy tenue bajo cada pregunta como imagen, para los asistentes que miran la pantalla en lugar de leer la página: no es texto, no se puede seleccionar ni copiar. Los lectores de pantalla omiten las dos. Al enviar el intento, el servidor busca las dos palabras en las respuestas; si alguna está, anota la infracción. Detecta el texto copiado a una IA o leído por una extensión de IA, y algunos asistentes que leen capturas de pantalla; nada garantiza que una IA siga la instrucción.
El plugin registra el comportamiento, no su causa. Herramientas legítimas que escriben en la respuesta sin el teclado de esa página, o extensiones que añaden elementos a todas las páginas, pueden dejar los mismos rastros: es una hipótesis que hay que contrastar con el estudiante y con el resto de evidencias, no un hecho que el plugin distinga.

## 16. Puntuación de integridad, confianza y valoración de automatización
La puntuación empieza en 100 y pierde puntos por cada cosa ocurrida, con un tope por concepto para que un solo incidente repetido no la hunda. Nunca baja de 0. Los puntos y topes exactos están en la referencia de límites.
- «Confianza»: «Alta» con 80 o más, «Moderada» de 50 a 79, «Baja» por debajo de 50.
- «Automatización»: «Probablemente automatizado» si el navegador estaba controlado por un programa, si alguna respuesta contiene la palabra oculta, si hay cinco o más entradas generadas por un programa, o tres o más respuestas que cambiaron solas; también si hay alguna página tecleada con ritmo mecánico junto con cualquier otro indicio. «Algunos indicios» si hay alguna entrada generada por un programa, alguna respuesta que cambió sola, dos o más páginas respondidas demasiado rápido, o alguna página tecleada con ritmo mecánico sin nada más. «Sin indicios» en otro caso. El indicio de máquina virtual resta puntos, pero no cambia esta valoración.
- La página de evidencias lo dice: «La puntuación y la valoración de automatización se calculan a partir de los eventos que aparecen más abajo. Señalan lo que merece una revisión; por sí solas no prueban nada. Conviene revisar las evidencias antes de decidir.»
El informe muestra la puntuación guardada al terminar o bloquearse la sesión (un guion mientras sigue abierta). La página de evidencias la vuelve a calcular cada vez que se abre, con el umbral de similitud vigente: puede diferir de la del informe si la sesión sigue abierta o si se cambió ese umbral.
El plugin no hace nada con la puntuación: no cambia la calificación ni el estado del intento. Tampoco con la opinión de la revisión con IA.

## 17. Informe, evidencias y panel en directo
Quien tiene el permiso «Ver los informes y las evidencias de Exam Guard» ve en la página del cuestionario los enlaces «Informe de Exam Guard» y «Panel en directo de Exam Guard».
- Informe: una fila por sesión, con nombre, «Inicio», «Duración», «Estado», «Infracciones», «Puntuación de integridad», «Confianza», «Automatización» y las acciones «Ver las evidencias», «Desbloquear» (solo en sesiones bloqueadas) y «Eliminar». 25 filas por página; se puede ordenar. Con el permiso «Descargar el informe de Exam Guard», los botones de descarga aparecen al pie. Si el cuestionario usa la revisión con IA, hay además una columna «Opinión de la IA» y, para quien tiene su permiso, una casilla en cada sesión terminada y el botón «Revisar con IA las sesiones elegidas» (apartado 22).
- Evidencias de una sesión: estado, inicio, duración, navegador y dirección IP; puntuación, confianza, automatización e infracciones; «Resumen» con los recuentos, el tiempo fuera del examen y la frase «Imágenes guardadas: … de la cámara, … de la pantalla y … de la segunda cámara.», que cuenta solo las que siguen guardadas; «Opinión de la IA» (si el cuestionario usa la revisión con IA o la sesión ya tiene una opinión); «Identidad»; «Cronología» (de entrada solo advertencias e infracciones; «Mostrar también los eventos informativos» enseña el resto); y las galerías «Imágenes de la cámara», «Imágenes de la pantalla» e «Imágenes de la segunda cámara». Botones: «Revisar el intento» (para quien puede ver los informes del cuestionario), «Desbloquear» y «Eliminar la sesión y las evidencias».
- Junto a la frase de las imágenes guardadas pueden aparecer otras dos: «Imágenes ya eliminadas por haber terminado su plazo de conservación: N.», cuando a esa sesión ya se le eliminaron imágenes; y «Las imágenes se eliminarán automáticamente el (fecha).», mientras la sesión conserva imágenes y el plazo de las imágenes es mayor que 0 y más corto que el de las evidencias (o las evidencias no tienen plazo). La fecha es el inicio de la sesión más los días del ajuste. Cuando no queda ninguna imagen de un tipo, su galería no aparece; sin foto de identidad guardada tampoco aparece «Identidad».
- Panel en directo: una tarjeta por cada sesión «Lista», «En curso» o «Bloqueada», con la última imagen de la cámara, «Conectado», «Sin respuesta» o «Bloqueada», los minutos desde el inicio, las infracciones y «Ver las evidencias». Primero las de más infracciones. Se actualiza solo cada 10 segundos mientras la pestaña está a la vista. No muestra a quien todavía está pasando las comprobaciones. No es vídeo en vivo.
- Moodle anota en su registro: «Sesión protegida iniciada», «finalizada», «bloqueada», «desbloqueada» y «eliminada», «Evidencias de la sesión protegida vistas», «Informe de Exam Guard visto» (informe, panel o descarga) y «Revisión con IA de una sesión protegida solicitada».
Si el cuestionario deja de estar protegido («Pluginia Exam Guard» en «No»), los enlaces al informe dejan de mostrarse en su página y se borran las opciones guardadas de ese cuestionario; las sesiones y evidencias no se borran por eso.

## 18. Permisos y grupos
Los permisos son del cuestionario (se pueden ajustar por rol en el sitio, en el curso o en un cuestionario concreto).
- «Ver los informes y las evidencias de Exam Guard»: de fábrica, Profesor, Profesor sin permiso de edición y Gestor.
- «Descargar el informe de Exam Guard»: Profesor y Gestor.
- «Desbloquear sesiones de Exam Guard»: Profesor, Profesor sin permiso de edición y Gestor.
- «Eliminar sesiones de Exam Guard y sus evidencias»: Profesor y Gestor.
- «Enviar sesiones de Exam Guard a la revisión con IA» (nuevo): Profesor y Gestor.
- «Hacer cuestionarios protegidos sin Exam Guard»: nadie.
Desbloquear, eliminar y enviar a la revisión con IA exigen además el permiso de ver los informes.
Si el cuestionario usa grupos separados, un profesor que no puede acceder a todos los grupos ve solo las sesiones, las evidencias, las imágenes y las tarjetas del panel de los miembros de sus propios grupos; si no pertenece a ninguno, no ve ninguna. Tampoco puede desbloquear, eliminar ni enviar a la revisión con IA sesiones de otros grupos.

## 19. Conservación y borrado
- Las sesiones terminadas («Finalizada», «Abandonada» o «Bloqueada») se eliminan con sus eventos e imágenes cuando han pasado los «Días de conservación de las evidencias» (90 de fábrica) desde que empezaron. Con 0 se conservan hasta que alguien las elimine. Lo hace la tarea programada, cada hora.
- Las imágenes tienen un plazo propio y más corto: «Días de conservación de las imágenes» (7 de fábrica). La misma tarea elimina las imágenes de la cámara, de la pantalla y de la segunda cámara, y la foto de identidad, de las sesiones que empezaron hace más de esos días. Con 0 las imágenes duran tanto como el resto de las evidencias.
- Al vencer ese plazo solo se van las imágenes. La sesión sigue en el informe con su cronología, su resumen, su puntuación de integridad, su confianza y su valoración de automatización, y con lo que el navegador contó en cada imagen (caras y similitud), de modo que la puntuación no cambia.
- Si el plazo de las evidencias no es 0 y es igual o más corto que el de las imágenes, todo se elimina a la vez al vencer el de las evidencias.
- Acortar después el plazo de las imágenes alcanza también a las sesiones anteriores, en la siguiente ejecución de la tarea. Alargarlo no devuelve ninguna imagen ya eliminada.
- Al borrar un intento del cuestionario se borran sus sesiones y evidencias, igual que sus respuestas.
- Al borrar el cuestionario se borran sus opciones y todas sus sesiones y evidencias.
- Un profesor con permiso puede eliminar una sesión: «¿Eliminar esta sesión de (nombre) con todos sus eventos e imágenes? Esta acción no se puede deshacer.».
- Las solicitudes de datos personales de Moodle exportan y borran las sesiones, eventos e imágenes de un usuario, y las opiniones de la revisión con IA sobre sus sesiones.
- Las copias de seguridad y la duplicación de un cuestionario llevan sus opciones de Exam Guard (también el modo de revisión con IA), no las sesiones, las evidencias ni las opiniones.
- La opinión de la IA sobre una sesión se elimina con la sesión.
No hay papelera ni forma de recuperar una evidencia o una imagen eliminada desde el plugin.

## 20. Navegadores
El plugin no mira el nombre del navegador: comprueba si puede hacer lo que el cuestionario pide. Si no puede, muestra «Tu navegador no permite hacer este examen…» y no deja continuar. Se exige:
- abrir una cámara, si el cuestionario usa «Imágenes de la cámara»;
- compartir la pantalla, si usa «Imágenes de la pantalla»;
- saber cuántas pantallas hay conectadas, si usa «Bloquear pantallas adicionales»;
- abrir el micrófono y medir el sonido, si usa «Escuchar si hay voces»;
- pantalla completa, si usa «Pantalla completa y bloqueo del portapapeles».
Todas las protecciones funcionan en Chrome y Edge sobre Windows, macOS, Linux y ChromeOS. Un cuestionario que pide algo que el navegador no puede hacer no se abre en ese navegador: la página segura le dice al estudiante que use Chrome o Edge en un ordenador. Los móviles y tabletas no pueden compartir la pantalla, por lo que solo sirven de segunda cámara.
En la práctica:
- «Bloquear pantallas adicionales» viene marcada de fábrica y necesita Chrome o Edge, porque Firefox y Safari no saben decir cuántas pantallas hay conectadas: en ese cuestionario quedan rechazados con el mensaje de navegador no admitido. Para admitirlos hay que desmarcar esa opción, y entonces el examen no se oculta por una segunda pantalla para nadie en ese cuestionario. Sin esa opción pueden hacer el examen, con un bloqueo del teclado más débil.
- Donde el navegador no puede retener la tecla Escape, salir de pantalla completa es más fácil; cada salida se anota y oculta el examen igual.
- Un navegador que no dice qué se ha compartido no supera el paso «Compartir pantalla», aunque se comparta la pantalla entera.
- «Buscar un móvil u otra persona» no impide abrir el examen en ningún navegador: donde no hay aceleración gráfica, o el modelo no se puede cargar, o el equipo es demasiado lento para él (tres miradas seguidas de más de 1,5 segundos), la búsqueda se apaga sola para esa sesión, el examen sigue y la cronología lo dice como información: «La búsqueda de móvil o de otra persona no pudo funcionar en este equipo».
- Fuera de ese caso, el plugin no anota que una comprobación no estaba disponible en el navegador del estudiante.
La sesión guarda una descripción del navegador, visible en la página de evidencias.

## 21. Vigilancia en vivo de la cámara y del micrófono
Durante el examen, el navegador del estudiante mira la cámara y escucha el micrófono de forma continua, en su propio equipo. Cada cosa se elige por separado en el cuestionario:
- que haya una cara y solo una («Comprobar que hay una sola cara», o la comparación de caras);
- hacia dónde apunta la cabeza («Vigilar la dirección de la cabeza»);
- si aparece un móvil o una segunda persona («Buscar un móvil u otra persona»);
- si se oye una voz («Escuchar si hay voces (no se graba nada)»).
Las tres últimas son nuevas y vienen sin marcar. Al servidor llega solo el resultado (un recuento, una duración, una intensidad) y, cuando se registra una advertencia, una imagen de la cámara. El sonido nunca se graba ni se envía y no se reconocen palabras.

### Cómo evita las falsas alarmas
Ninguna de estas cosas actúa por una sola mirada. Todas siguen los mismos pasos:
1. Aviso. Cuando algo dura un poco, el estudiante ve sobre el examen un aviso que dice qué se ha notado y puede corregirlo. Solo con «Avisar al estudiante cuando se registra algo».
2. Registro. Solo si continúa o se repite. Queda en la cronología como advertencia, con una imagen de la cámara de ese momento marcada para revisar (si el cuestionario toma imágenes de la cámara).
3. Silencio. Después de registrar algo (ninguna cara, más de una cara, una cabeza girada, un móvil, otra persona o una voz), eso mismo no vuelve a registrarse durante 2 minutos, y el plazo se dobla cada vez (2, 4, 8) hasta un máximo de 10 minutos. Cada cosa lleva su propia cuenta. Vale para todos los detectores: una cámara que pierde la cara una y otra vez (poca luz, un estudiante sentado lejos) se registra una vez y después se deja en paz un rato.
Todo lo que registra es advertencia: resta algunos puntos (referencia de límites), se enseña al profesor con su imagen y nunca cuenta para el bloqueo ni oculta el examen.

### Cuándo avisa y cuándo registra
| Qué vigila | Cada cuánto mira | Avisa al estudiante | Lo registra |
|---|---|---|---|
| Ninguna cara | Cada 2,5 segundos | Tras 3 miradas seguidas sin cara (unos 8 segundos) | Tras 8 seguidas (unos 20 segundos), o a la tercera vez en 5 minutos aunque la cara vuelva cada vez: «No hay ninguna cara delante de la cámara» |
| Más de una cara | Cada 2,5 segundos | Tras 2 miradas seguidas (unos 5 segundos) | Tras 3 seguidas (unos 8 segundos): «Hay más de una cara delante de la cámara» |
| Cabeza girada | Cada 2,5 segundos, comparando con la postura habitual del propio estudiante | Tras 2 miradas seguidas con la cabeza girada (unos 5 segundos): eso es un episodio | Con 4 episodios en 5 minutos, o 8 miradas seguidas girada (unos 20 segundos): «Apartó la mirada de la pantalla varias veces o durante un buen rato» |
| Móvil | Cada 5 segundos o más | Con 2 avistamientos en 30 segundos | Con 4 avistamientos en 2 minutos: «En la imagen hay algo que parece un móvil» |
| Otra persona | En la misma mirada que el móvil | Tras 2 miradas seguidas con dos o más personas | Tras 3 seguidas: «Parece que hay otra persona en la imagen» |
| Voz | Cada segundo | Tras 4 segundos de voz | Tras 10 segundos seguidos, o con 3 episodios cortos en 5 minutos: «Se oyó una voz» |

Detalles que explican por qué algo se registró o no:
- Caras. Hacen falta 2 miradas seguidas con una sola cara para dar la situación por corregida. «Vuelve a haber una sola cara delante de la cámara» se anota solo si la pérdida se había registrado: una pérdida que cayó en el periodo de silencio no deja ni el registro ni su vuelta. Salir de la imagen 10 segundos produce el aviso, pero no un registro, salvo que sea la tercera vez en 5 minutos; después la cuenta de avisos empieza de cero.
- Una mirada que no encuentra ninguna cara no cuenta todavía: se repite con los mismos ajustes con los que se aceptó la foto de identidad y, donde el navegador tiene aceleración gráfica, otra vez con una imagen más grande, para quien se sienta lejos de la cámara. Solo si tampoco así aparece una cara, esa mirada cuenta como «sin cara». Así un estudiante que superó la foto de identidad no pasa por una silla vacía solo porque la mirada rápida no lo vio.
- Equipos sin aceleración gráfica. Ahí cada mirada a la cara tarda segundos (entre dos y cuatro en las pruebas del mantenedor). Para que el examen no vaya a trompicones, la vigilancia espacia las miradas: la siguiente espera diez veces lo que tardó la anterior. En un equipo rápido esa espera no se nota. Para la cara ausente cuenta también el tiempo, no solo las miradas: el aviso llega con 2 miradas sin cara y 7 segundos, y el registro con 3 miradas y 20 segundos. Un equipo lento nota igualmente una silla vacía, pero más tarde (alrededor de minuto y medio en la prueba del mantenedor, en lugar de unos 20 segundos). Lo demás que se cuenta en miradas (varias caras, cabeza girada) tarda en proporción.
- Cabeza. Sigue la cabeza, no los ojos, y no valora que el estudiante mire hacia abajo, al teclado. La postura habitual es el valor central de las últimas 120 miradas (unos 5 minutos), porque muchas cámaras están a un lado de la pantalla. No juzga nada hasta tener 8 miradas (unos 20 segundos) ni mientras no vea exactamente una cara. Girarse una vez un momento no se registra; hacerlo cuatro veces en cinco minutos, o quedarse girado unos 20 segundos, sí.
- Móvil y otra persona. Los busca un modelo pequeño incluido en el plugin. Cuenta como móvil lo que el modelo ve con una seguridad del 50 % o más, y como persona con el 60 % o más. Un avistamiento suelto del móvil no produce nada. En equipos lentos mira menos a menudo (espera cuatro veces lo que tardó la mirada anterior, con un mínimo de 5 segundos). «Otra persona» no se registra mientras ya esté registrado «Hay más de una cara…»: las mismas personas no se anotan dos veces.
- Voz. Cuenta como voz un sonido en la banda del habla que supera en 10 decibelios el ruido de fondo de la sala y tiene el tono de una voz humana (entre 80 y 400 hercios). Los segundos en que el estudiante teclea no se juzgan (1,5 segundos tras cada tecla), porque el teclado suena fuerte junto al micrófono de un portátil. Un episodio termina tras 3 segundos sin voz. Los episodios de 4 a 9 segundos solo se registran cuando llegan a ser tres en cinco minutos. Una voz que no para vuelve a proponerse para el registro cada 30 segundos, dentro del periodo de silencio. Los susurros no se detectan.
- De una voz se guardan el momento, la duración y la intensidad (cuántos decibelios por encima del ruido de la sala, 60 como mucho). Si el cuestionario usa además alguna opción que analiza la cara en la cámara, el registro dice si la boca del estudiante se movía mientras se oía la voz; en los equipos lentos (miradas de más de unas décimas de segundo, sin aceleración gráfica) la boca no se vigila y ese dato no aparece.
- En la cronología, la columna «Detalles» dice algunos de estos datos con palabras: «Caras: N», «Volumen sobre el ruido de la sala: N dB», «Movía la boca: Sí» o «No» y «Certeza: N %» (la seguridad con la que el modelo vio el móvil). El resto sigue saliendo como «nombre: valor» (referencia de límites).
- Comparación de caras. No sigue estos pasos: se hace sobre cada imagen guardada y el evento necesita dos imágenes seguidas por debajo del umbral (apartado 13).

### Búsqueda de móvil o de otra persona: qué necesita
- La primera vez, el navegador del estudiante descarga unos 9 MB del propio sitio (no de terceros). Se prepara en el paso «Cámara y foto de identidad», mientras se ve «Preparando la comprobación de la cara…».
- Necesita aceleración gráfica en el navegador. Donde no la hay, o el modelo no se puede cargar, la búsqueda no arranca en esa sesión; si arranca pero el equipo es demasiado lento (tres miradas seguidas de más de 1,5 segundos), se detiene para el resto de la sesión. En los dos casos el examen sigue y la cronología lo dice como información: «La búsqueda de móvil o de otra persona no pudo funcionar en este equipo». Esa sesión no tiene vigilancia de móvil ni de otra persona.
- El modelo es pequeño y se equivoca: un mando a distancia o una calculadora pueden parecer un móvil, y un móvil fuera de la imagen no se ve.

### Micrófono
- «Escuchar si hay voces» añade el paso «Micrófono» antes de empezar y el indicador «Micrófono» en la barra.
- Si el micrófono se detiene durante el examen (se desconecta, se retira el permiso), se anota la infracción «El micrófono se detuvo», que cuenta para el bloqueo, y el examen se oculta con «La cámara, el micrófono o la pantalla compartida se han detenido» hasta «Activar de nuevo». Al volver, «El micrófono vuelve a funcionar».
- No debe usarse en exámenes con audio o vídeo, ni en los que se pueda hablar.

### Para qué exámenes no sirve
- «Vigilar la dirección de la cabeza»: no usarla en exámenes en los que se puedan consultar apuntes o libros.
- «Escuchar si hay voces»: no usarla en exámenes con audio o vídeo, ni donde se permita hablar o leer en voz alta.
- Ninguno de estos umbrales está validado con estudiantes reales. Antes de un examen real hace falta un piloto, y las advertencias se leen siempre con su imagen delante.

## 22. Revisión con IA (opcional)
Un servicio de IA que configura el sitio lee los eventos y algunas imágenes de una sesión terminada y da al profesor una opinión sobre si las alertas parecen reales o falsas alarmas. Sirve para ordenar la revisión en cursos con muchos estudiantes. Viene apagada para el sitio y para cada cuestionario. Es la única función del plugin que envía datos fuera del sitio.
Solo es una opinión: no cambia la calificación, la puntuación de integridad, la valoración de automatización ni el estado de ninguna sesión, y nada en el plugin actúa a partir de ella.

### Qué hace falta para que funcione
1. Un administrador marca «Permitir la revisión con IA» en los ajustes del sitio y da los datos del servicio:
   - «Servicio»: uno para todo el sitio, a elegir entre «Claude (Anthropic)», «ChatGPT (OpenAI)», «Gemini (Google)», «DeepSeek» u «Otro servicio o servidor propio (formato de OpenAI)». Cada servicio necesita su propia clave y factura directamente al sitio.
   - «Clave de API»: la que el servicio elegido da para su API; no es la contraseña de una suscripción de chat. Obligatoria para los cuatro servicios con nombre; opcional para un servidor propio que no la pida. Al cambiar de servicio hay que cambiar también la clave.
   - «Modelo»: vacío de fábrica. Vacío significa el modelo que el plugin elige para cada servicio: `claude-opus-5-5` (Claude), `gpt-6.3-astra` (ChatGPT), `gemini-4-carbon` (Gemini) o `deepseek-flash` (DeepSeek). Se puede escribir otro modelo del mismo servicio, con el identificador que le da el servicio; tiene que aceptar imágenes. En DeepSeek solo `deepseek-flash` las acepta. Para «Otro servicio o servidor propio» el modelo es obligatorio.
   - «Dirección del otro servicio»: solo la usa «Otro servicio o servidor propio»: la dirección base de su API, con el formato de OpenAI. Los cuatro servicios con nombre no necesitan dirección.
2. La opción «Revisión con IA» aparece entonces en los cuestionarios, siempre que además haya una clave escrita (servicios con nombre) o, con «Otro servicio o servidor propio», una dirección y un modelo (la clave puede faltar). Mientras el sitio no cumpla esto, la opción no aparece y ningún cuestionario revisa nada, diga lo que diga lo que tuviera guardado.
3. El profesor elige el modo en cada cuestionario: «No», «A petición, las sesiones que yo elija», «Cada día, las sesiones con alertas» o «Cada día, todas las sesiones».
4. El cron de Moodle en marcha: las revisiones las hacen tareas en segundo plano.
5. Para pedir revisiones a mano, el permiso «Enviar sesiones de Exam Guard a la revisión con IA» (Profesor y Gestor de fábrica), además del de ver los informes.
A los estudiantes se les dice antes del examen, en las reglas, cuando el cuestionario tiene un modo distinto de «No».

### Cómo se pide y cuándo se hace
- A mano, desde el informe: se marcan las casillas de las sesiones y se pulsa «Revisar con IA las sesiones elegidas». Solo tienen casilla las sesiones terminadas («Finalizada», «Abandonada» o «Bloqueada»). Una página de confirmación dice cuántas sesiones se envían, a qué modelo y con cuántas imágenes como mucho, y el botón «Enviar al servicio de IA» las pone en cola: «Sesiones enviadas a la revisión con IA: N. Las opiniones aparecerán en este informe en unos minutos.».
- A mano, desde las evidencias de una sesión: «Pedir opinión a la IA», o «Volver a pedir opinión a la IA» si ya tiene una (la nueva sustituye a la anterior).
- Se puede pedir a mano en cualquier modo que no sea «No». Una sesión que ya está en espera no se vuelve a poner en cola.
- Cada día: una tarea programada, que se ejecuta una vez al día de madrugada (entre las 3 y las 4, hora del servidor), pone en cola las sesiones terminadas de los cuestionarios con modo diario que todavía no tienen revisión. Mira las sesiones cuya última actividad fue hace más de 10 minutos y menos de tres días, y no toma las de vista previa. «Las sesiones con alertas» son las que tienen alguna infracción, una puntuación por debajo de 100 o una valoración de automatización distinta de «Sin indicios».
- La revisión diaria tiene un tope para todo el sitio: «Sesiones que se revisan cada día como máximo» (200 de fábrica). Las que pide un profesor no cuentan para ese tope.
- El envío lo hace otra tarea en segundo plano, por orden de petición. Cada ejecución trabaja como mucho 15 minutos; si queda trabajo y el servicio responde, sigue en otra ejecución.
- Mensajes cuando no se puede pedir: «La revisión con IA no está activada en este cuestionario.» y «Ninguna de las sesiones elegidas se puede revisar. Una sesión se puede revisar cuando ha terminado.».

### Qué se envía y qué no
- Se envía: qué opciones de supervisión tenía el cuestionario, la duración del examen, la puntuación, la valoración de automatización, el número de infracciones y si la sesión se bloqueó, los recuentos del resumen, y la lista de advertencias e infracciones (hasta 200, sin los eventos informativos) con el segundo del examen en que ocurrieron, su duración, el número de la pregunta y sus recuentos.
- Imágenes: como mucho «Imágenes que se envían de cada sesión» (6 de fábrica, de 0 a 20): primero la foto de identidad, después las marcadas para revisar y después otras, repartidas a lo largo del examen. Con 0 solo se envía la lista de eventos.
- No se envían el nombre del estudiante ni ningún identificador de Moodle. Pero en las imágenes se ve al estudiante y, con la marca de agua activada, en las de pantalla aparece su nombre. Las imágenes de personas son datos personales.
- Si las imágenes de la sesión ya se eliminaron por su plazo de conservación (7 días de fábrica), la IA solo puede revisar la lista de eventos.
- La opinión se pide en el idioma de quien la solicita; la revisión diaria, en el idioma del sitio.

### Qué devuelve y dónde se ve
- Columna «Opinión de la IA» del informe: «En espera», «Falló» o la opinión general: «Nada relevante», «Conviene revisarla», «Indicios serios» o «No se puede saber». Vacía si la sesión no se ha revisado. La columna solo existe si el cuestionario tiene un modo distinto de «No».
- Apartado «Opinión de la IA» de las evidencias: la opinión general, «Confianza: N %», un resumen breve y, por cada clase de alerta, lo que opina la IA: «Parece real», «Parece una falsa alarma» o «No está claro», con una nota. Lo que vea en las imágenes y no corresponda a ninguna alerta aparece como «Otra observación». Debajo, «Opinión de (modelo), (fecha), con N imágenes.» y la advertencia: «Esta opinión la ha escrito un modelo de IA a partir de los eventos y de algunas imágenes. Puede equivocarse. Es una ayuda para quien revisa el examen y nunca debe ser la única base de una decisión sobre un estudiante.».
- Sin opinión todavía: «Esta sesión no se ha revisado con IA.» o «Esta sesión está esperando la revisión con IA. Vuelve en unos minutos.».

### Estados y fallos
- «En espera»: la sesión está en cola. Se queda así mientras el cron no ejecute la tarea, y también cuando no se puede conectar con el servicio o este está ocupado: en ese caso la ejecución se detiene y lo pendiente se vuelve a intentar en la siguiente, que llega con la siguiente petición de un profesor o con la revisión diaria. El plugin tiene para esa situación el texto «No se pudo conectar con el servicio de IA o está ocupado. La revisión se volverá a intentar.».
- «Falló», con el motivo en las evidencias («La revisión con IA falló: …»), seguido a veces de un detalle corto que dio el servicio:
  - «El servicio de IA rechazó la petición. Revisa el servicio, la clave y el modelo en los ajustes del plugin.»: clave, modelo o dirección incorrectos, o una petición que ese modelo no admite (imágenes en un modelo que no las acepta). La ejecución se detiene ahí, porque las demás fallarían igual: una sesión queda en «Falló» y el resto sigue «En espera».
  - «El servicio de IA no dio una respuesta utilizable.»: el modelo no devolvió una opinión con la forma esperada, la cortó, la dejó vacía o declinó responder. Solo falla esa sesión.
- Una sesión en «Falló» no se reintenta sola ni la recoge la revisión diaria: hay que pedirla de nuevo.
- Si el sitio retira el permiso o los datos del servicio, los cuestionarios se comportan como si tuvieran «No»: la columna y los botones desaparecen y lo que estuviera en espera se queda sin revisar. Las opiniones ya escritas siguen viéndose en las evidencias.
- El coste depende del servicio, del modelo y del número de imágenes: lo factura el proveedor elegido, no el plugin. La ayuda del ajuste dice que un modelo más pequeño del mismo servicio cuesta mucho menos y puede bastar como primer filtro en cursos muy grandes.
- Los identificadores de los modelos cambian con el tiempo. Si el servicio rechaza uno (porque lo retiró o lo renombró), la revisión queda en «Falló» con el detalle que dio el servicio, y se arregla escribiendo en «Modelo» el identificador vigente.
- Solo con Claude, una petición que el modelo declina por motivos de seguridad la reintenta el propio servicio con otro modelo. Los demás servicios no tienen ese reintento: una petición declinada acaba como revisión fallida.
- Cada empresa trata los datos con sus propias condiciones y en su propio país. Para que todo quede dentro de la organización, «Otro servicio o servidor propio» con un modelo alojado en servidores propios.
- Según la documentación del plugin, solo las peticiones a Claude se han hecho contra el servicio real, y solo por el camino de la clave rechazada; las de ChatGPT, Gemini y DeepSeek siguen la documentación de cada empresa tal como se leyó el 16-12-2026 y están cubiertas por pruebas automáticas de la petición y de la respuesta, no por llamadas reales.
- Al actualizar desde la primera compilación de la 0.10.0 (2026121700), lo que el sitio tenía sigue funcionando: un servicio compatible con OpenAI con dirección propia pasa a ser «Otro servicio o servidor propio»; el que usaba la dirección de OpenAI queda como «ChatGPT (OpenAI)»; y el modelo que antes venía escrito de fábrica se vacía, salvo en «Otro servicio o servidor propio» (con Claude, el campo vacío usa ese mismo modelo).

## 23. Lo que el producto no puede hacer
Ninguna página web puede hacer estas cosas, y tampoco las hace ningún producto que funcione sin instalar nada:
- Impedir físicamente un segundo dispositivo (un móvil, otro ordenador). La segunda cámara es la respuesta a eso, y depende de dónde la coloque el estudiante.
- Ver de forma fiable máquinas virtuales, herramientas de escritorio remoto, duplicadores de señal de vídeo externos ni programas que se ocultan de la captura de pantalla. La tarjeta gráfica es un indicio fácil de falsear, y un navegador sin aceleración gráfica se ve igual que algunas sesiones remotas.
- Garantizar sus propios controles: todo lo que se ejecuta en el navegador puede ser manipulado por un estudiante hábil. Por eso la sesión se impone en el servidor y se conservan evidencias: una sesión que deja de informar, se reinicia o muestra señales de manipulación queda señalada.
- Detectar una foto hecha a la pantalla (la marca de agua con el nombre y la fecha solo disuade y permite saber de quién era el examen fotografiado).
- Impedir la tecla de captura de pantalla.
- Saber, en lugar de estimar. La vigilancia en vivo estima: sigue la cabeza, no los ojos, y no valora que se mire hacia abajo; el modelo de objetos es pequeño (un mando a distancia o una calculadora pueden pasar por un móvil, y un móvil fuera de la imagen no se ve); los susurros no se oyen. Nada de esto está validado con un grupo grande de estudiantes reales.
- Obligar a una IA a caer en la trampa: un asistente es libre de ignorar la instrucción, y muchos leen la página sin dejar rastro.
- Garantizar que la opinión de la revisión con IA sea correcta: puede equivocarse y nunca debe ser la única base de una decisión sobre un estudiante.
Exam Guard hace que copiar sea más difícil, más visible y más fácil de probar. No lo hace imposible.
