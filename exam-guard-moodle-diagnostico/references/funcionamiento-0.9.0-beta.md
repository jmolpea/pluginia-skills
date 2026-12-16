# Cómo funciona Pluginia Exam Guard 0.9.0-beta

Descripción funcional de la versión 0.9.0-beta (versión interna 2026121601, Moodle 4.5 a 5.3), revisada el 16-12-2026 leyendo el código. Es la primera versión y es beta: el propio plugin pide probarla en un sitio de pruebas antes de un examen real. Para escribir esta referencia no se ha ejecutado el plugin.

## 1. Qué es y qué no es
Una regla de acceso del cuestionario de Moodle. Un cuestionario protegido se hace dentro de una «página segura de examen» del propio Moodle, que primero comprueba el ordenador, mantiene el examen en pantalla completa, toma imágenes de la cámara y de la pantalla, registra lo que ocurre y da a cada sesión una puntuación de integridad con sus evidencias.
El estudiante no instala nada: basta el navegador. No hay servicios externos, licencias ni cuentas: las imágenes y los eventos se guardan solo en el Moodle del cliente y el plugin no descarga nada de otros sitios mientras funciona.
No es un navegador bloqueado ni un programa de vigilancia instalado en el ordenador: es una página web, con los límites de una página web (apartado 21).
No califica, no cambia calificaciones, no envía ni cierra intentos y no detiene ni amplía el tiempo del cuestionario. Decide si se sirven las páginas del intento y guarda evidencias para que una persona decida.
No graba vídeo ni sonido: toma imágenes sueltas a intervalos. Nunca registra lo que se escribe; solo recuentos (cuántas teclas, cuántos clics).
Cada cuestionario lo activa por separado. Viene desactivado en todos.

## 2. Qué necesita
- Moodle 4.5 LTS a 5.3, PHP 8.1 o posterior, y PostgreSQL, MariaDB o MySQL.
- El sitio servido por HTTPS: los navegadores solo dan acceso a la cámara y a la pantalla en páginas seguras. Vale también para el móvil que hace de segunda cámara.
- Si el servidor web envía una cabecera `Permissions-Policy`, debe permitir `camera`, `display-capture`, `fullscreen` y `window-management` para el propio sitio. Si no, el navegador deniega esas funciones aunque el estudiante las acepte.
- El cron de Moodle en marcha: una tarea programada cierra las sesiones que dejaron de responder y elimina las imágenes y las evidencias cuando vencen sus plazos de conservación. El examen en sí no depende del cron.
- El examen se muestra dentro de un marco de la propia página segura, con páginas del mismo sitio.
- La documentación del plugin pide no combinarlo con el ajuste de seguridad del navegador del cuestionario que abre una ventana emergente a pantalla completa, ni con Safe Exam Browser: cada uno quiere ser el dueño de la ventana. El plugin no comprueba esos ajustes ni avisa si están activados.
- En el estudiante: un ordenador con un navegador reciente (apartado 20) y, según las opciones, cámara y móvil.

## 3. Qué elige cada cuestionario
En la configuración del cuestionario, apartado «Restricciones extra sobre los intentos», «Pluginia Exam Guard» en «Sí». Entonces aparecen las opciones:
- «Pantalla completa y bloqueo del portapapeles» (marcada de fábrica).
- «Bloquear pantallas adicionales» (marcada de fábrica).
- «Imágenes de la cámara».
- «Imágenes de la pantalla».
- «Comprobar que hay una sola cara» (necesita las imágenes de la cámara).
- «Comparar la cara con la foto de identidad» (solo aparece si el sitio lo permite; necesita las imágenes de la cámara).
- «Segunda cámara con el móvil».
- «Trampa para asistentes de IA».
- «Marca de agua con el nombre del estudiante».
- «Avisar al estudiante cuando se registra algo» (marcada de fábrica).
- «Bloquear al llegar a este número de infracciones» (0 de fábrica: nunca).
Con solo «Sí» y sin ninguna opción marcada, el cuestionario sigue haciéndose en la página segura, que registra las salidas de la ventana del examen y los indicios de automatización.
Quien tiene el permiso «Hacer cuestionarios protegidos sin Exam Guard» hace el cuestionario como uno normal, sin página segura ni registro. Ningún rol lo tiene de fábrica, y ser administrador del sitio no lo da por sí solo.
La vista previa de un profesor también pasa por la página segura; sus sesiones aparecen en el informe marcadas como vista previa.

## 4. Lo que ve el estudiante, paso a paso
1. En la página del cuestionario: «Este cuestionario está protegido por Pluginia Exam Guard: se hace en una página segura de examen que supervisa el examen sin instalar nada.»
2. Al pulsar el botón de Moodle para intentar el cuestionario, un aviso con el título «Pluginia Exam Guard»: «Este cuestionario está protegido por Pluginia Exam Guard. Se hace en una página segura de examen, que primero comprueba tu ordenador y después muestra las preguntas. No hay que instalar nada.» y el botón «Abrir la página segura de examen». El botón normal de empezar el intento queda oculto.
3. La página segura empieza con «Este examen está supervisado. Lee cómo antes de continuar.» y la lista de lo que se va a registrar, según las opciones del cuestionario, dónde se guarda, quién lo ve y, si hay plazo, «Se elimina automáticamente al cabo de N días.». A continuación añade «Las imágenes se eliminan al cabo de N días.» cuando el cuestionario toma imágenes (cámara, pantalla o segunda cámara) y las imágenes tienen un plazo propio, mayor que 0 y más corto que el de las evidencias, o las evidencias no tienen plazo. Hasta marcar «He leído esta información y acepto hacer el examen en estas condiciones.» el botón «Continuar» está desactivado y no se pide ningún permiso.
4. Si el navegador no puede hacer lo que pide el cuestionario, en esa misma pantalla aparece «Tu navegador no permite hacer este examen. Usa una versión reciente de Chrome o Edge en un ordenador (no en un móvil ni en una tableta) y vuelve a abrir esta página.» y no se puede aceptar.
5. Si el cuestionario no se puede hacer en ese momento (fechas, intentos agotados, sesión bloqueada), la página segura muestra los mensajes del propio cuestionario y «Volver al cuestionario».
6. Al pulsar «Continuar» se inicia la sesión protegida y aparece «Antes de empezar», con un paso por cada comprobación que pide el cuestionario:
   - «Cámara y foto de identidad»: botón «Permitir la cámara» y después «Hacerme la foto». Mensajes: «No se ha podido abrir la cámara. Permite su uso en la barra de direcciones del navegador, comprueba que ningún otro programa la esté usando e inténtalo de nuevo.», «Preparando la comprobación de la cara…», «No se ha encontrado ninguna cara en la foto. Mira a la cámara, mejora la iluminación e inténtalo de nuevo.», «En la foto aparece más de una cara. Delante de la cámara solo puedes estar tú. Inténtalo de nuevo.», «No se ha podido enviar la imagen. Comprueba tu conexión e inténtalo de nuevo.» y «Foto de identidad guardada.».
   - «Compartir pantalla»: botón «Compartir mi pantalla». El navegador pregunta qué compartir y hay que elegir toda la pantalla. Mensajes: «La pantalla no se está compartiendo. Pulsa el botón y acepta la petición del navegador.», «Has compartido una ventana o una pestaña. Pulsa de nuevo el botón y elige «Toda la pantalla». Si tu navegador no ofrece esa opción, usa una versión reciente de Chrome o Edge en un ordenador.», «No se ha podido enviar la imagen…» y «Se está compartiendo toda la pantalla.».
   - «Una sola pantalla»: sin botón; se comprueba sola cada dos segundos. Mensajes: «Hay más de una pantalla conectada. Desconecta las demás; este paso se pondrá en verde solo.» y «Solo hay una pantalla conectada.».
   - «Segunda cámara (tu móvil)»: un código QR. Mensajes: «Esperando la primera imagen de tu móvil…» y «La segunda cámara está enviando imágenes.».
7. «Empezar el examen» está desactivado hasta que todos los pasos están hechos. Al pulsarlo, la página pasa a pantalla completa (si el cuestionario la pide), el servidor comprueba que le han llegado las imágenes que el cuestionario exige y se abre el examen. Si algo falla: «Todavía no se ha podido abrir el examen. Comprueba que todos los pasos estén hechos y que has permitido la pantalla completa, y pulsa de nuevo el botón.».
8. Durante el examen, una barra superior dice «Examen protegido» y muestra indicadores de «Cámara», «Pantalla», «Segunda cámara» y «Conexión» (los que correspondan), una miniatura de la propia cámara y, si los avisos están activados, «Incidencias registradas: N». Las páginas del cuestionario se ven debajo, sin la navegación del sitio. Si otra regla del cuestionario pide algo antes de empezar (una contraseña, por ejemplo), su formulario se muestra ahí dentro para que el estudiante lo complete.
9. Al enviar el intento, la sesión termina y el navegador pasa a la página que el cuestionario muestre después (la revisión, si está permitida). La revisión de un intento terminado no está protegida.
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
1. «Examen bloqueado»: «El examen se ha bloqueado por el número de infracciones registradas. Un profesor tiene que desbloquearlo para que puedas continuar. Las respuestas que has dado hasta ahora están guardadas.» La cámara y la pantalla compartida se detienen. Antes de retirar el examen, la página pide al cuestionario que guarde lo escrito desde su último guardado automático (detalle en el apartado 10).
2. «Problema al abrir el examen»: «No se ha podido cargar el examen. Las respuestas que has dado hasta ahora están a salvo. Inténtalo de nuevo; si el problema continúa, avisa a tu profesor.», con «Intentar de nuevo» y «Volver al cuestionario». Aparece cuando la página ha tenido que repetir la comprobación previa, o devolver el examen a su sitio, más de tres veces en un minuto.
3. «Segunda pantalla detectada»: «El examen está oculto mientras haya más de una pantalla conectada. Desconecta la otra pantalla para continuar. Ha quedado registrado.» No tiene botón: desaparece solo al desconectarla. Solo con «Bloquear pantallas adicionales».
4. «La cámara o la pantalla compartida se han detenido»: «El examen está oculto hasta que la cámara y la pantalla compartida vuelvan a funcionar. Ha quedado registrado.», con «Activar de nuevo», que vuelve a pedir lo que falte. Al compartir de nuevo hay que elegir otra vez toda la pantalla; una ventana o una pestaña no se aceptan y el aviso sigue.
5. «Has salido de pantalla completa»: «El examen está oculto hasta que vuelvas a pantalla completa. Ha quedado registrado.», con «Volver a pantalla completa». Solo con «Pantalla completa y bloqueo del portapapeles».
6. «Abriendo el examen…»: mientras la página del intento carga o se repite la comprobación previa.
Que la segunda cámara deje de enviar imágenes o que se pierda la conexión no tapan el examen: se registran y cambian el indicador de la barra.

## 8. Qué se registra y con qué nivel
El nivel lo decide el servidor a partir de una lista cerrada de tipos de evento; lo que el navegador diga sobre la gravedad se ignora. La cronología usa estos textos.

Nivel «Infracción» (cuentan para el bloqueo):
- «Salió del examen (otra ventana, pestaña o programa)». Se registra siempre, con cualquier combinación de opciones.
- «Salió de pantalla completa». Solo con «Pantalla completa y bloqueo del portapapeles».
- «Se conectó una segunda pantalla».
- «La cámara se detuvo» y «La pantalla dejó de compartirse».
- «El navegador está controlado por un programa de automatización».
- «La página del examen dejó de responder durante un tiempo»: la señal de actividad volvió después de más tiempo que el margen. Lo anota el servidor.
- «Una respuesta contiene la palabra oculta destinada a los asistentes de IA». Lo anota el servidor al enviar el intento, buscando la palabra en las respuestas tal como se enviaron, sin distinguir mayúsculas; funciona igual en todas las versiones de Moodle admitidas.
- «Sesión bloqueada». Aparece con nivel de infracción, pero no suma al contador.

Nivel «Advertencia» (no cuentan para el bloqueo):
- «Intentó copiar», «Intentó cortar», «Intentó pegar», «Intentó abrir el menú contextual».
- «Intentó imprimir o capturar la pantalla».
- «Intentó abrir las herramientas de desarrollo».
- «Una extensión del navegador modificó la página del examen».
- «No hay ninguna cara delante de la cámara», «Hay más de una cara delante de la cámara», «La cara no se parece a la foto de identidad». Se anotan cuando la situación cambia, no en cada imagen.
- «Una respuesta cambió sin que nadie escribiera ni hiciera clic» y «Entrada generada por un programa, no por el teclado ni el ratón».
- «Intentó abrir otra página del sitio»: el examen vuelve solo al intento.
- «Conexión perdida».
- «La segunda cámara dejó de enviar imágenes».
- «Volvió a un intento que una sesión anterior dejó sin terminar».

Nivel «Información»: «Sesión iniciada», «Volvió al examen» (con el tiempo que estuvo fuera), «Volvió a pantalla completa», «Se desconectó la segunda pantalla», «La cámara vuelve a funcionar», «La pantalla vuelve a compartirse», «Vuelve a haber una sola cara delante de la cámara», «Conexión recuperada», «La segunda cámara vuelve a enviar imágenes», «Abrió una página del cuestionario», «Salió de una página del cuestionario» y «Sesión desbloqueada por un profesor».

De cada evento se guardan el tipo, el nivel, la hora, la pregunta que estaba en pantalla, la duración cuando procede y unos pocos recuentos. Nunca el texto de una respuesta.
Con «Avisar al estudiante cuando se registra algo», el estudiante ve durante unos segundos «Esto ha quedado registrado y tu profesor lo verá.» cuando sale del examen o de pantalla completa, conecta una pantalla, intenta copiar, cortar, pegar, abrir el menú contextual, imprimir o abrir las herramientas de desarrollo, o se detiene la cámara o la pantalla; y la barra muestra el contador de infracciones. Sin esa opción la supervisión es silenciosa, pero los avisos que tapan el examen siguen apareciendo.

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
Cada evento de nivel «Infracción» suma uno al contador de la sesión (salvo «Sesión bloqueada»). Las advertencias no suman.
Si «Bloquear al llegar a este número de infracciones» es mayor que 0 y una sesión que ya pasó las comprobaciones alcanza ese número, el servidor la bloquea en la siguiente señal de actividad (las incidencias se envían en un segundo, sin esperar).
- El estudiante ve «Examen bloqueado» y, en la página del cuestionario, «Pluginia Exam Guard ha bloqueado tu examen por el número de infracciones registradas. Un profesor tiene que desbloquearlo para que puedas continuar.». Desaparece el botón de intentar el cuestionario y no puede iniciar otra sesión.
- Al bloquearse, la página pide al cuestionario que guarde lo que el estudiante hubiera escrito desde el último guardado automático y retira el examen de la pantalla unos 2 segundos después. Es un intento, no una garantía: sin conexión en ese momento, o con el guardado automático de los cuestionarios desactivado en el sitio, queda lo que el cuestionario ya tenía guardado.
- El intento sigue en curso con lo guardado hasta entonces. El tiempo del cuestionario sigue corriendo.
- Un profesor con el permiso «Desbloquear sesiones de Exam Guard» pulsa «Desbloquear» en la fila del informe o en la página de evidencias y confirma: «¿Desbloquear la sesión de (nombre)? El estudiante podrá volver a abrir la página segura de examen y continuar con el intento.». Resultado: «La sesión se ha desbloqueado. El estudiante puede volver a abrir la página segura de examen.».
- La sesión bloqueada queda como «Finalizada» con sus evidencias. El estudiante abre de nuevo la página segura, acepta, repite las comprobaciones y continúa el mismo intento en una sesión nueva, cuyo contador empieza en cero y que anota «Volvió a un intento que una sesión anterior dejó sin terminar».
El bloqueo mira solo la sesión más reciente de ese usuario en ese cuestionario.

## 11. Cerrar la página, perder la conexión y volver
- Cerrar o recargar la página segura termina la sesión («Finalizada»). El intento queda en curso en el cuestionario, con sus respuestas guardadas por Moodle como en cualquier cuestionario.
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
- En los cuestionarios con límite de tiempo, el intervalo se alarga solo para que las imágenes alcancen hasta el final (cálculo en la referencia de límites). Vale para la cámara, la pantalla y la segunda cámara.
- Cada sesión guarda como máximo «Imágenes de cada tipo en una sesión» (150 de fábrica) de la cámara, otras tantas de la pantalla y otras tantas de la segunda cámara, y hasta 5 fotos de identidad. Al llegar al tope de la cámara o de la pantalla, la página deja de enviar imágenes de ese tipo sin avisar al estudiante; el examen sigue y los eventos se siguen registrando. La segunda cámara se comporta de otro modo al llegar al tope (apartado 14).
- Las imágenes se reducen en el navegador (640 píxeles de ancho la cámara y la segunda cámara, 1.280 la pantalla) y se comprimen hasta caber en 400 KB. El servidor solo acepta JPEG de tamaño razonable y vuelve a dibujar cada imagen antes de guardarla.
- Imágenes marcadas para revisar en las galerías: las de la cámara y la foto de identidad en las que el recuento de caras no es exactamente una o la similitud queda por debajo del umbral; y las de la pantalla tomadas por una incidencia.
- Solo ven las imágenes quienes pueden ver el informe de ese cuestionario (apartado 17). Los estudiantes nunca ven evidencias, ni las suyas, salvo en la exportación de datos personales de Moodle.

## 13. Caras: recuento y comparación
Todo el análisis de caras ocurre en el navegador del estudiante, con una biblioteca incluida en el plugin. No se envía ninguna imagen ni dato facial a servicios externos, y el servidor no reconoce a nadie.
- «Comprobar que hay una sola cara»: el navegador cuenta las caras de la foto de identidad y de cada imagen de la cámara, y envía solo el número. Durante el examen se anota cuando deja de haber exactamente una cara y cuando vuelve a haberla.
- «Comparar la cara con la foto de identidad»: el navegador compara la cara de cada imagen con la de la foto de identidad, y la foto de identidad con la imagen del perfil si existe. Solo se guarda un porcentaje de similitud junto a la imagen; ninguna plantilla biométrica se guarda ni sale del dispositivo. Por debajo del umbral del sitio (50 de fábrica) la imagen se marca y se anota «La cara no se parece a la foto de identidad». Con esta opción también se cuentan las caras.
- Con cualquiera de las dos opciones, la foto de identidad no se acepta sin cara o con más de una.
- La comparación está apagada para todo el sitio de fábrica. Mientras «Permitir la comparación de caras» esté desactivado, la opción no aparece en los cuestionarios y ninguno compara caras, digan lo que digan sus opciones guardadas (por ejemplo, tras restaurar una copia). Es un tratamiento de datos biométricos: en la mayoría de los países requiere base jurídica, evaluación de impacto y aprobación del delegado de protección de datos.
- Si el detector no llega a cargarse en el dispositivo del estudiante, las imágenes se toman y se guardan igual, sin recuento de caras ni similitud, y no se anotan eventos de caras.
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
- Con «Trampa para asistentes de IA», cada pregunta lleva una instrucción invisible que pide a un asistente de IA incluir en su respuesta una palabra inventada, distinta en cada sesión. Los lectores de pantalla la omiten. Al enviar el intento, el servidor busca esa palabra en las respuestas; si está, anota la infracción. Detecta el texto copiado a una IA o leído por una extensión de IA; no puede detectar una foto de la pantalla.
El plugin registra el comportamiento, no su causa. Herramientas legítimas que escriben en la respuesta sin el teclado de esa página, o extensiones que añaden elementos a todas las páginas, pueden dejar los mismos rastros: es una hipótesis que hay que contrastar con el estudiante y con el resto de evidencias, no un hecho que el plugin distinga.

## 16. Puntuación de integridad, confianza y valoración de automatización
La puntuación empieza en 100 y pierde puntos por cada cosa ocurrida, con un tope por concepto para que un solo incidente repetido no la hunda. Nunca baja de 0. Los puntos y topes exactos están en la referencia de límites.
- «Confianza»: «Alta» con 80 o más, «Moderada» de 50 a 79, «Baja» por debajo de 50.
- «Automatización»: «Probablemente automatizado» si el navegador estaba controlado por un programa, si alguna respuesta contiene la palabra oculta, si hay cinco o más entradas generadas por un programa, o tres o más respuestas que cambiaron solas. «Algunos indicios» si hay alguna entrada generada por un programa, alguna respuesta que cambió sola, o dos o más páginas respondidas demasiado rápido. «Sin indicios» en otro caso.
- La página de evidencias lo dice: «La puntuación y la valoración de automatización se calculan a partir de los eventos que aparecen más abajo. Señalan lo que merece una revisión; por sí solas no prueban nada. Conviene revisar las evidencias antes de decidir.»
El informe muestra la puntuación guardada al terminar o bloquearse la sesión (un guion mientras sigue abierta). La página de evidencias la vuelve a calcular cada vez que se abre, con el umbral de similitud vigente: puede diferir de la del informe si la sesión sigue abierta o si se cambió ese umbral.
El plugin no hace nada con la puntuación: no cambia la calificación ni el estado del intento.

## 17. Informe, evidencias y panel en directo
Quien tiene el permiso «Ver los informes y las evidencias de Exam Guard» ve en la página del cuestionario los enlaces «Informe de Exam Guard» y «Panel en directo de Exam Guard».
- Informe: una fila por sesión, con nombre, «Inicio», «Duración», «Estado», «Infracciones», «Puntuación de integridad», «Confianza», «Automatización» y las acciones «Ver las evidencias», «Desbloquear» (solo en sesiones bloqueadas) y «Eliminar». 25 filas por página; se puede ordenar. Con el permiso «Descargar el informe de Exam Guard», los botones de descarga aparecen al pie.
- Evidencias de una sesión: estado, inicio, duración, navegador y dirección IP; puntuación, confianza, automatización e infracciones; «Resumen» con los recuentos, el tiempo fuera del examen y la frase «Imágenes guardadas: … de la cámara, … de la pantalla y … de la segunda cámara.», que cuenta solo las que siguen guardadas; «Identidad»; «Cronología» (de entrada solo advertencias e infracciones; «Mostrar también los eventos informativos» enseña el resto); y las galerías «Imágenes de la cámara», «Imágenes de la pantalla» e «Imágenes de la segunda cámara». Botones: «Revisar el intento» (para quien puede ver los informes del cuestionario), «Desbloquear» y «Eliminar la sesión y las evidencias».
- Junto a la frase de las imágenes guardadas pueden aparecer otras dos: «Imágenes ya eliminadas por haber terminado su plazo de conservación: N.», cuando a esa sesión ya se le eliminaron imágenes; y «Las imágenes se eliminarán automáticamente el (fecha).», mientras la sesión conserva imágenes y el plazo de las imágenes es mayor que 0 y más corto que el de las evidencias (o las evidencias no tienen plazo). La fecha es el inicio de la sesión más los días del ajuste. Cuando no queda ninguna imagen de un tipo, su galería no aparece; sin foto de identidad guardada tampoco aparece «Identidad».
- Panel en directo: una tarjeta por cada sesión «Lista», «En curso» o «Bloqueada», con la última imagen de la cámara, «Conectado», «Sin respuesta» o «Bloqueada», los minutos desde el inicio, las infracciones y «Ver las evidencias». Primero las de más infracciones. Se actualiza solo cada 10 segundos mientras la pestaña está a la vista. No muestra a quien todavía está pasando las comprobaciones. No es vídeo en vivo.
- Moodle anota en su registro: «Sesión protegida iniciada», «finalizada», «bloqueada», «desbloqueada» y «eliminada», «Evidencias de la sesión protegida vistas» e «Informe de Exam Guard visto» (informe, panel o descarga).
Si el cuestionario deja de estar protegido («Pluginia Exam Guard» en «No»), los enlaces al informe dejan de mostrarse en su página y se borran las opciones guardadas de ese cuestionario; las sesiones y evidencias no se borran por eso.

## 18. Permisos y grupos
Los permisos son del cuestionario (se pueden ajustar por rol en el sitio, en el curso o en un cuestionario concreto).
- «Ver los informes y las evidencias de Exam Guard»: de fábrica, Profesor, Profesor sin permiso de edición y Gestor.
- «Descargar el informe de Exam Guard»: Profesor y Gestor.
- «Desbloquear sesiones de Exam Guard»: Profesor, Profesor sin permiso de edición y Gestor.
- «Eliminar sesiones de Exam Guard y sus evidencias»: Profesor y Gestor.
- «Hacer cuestionarios protegidos sin Exam Guard»: nadie.
Desbloquear y eliminar exigen además el permiso de ver los informes.
Si el cuestionario usa grupos separados, un profesor que no puede acceder a todos los grupos ve solo las sesiones, las evidencias, las imágenes y las tarjetas del panel de los miembros de sus propios grupos; si no pertenece a ninguno, no ve ninguna. Tampoco puede desbloquear ni eliminar sesiones de otros grupos.

## 19. Conservación y borrado
- Las sesiones terminadas («Finalizada», «Abandonada» o «Bloqueada») se eliminan con sus eventos e imágenes cuando han pasado los «Días de conservación de las evidencias» (90 de fábrica) desde que empezaron. Con 0 se conservan hasta que alguien las elimine. Lo hace la tarea programada, cada hora.
- Las imágenes tienen un plazo propio y más corto: «Días de conservación de las imágenes» (7 de fábrica). La misma tarea elimina las imágenes de la cámara, de la pantalla y de la segunda cámara, y la foto de identidad, de las sesiones que empezaron hace más de esos días. Con 0 las imágenes duran tanto como el resto de las evidencias.
- Al vencer ese plazo solo se van las imágenes. La sesión sigue en el informe con su cronología, su resumen, su puntuación de integridad, su confianza y su valoración de automatización, y con lo que el navegador contó en cada imagen (caras y similitud), de modo que la puntuación no cambia.
- Si el plazo de las evidencias no es 0 y es igual o más corto que el de las imágenes, todo se elimina a la vez al vencer el de las evidencias.
- Acortar después el plazo de las imágenes alcanza también a las sesiones anteriores, en la siguiente ejecución de la tarea. Alargarlo no devuelve ninguna imagen ya eliminada.
- Al borrar un intento del cuestionario se borran sus sesiones y evidencias, igual que sus respuestas.
- Al borrar el cuestionario se borran sus opciones y todas sus sesiones y evidencias.
- Un profesor con permiso puede eliminar una sesión: «¿Eliminar esta sesión de (nombre) con todos sus eventos e imágenes? Esta acción no se puede deshacer.».
- Las solicitudes de datos personales de Moodle exportan y borran las sesiones, eventos e imágenes de un usuario.
- Las copias de seguridad y la duplicación de un cuestionario llevan sus opciones de Exam Guard, no las sesiones ni las evidencias.
No hay papelera ni forma de recuperar una evidencia o una imagen eliminada desde el plugin.

## 20. Navegadores
El plugin no mira el nombre del navegador: comprueba si puede hacer lo que el cuestionario pide. Si no puede, muestra «Tu navegador no permite hacer este examen…» y no deja continuar. Se exige:
- abrir una cámara, si el cuestionario usa «Imágenes de la cámara»;
- compartir la pantalla, si usa «Imágenes de la pantalla»;
- saber cuántas pantallas hay conectadas, si usa «Bloquear pantallas adicionales»;
- pantalla completa, si usa «Pantalla completa y bloqueo del portapapeles».
Todas las protecciones funcionan en Chrome y Edge sobre Windows, macOS, Linux y ChromeOS. Un cuestionario que pide algo que el navegador no puede hacer no se abre en ese navegador: la página segura le dice al estudiante que use Chrome o Edge en un ordenador. Los móviles y tabletas no pueden compartir la pantalla, por lo que solo sirven de segunda cámara.
En la práctica:
- «Bloquear pantallas adicionales» viene marcada de fábrica y necesita Chrome o Edge, porque Firefox y Safari no saben decir cuántas pantallas hay conectadas: en ese cuestionario quedan rechazados con el mensaje de navegador no admitido. Para admitirlos hay que desmarcar esa opción, y entonces el examen no se oculta por una segunda pantalla para nadie en ese cuestionario. Sin esa opción pueden hacer el examen, con un bloqueo del teclado más débil.
- Donde el navegador no puede retener la tecla Escape, salir de pantalla completa es más fácil; cada salida se anota y oculta el examen igual.
- Un navegador que no dice qué se ha compartido no supera el paso «Compartir pantalla», aunque se comparta la pantalla entera.
- El plugin no anota en ningún sitio que una comprobación no estaba disponible en el navegador del estudiante.
La sesión guarda una descripción del navegador, visible en la página de evidencias.

## 21. Lo que el producto no puede hacer
Ninguna página web puede hacer estas cosas, y tampoco las hace ningún producto que funcione sin instalar nada:
- Impedir físicamente un segundo dispositivo (un móvil, otro ordenador). La segunda cámara es la respuesta a eso, y depende de dónde la coloque el estudiante.
- Ver máquinas virtuales, herramientas de escritorio remoto, duplicadores de señal de vídeo externos ni programas que se ocultan de la captura de pantalla.
- Garantizar sus propios controles: todo lo que se ejecuta en el navegador puede ser manipulado por un estudiante hábil. Por eso la sesión se impone en el servidor y se conservan evidencias: una sesión que deja de informar, se reinicia o muestra señales de manipulación queda señalada.
- Detectar una foto hecha a la pantalla (la marca de agua con el nombre y la fecha solo disuade y permite saber de quién era el examen fotografiado).
- Impedir la tecla de captura de pantalla.
Exam Guard hace que copiar sea más difícil, más visible y más fácil de probar. No lo hace imposible.
