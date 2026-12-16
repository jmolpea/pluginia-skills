# Configuración de Pluginia Exam Guard

Los nombres son los de la pantalla en español. El manual público explica cada ajuste con ejemplos y simuladores: https://claude.ai/artifact/Mov34EiZsihohVW6RaRELf

## Dónde está cada cosa
- Ajustes para todo el sitio: Administración del sitio › Extensiones › Módulos de actividad › Cuestionario › Pluginia Exam Guard.
- Opciones de un cuestionario: configuración del cuestionario › «Restricciones extra sobre los intentos» › «Pluginia Exam Guard» en «Sí». Las demás opciones aparecen al elegir «Sí».
- Informe y panel en directo: enlaces «Informe de Exam Guard» y «Panel en directo de Exam Guard» en la página del cuestionario, visibles para quien puede ver los informes. Desde el informe se llega a las evidencias de cada sesión.
- Tareas programadas: Administración del sitio › Servidor › Tareas › Tareas programadas › «Cerrar las sesiones de Exam Guard sin actividad y eliminar las evidencias antiguas» (cada hora) y «Poner en cola la revisión diaria con IA de las sesiones de Exam Guard» (una vez al día). El envío de las revisiones lo hace otra tarea en segundo plano, «Revisar con IA las sesiones de Exam Guard», que se lanza sola cuando hay sesiones en espera y también necesita el cron.
- Permisos: Administración del sitio › Usuarios › Permisos › Definir roles, o los permisos del curso o del propio cuestionario.
- Quién vio, desbloqueó, eliminó o envió a la IA qué: el registro de Moodle (Informes › Registros) con los eventos «Sesión protegida…», «Evidencias de la sesión protegida vistas», «Informe de Exam Guard visto» y «Revisión con IA de una sesión protegida solicitada».

## Ajustes del sitio
| Ajuste | De fábrica | Para qué y cuándo tocarlo |
|---|---|---|
| Segundos sin señal de actividad | 90 (de 45 a 600) | Si la página segura deja de comunicarse más tiempo, el cuestionario deja de servir el intento hasta que vuelva a comunicarse, y la interrupción se registra como infracción. Subirlo si los estudiantes tienen conexiones inestables y se acumulan infracciones «La página del examen dejó de responder durante un tiempo»; cuanto más alto, más tiempo puede pasar un examen sin vigilancia antes de notarse |
| Segundos entre imágenes de la cámara | 30 (de 10 a 600) | Marca también cada cuánto envía el móvil de la segunda cámara. En cuestionarios con límite de tiempo el intervalo se alarga solo: en el ordenador se toman menos imágenes y de la segunda cámara se guardan menos |
| Segundos entre imágenes de la pantalla | 30 (de 10 a 600) | |
| Imágenes de cada tipo en una sesión | 150 (de 10 a 1.000) | Tope de imágenes de la cámara, otro igual de la pantalla y otro igual de la segunda cámara. Cada imagen ocupa hasta 400 KB. Subirlo para exámenes largos sin límite de tiempo, o si se quieren imágenes más seguidas en exámenes largos; pensar en el espacio en disco |
| Días de conservación de las evidencias | 90 | Las sesiones más antiguas se eliminan con sus eventos e imágenes. Con 0 se conservan hasta que alguien las elimine. Fijarlo según el plazo de revisión y reclamación de exámenes de la institución y con el responsable de protección de datos |
| Días de conservación de las imágenes | 7 (de 0 a 3.650) | Las imágenes de la cámara, de la pantalla y de la segunda cámara, y la foto de identidad, se eliminan cuando pasan estos días desde el inicio de la sesión; el informe, los eventos y la puntuación se conservan hasta que se eliminen las evidencias. Con 0 las imágenes duran tanto como el resto de las evidencias. Fijarlo según el tiempo que el profesorado necesita para revisar las imágenes después de un examen, con el responsable de protección de datos: pasado el plazo no se pueden recuperar |
| Permitir la comparación de caras | Desactivado | Permite al profesorado activar la comparación en sus cuestionarios. Es un tratamiento de datos biométricos: requiere base jurídica, evaluación de impacto y aprobación del delegado de protección de datos. Mientras esté desactivado, ningún cuestionario compara caras |
| Similitud por debajo de la cual las caras se consideran distintas | 50 (de 20 a 90) | Se marcan las imágenes cuya similitud con la foto de identidad queda por debajo. Más alto: más imágenes marcadas y más puntos restados a personas legítimas con mala luz. Más bajo: menos sensibilidad |
| Permitir la revisión con IA | Desactivado | Permite al profesorado activar la revisión con IA en sus cuestionarios. Es la única función que envía datos fuera del sitio: los eventos y algunas imágenes de las sesiones revisadas van al servicio configurado. Las imágenes de personas son datos personales: revisar antes el contrato con el proveedor, informar a los estudiantes y decidirlo con el responsable de protección de datos |
| Servicio | Claude (Anthropic) | Quién ejecuta el modelo, uno para todo el sitio: «Claude (Anthropic)», «ChatGPT (OpenAI)», «Gemini (Google)», «DeepSeek» u «Otro servicio o servidor propio (formato de OpenAI)». Cada servicio necesita su propia clave y factura directamente al sitio; cada empresa trata los datos con sus condiciones y en su país. Para que todo quede dentro de la organización, el último con un modelo alojado en servidores propios |
| Clave de API | Vacía | La que el servicio elegido da para su API (no la contraseña de una suscripción de chat). Obligatoria para Claude, ChatGPT, Gemini y DeepSeek; opcional para un servidor propio que no la pida. Sin clave, con un servicio con nombre la opción no aparece en los cuestionarios. Al cambiar de servicio hay que cambiar también la clave |
| Modelo | Vacío | Vacío usa el modelo elegido por el plugin para el servicio: `claude-opus-5-5` (Claude), `gpt-6.3-astra` (ChatGPT), `gemini-4-carbon` (Gemini) o `deepseek-flash` (DeepSeek). Para usar otro, su identificador tal como lo nombra el servicio; tiene que aceptar imágenes. Un modelo más pequeño del mismo servicio cuesta mucho menos y puede bastar como primer filtro en cursos muy grandes. En DeepSeek solo `deepseek-flash` acepta imágenes. Obligatorio con «Otro servicio o servidor propio». Al cambiar de servicio, vaciarlo o escribir un modelo del servicio nuevo |
| Dirección del otro servicio | Vacía | Solo para «Otro servicio o servidor propio»: la dirección base de su API, con el formato de OpenAI. Los cuatro servicios con nombre no necesitan dirección |
| Imágenes que se envían de cada sesión | 6 (de 0 a 20) | Primero la foto de identidad, después las imágenes con alertas y después otras repartidas a lo largo del examen. Con 0 solo se envía la lista de eventos. Más imágenes cuestan más y sacan más datos del sitio |
| Sesiones que se revisan cada día como máximo | 200 (de 1 a 5.000) | Tope de la revisión diaria para todo el sitio, para tener el coste bajo control. Las revisiones que pide un profesor no cuentan para este tope |

Un número fuera de su rango no se guarda: la página muestra «Escribe un número entero entre (mínimo) y (máximo).» y conserva el valor anterior. Los intervalos entre imágenes valen para las páginas que se abran después de guardarlos; una ya abierta sigue con los que cargó. El margen sin señal, el tope de imágenes y los dos plazos de conservación se aplican en el servidor desde que se guardan; los plazos, en la siguiente ejecución de la tarea programada. Acortar «Días de conservación de las imágenes» elimina también las imágenes de las sesiones anteriores que queden fuera del nuevo plazo; alargarlo no recupera ninguna.
Los ajustes de la revisión con IA están al final de la página, bajo «Revisión con IA». Los dos números se validan como los demás. Cambiar el servicio, la clave o el modelo vale para las revisiones que se envíen después; las opiniones ya escritas no cambian. Para que la revisión se pueda elegir en un cuestionario hace falta, además de permitirla, una clave (servicios con nombre) o una dirección y un modelo («Otro servicio o servidor propio»). Según la documentación del plugin, solo las peticiones a Claude se han hecho contra el servicio real, y solo por el camino de la clave rechazada; las de ChatGPT, Gemini y DeepSeek siguen la documentación de cada empresa tal como se leyó el 16-12-2026 y están cubiertas por pruebas automáticas de la petición y de la respuesta, no por llamadas reales. Antes de contar con un servicio, hacer la prueba P16 con él.

## Opciones de cada cuestionario
| Opción | De fábrica | Qué hace y qué conviene saber |
|---|---|---|
| Pluginia Exam Guard | No | En «Sí», el cuestionario solo se puede hacer en la página segura de examen. En «No» se borran las opciones guardadas |
| Pantalla completa y bloqueo del portapapeles | Marcada | Pantalla completa obligatoria; copiar, cortar, pegar, menú contextual, impresión y teclas de las herramientas de desarrollo bloqueados y registrados. Impide también pegar dentro de las respuestas. Salir de la ventana del examen se registra con o sin esta opción |
| Bloquear pantallas adicionales | Marcada | El examen no empieza y se oculta mientras haya más de una pantalla conectada. Requiere Chrome o Edge en un ordenador: un navegador que no sabe cuántas pantallas hay queda rechazado |
| Imágenes de la cámara | Sin marcar | Foto de identidad al inicio e imágenes a intervalos. Si la cámara se detiene, el examen se oculta hasta que vuelva |
| Imágenes de la pantalla | Sin marcar | El estudiante comparte toda la pantalla; imágenes a intervalos y cuando ocurre algo. Requiere Chrome o Edge en un ordenador |
| Comprobar que hay una sola cara | Sin marcar | El navegador del estudiante cuenta las caras de cada imagen y vigila la cámara de forma continua: avisa y, si dura, registra que no hay cara o que hay más de una. Solo con las imágenes de la cámara |
| Comparar la cara con la foto de identidad | Sin marcar | Solo aparece si el sitio permite la comparación. Datos biométricos: usarla solo si la organización lo ha aprobado. El evento necesita dos imágenes seguidas que no se parezcan. Solo con las imágenes de la cámara |
| Vigilar la dirección de la cabeza | Sin marcar | El navegador sigue hacia dónde apunta la cabeza. Si el estudiante se gira una y otra vez, le avisa; si continúa o se repite, lo registra como advertencia con una imagen. No sigue los ojos ni valora que mire hacia abajo, al teclado. No usarla en exámenes con apuntes o libros. Nunca bloquea el examen. Solo con las imágenes de la cámara |
| Buscar un móvil u otra persona | Sin marcar | El navegador busca en la imagen de la cámara un móvil o una segunda persona; lo que ve varias veces se registra como advertencia con una imagen. El modelo es pequeño y se equivoca. La primera vez descarga unos 9 MB del propio sitio y necesita aceleración gráfica: donde no la hay, no funciona y el informe lo dice. Nunca bloquea el examen. Solo con las imágenes de la cámara |
| Escuchar si hay voces (no se graba nada) | Sin marcar | Pide el micrófono y mide si alguien habla. No graba ni envía sonido ni reconoce palabras. Avisa al estudiante y registra como advertencia la voz que continúa o vuelve. No detecta susurros. No usarla en exámenes con audio o vídeo ni donde se pueda hablar. Si el micrófono se detiene, el examen se oculta y se anota una infracción |
| Segunda cámara con el móvil | Sin marcar | El estudiante escanea un código con su móvil, que envía imágenes de la mesa. Única opción que cubre un segundo dispositivo o una persona al lado |
| Trampa para asistentes de IA | Sin marcar | Instrucción invisible con una palabra inventada en cada pregunta y, con otra palabra, la misma instrucción dibujada muy tenue como imagen. Útil en preguntas de ensayo o de respuesta corta. Nada garantiza que una IA la siga |
| Marca de agua con el nombre del estudiante | Sin marcar | Nombre y fecha en texto muy tenue sobre el examen, para que una foto o captura muestre de quién es |
| Avisar al estudiante cuando se registra algo | Marcada | Aviso sobre el examen que dice qué se acaba de detectar, para que pueda corregirlo; otro cuando queda registrado; y el contador «Infracciones:», que cuenta solo infracciones. Conviene dejarla marcada con la vigilancia en vivo: sin ella se registra lo que solo fue un descuido. Desmarcar para una supervisión silenciosa |
| Bloquear al llegar a este número de infracciones | 0 | De 0 a 9.999; con 0 no se bloquea nunca. El tiempo del cuestionario sigue corriendo durante el bloqueo. Lo que detectan la cámara y el micrófono en vivo no cuenta |
| Revisión con IA | No | Solo aparece si el sitio la ha permitido y ha dado los datos del servicio. «A petición, las sesiones que yo elija»: solo las que el profesor marque en el informe. «Cada día, las sesiones con alertas» o «Cada día, todas las sesiones»: una vez al día, las terminadas en los últimos tres días. Es una opinión: no cambia calificaciones ni el estado del examen. Se informa a los estudiantes antes del examen |

Si se cambian las opciones con un examen en marcha, el servidor aplica las nuevas al momento (número de infracciones para bloquear, tipos de imagen que acepta), pero las páginas seguras ya abiertas siguen con las opciones con las que se cargaron. Conviene no tocarlas durante un examen.

## Permisos
| Permiso (nombre en pantalla) | Para qué | De fábrica |
|---|---|---|
| Ver los informes y las evidencias de Exam Guard | Informe, evidencias, imágenes y panel en directo | Profesor, Profesor sin permiso de edición, Gestor |
| Descargar el informe de Exam Guard | Botones de descarga del informe | Profesor, Gestor |
| Desbloquear sesiones de Exam Guard | «Desbloquear» una sesión bloqueada | Profesor, Profesor sin permiso de edición, Gestor |
| Eliminar sesiones de Exam Guard y sus evidencias | «Eliminar» una sesión con sus eventos e imágenes | Profesor, Gestor |
| Enviar sesiones de Exam Guard a la revisión con IA | Pedir opinión a la IA desde el informe o desde las evidencias | Profesor, Gestor |
| Hacer cuestionarios protegidos sin Exam Guard | Hacer el cuestionario como uno normal (por ejemplo, una adaptación acordada) | Ningún rol |
Con grupos separados en el cuestionario, quien no puede acceder a todos los grupos solo ve y gestiona las sesiones de los miembros de sus grupos.
Para eximir a un estudiante concreto: un rol con el último permiso, asignado a esa persona en ese cuestionario. Queda sin supervisión ni evidencias; es una decisión de la institución.

## Ajustes de Moodle y del servidor de los que depende
- HTTPS en todo el sitio.
- Si el servidor envía la cabecera `Permissions-Policy`, que permita `camera`, `display-capture`, `fullscreen`, `microphone` y `window-management` para el propio sitio. `microphone` hace falta desde esta versión para «Escuchar si hay voces».
- Cron en marcha. Sin él no se cierran las sesiones muertas, no se eliminan imágenes ni evidencias y las revisiones con IA se quedan «En espera».
- Para la revisión con IA, que el servidor de Moodle pueda conectar con el servicio configurado.
- En el cuestionario, no usar a la vez la seguridad del navegador con ventana emergente a pantalla completa ni Safe Exam Browser.
- El modo de grupos del cuestionario decide qué sesiones ve cada profesor.

## Configuraciones de partida
- Prueba de concepto o examen de poco riesgo: «Sí» con las opciones de fábrica (pantalla completa, una sola pantalla, avisos). No guarda imágenes.
- Examen con evidencias: añadir «Imágenes de la cámara» e «Imágenes de la pantalla», y un número de infracciones para bloquear que deje margen a despistes (por ejemplo, entre 5 y 10) con profesorado disponible para desbloquear durante el examen.
- Examen de alto riesgo: añadir «Segunda cámara con el móvil», «Comprobar que hay una sola cara» y «Marca de agua con el nombre del estudiante». Poner límite de tiempo al cuestionario para que las imágenes se repartan hasta el final; sin límite de tiempo, revisar «Imágenes de cada tipo en una sesión» frente a la duración prevista.
- Vigilancia en vivo (cabeza, móvil u otra persona, voces): empezar con un piloto, con «Avisar al estudiante cuando se registra algo» marcada, y leer las advertencias con sus imágenes antes de fiarse de ellas. Ninguno de sus umbrales está validado con estudiantes reales y no se pueden ajustar. No usar la dirección de la cabeza en exámenes con apuntes ni las voces en exámenes con audio o en los que se hable.
- Cursos grandes: la revisión con IA «A petición» para las sesiones dudosas, o «Cada día, las sesiones con alertas». Decidirlo antes con el responsable de protección de datos; limitar las imágenes por sesión y, si preocupa el coste, usar un modelo más pequeño. Pedir las opiniones dentro del plazo de conservación de las imágenes.
- Preguntas de ensayo o respuesta corta: «Trampa para asistentes de IA».
- Estudiantes con navegadores variados: decidir antes si se exige Chrome o Edge o si se desmarca «Bloquear pantallas adicionales» y no se usan «Imágenes de la pantalla»; decirlo en las instrucciones del examen.
- Adaptaciones (lectores de pantalla, dictado, necesidad de pegar texto): valorar desmarcar «Pantalla completa y bloqueo del portapapeles» en una copia del cuestionario para esas personas, o eximirlas con el permiso correspondiente.
- Con imágenes: acordar con el profesorado que las revise dentro de «Días de conservación de las imágenes» (7 de fábrica), o fijar antes del examen un plazo que cubra la revisión y las reclamaciones. Subirlo después no recupera lo eliminado.
- Siempre: un ensayo con un cuestionario de prueba antes del examen real, con los mismos equipos y navegadores, e informar a los estudiantes de lo que se registra.
- Sin tratamiento de datos biométricos: no activar «Permitir la comparación de caras». Es como viene de fábrica.
Estas configuraciones son un punto de partida razonado a partir de cómo funciona cada opción; el plugin no recomienda combinaciones ni números concretos.
