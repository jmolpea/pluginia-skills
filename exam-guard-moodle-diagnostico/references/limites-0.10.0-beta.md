# Límites y valores de fábrica: Pluginia Exam Guard 0.10.0-beta

Valores leídos en el código y en la documentación de la versión 0.10.0-beta (versión interna 2026122201) el 22-12-2026. Un límite documentado es un hecho; que haya causado un caso concreto es una conclusión aparte. Los umbrales de la vigilancia en vivo no están validados con estudiantes reales.

## Ajustes del sitio
| Ajuste | De fábrica | Mínimo | Máximo |
|---|---|---|---|
| Segundos sin señal de actividad | 90 | 45 | 600 |
| Segundos entre imágenes de la cámara | 30 | 10 | 600 |
| Segundos entre imágenes de la pantalla | 30 | 10 | 600 |
| Imágenes de cada tipo en una sesión | 150 | 10 | 1.000 |
| Días de conservación de las evidencias | 90 | 0 (hasta que alguien las elimine) | 3.650 |
| Días de conservación de las imágenes | 7 | 0 (tanto como el resto de las evidencias) | 3.650 |
| Permitir la comparación de caras | Desactivado | | |
| Similitud por debajo de la cual las caras se consideran distintas | 50 | 20 | 90 |
| Permitir la revisión con IA | Desactivado | | |
| Servicio | Claude (Anthropic); también ChatGPT (OpenAI), Gemini (Google), DeepSeek u «Otro servicio o servidor propio (formato de OpenAI)» | | |
| Clave de API | Vacía | | |
| Modelo | Vacío: el elegido por el plugin para el servicio (`claude-opus-5-5`, `gpt-6.3-astra`, `gemini-4-carbon` o `deepseek-flash`); obligatorio con «Otro servicio o servidor propio» | | 100 caracteres |
| Dirección del otro servicio | Vacía; solo la usa «Otro servicio o servidor propio» | | |
| Imágenes que se envían de cada sesión | 6 | 0 (solo la lista de eventos) | 20 |
| Sesiones que se revisan cada día como máximo | 200 | 1 | 5.000 |

Cada número se valida al guardar: si no es un número entero dentro de su rango, no se guarda y la página muestra «Escribe un número entero entre (mínimo) y (máximo).» con los límites de ese ajuste. Si un valor quedara fuera de rango por otra vía, el plugin aplica el mínimo o el máximo al usarlo; uno vacío o que no es un número cuenta como el valor de fábrica.

## Opciones de cada cuestionario
| Opción | De fábrica |
|---|---|
| Pluginia Exam Guard | No |
| Pantalla completa y bloqueo del portapapeles | Marcada |
| Bloquear pantallas adicionales | Marcada |
| Imágenes de la cámara | Sin marcar |
| Imágenes de la pantalla | Sin marcar |
| Comprobar que hay una sola cara | Sin marcar; solo cuenta con las imágenes de la cámara |
| Comparar la cara con la foto de identidad | Sin marcar; no aparece mientras el sitio no la permita; solo cuenta con las imágenes de la cámara |
| Vigilar la dirección de la cabeza | Sin marcar; solo cuenta con las imágenes de la cámara |
| Buscar un móvil u otra persona | Sin marcar; solo cuenta con las imágenes de la cámara |
| Escuchar si hay voces (no se graba nada) | Sin marcar; no necesita la cámara |
| Segunda cámara con el móvil | Sin marcar |
| Trampa para asistentes de IA | Sin marcar |
| Marca de agua con el nombre del estudiante | Sin marcar |
| Avisar al estudiante cuando se registra algo | Marcada |
| Bloquear al llegar a este número de infracciones | 0 (nunca); de 0 a 9.999. Fuera de ese rango: «Debe ser un número entre 0 y 9999. Con 0 no hay límite.» |
| Revisión con IA | «No»; no aparece mientras el sitio no la permita y no haya dado los datos del servicio |

## Sesiones
| Elemento | Valor |
|---|---|
| Señal de actividad de la página segura | Cada 15 segundos. Con segunda cámara, cada 5 segundos solo antes de empezar el examen; durante el examen, cada 15 |
| Margen sin señal antes de dejar de servir el intento | 90 segundos de fábrica (ajuste del sitio) |
| Silencio tras el que la tarea cierra una sesión como «Abandonada» | 10 minutos, o cuatro veces el margen si eso es más (40 minutos con el margen máximo) |
| Tarea «Cerrar las sesiones de Exam Guard sin actividad y eliminar las evidencias antiguas» | Una vez cada hora, en un minuto fijado al instalar |
| Sesiones abiertas a la vez por usuario y cuestionario | Una; iniciar otra termina la anterior |
| Sesiones que un usuario puede iniciar en un cuestionario | 20 en una hora; cuentan todas las iniciadas en la última hora que sigan existiendo, sea cual sea su estado |
| Repeticiones automáticas antes de «Problema al abrir el examen» | Más de 3 en un minuto (comprobaciones previas repetidas o vueltas al intento) |
| Eventos por envío | 60 |
| Eventos guardados por sesión | 5.000; los que el navegador envíe después no se guardan |
| Eventos que el navegador retiene sin conexión | 500; si hay más, se pierden los más antiguos |
| Eventos que llegan con la sesión ya terminada | Se aceptan hasta 2 minutos después del final en sesiones «Finalizada» o «Abandonada»; no en las «Bloqueada». La puntuación se recalcula solo si entre ellos hay una infracción |
| Eventos mostrados en la cronología | 2.000 |
| Filas del informe por página | 25 |
| Sesiones en el panel en directo | 300; se actualiza cada 10 segundos |
| Aviso que solo advierte al estudiante | Unos 6 segundos en pantalla; el mismo aviso no se repite antes de 20 segundos |
| Aviso de que algo ha quedado registrado («Esto ha quedado registrado y tu profesor lo verá.») | Unos 9 segundos en pantalla |
| Contador «Infracciones:» de la barra del examen | Solo con los avisos activados; aparece con la primera infracción; cuenta infracciones, nunca advertencias |

## Imágenes
| Elemento | Valor |
|---|---|
| Formato | JPEG |
| Tamaño de una imagen | De 100 bytes a 400 KB |
| Lado de una imagen | De 32 a 1.920 píxeles |
| Ancho al que el navegador reduce | Cámara 640, pantalla 1.280, segunda cámara 640 píxeles |
| Tiempo mínimo entre dos imágenes del mismo tipo | 2 segundos |
| Imágenes tomadas por una incidencia o por un registro de la vigilancia en vivo | Como mucho una de cámara y una de pantalla cada 5 segundos; la vigilancia en vivo solo toma la de cámara |
| Fotos de identidad por sesión | 5 |
| Imágenes guardadas de cada tipo por sesión | 150 de fábrica (cámara, pantalla y segunda cámara, cada una con su cuenta) |
| Máximo de imágenes de una sesión con los valores de fábrica | 455 (150 de cada uno de los tres tipos y 5 de identidad) |
| Segunda cámara: cada cuánto envía el móvil | Cada «Segundos entre imágenes de la cámara» (30 de fábrica), durante todo el examen |
| Segunda cámara: qué se guarda | La primera imagen siempre; después, una por intervalo real (tabla siguiente) hasta el tope. Las demás no se guardan, pero cuentan como señal de que el móvil sigue ahí |
| Segunda cámara: al llegar al tope | No se guardan más imágenes; el móvil sigue enviando y contando como presente, sin mensaje nuevo ni advertencia |
| Segunda cámara: cuándo se da por activa | Si el móvil envió una imagen, guardada o no, en los últimos tres intervalos de cámara más 15 segundos (105 segundos de fábrica) |
| Segunda cámara: aviso de problema en el móvil | Tras 3 envíos fallidos seguidos |

### Intervalo en cuestionarios con límite de tiempo
Para la cámara, la pantalla y las imágenes guardadas de la segunda cámara, el intervalo real es el mayor de estos dos: el del ajuste del sitio, y el límite de tiempo del cuestionario repartido entre el número de imágenes permitido menos 20 (redondeado hacia arriba).
| Límite de tiempo | Imágenes permitidas | Intervalo real con 30 segundos configurados |
|---|---|---|
| Sin límite | 150 | 30 segundos: el tope se alcanza a los 75 minutos |
| 1 hora | 150 | 30 segundos |
| 2 horas | 150 | 56 segundos |
| 3 horas | 150 | 84 segundos |
Las imágenes de cámara y de pantalla tomadas por incidencias gastan del mismo tope.
En la segunda cámara el intervalo real decide qué se guarda, no cada cuánto envía el móvil: en un examen de 2 horas con los valores de fábrica se guarda más o menos una imagen por minuto, aunque el móvil envíe una cada 30 segundos. En un cuestionario sin límite de tiempo se guardan todas hasta el tope (75 minutos con los valores de fábrica) y después ninguna más; el móvil sigue contando como presente.

## Vigilancia en vivo de la cámara y del micrófono
Todo ocurre en el equipo del estudiante. Lo que se registra es siempre advertencia: no cuenta para el bloqueo.
| Qué vigila | Cada cuánto mira | Avisa al estudiante | Lo registra |
|---|---|---|---|
| Ninguna cara | 2,5 segundos | 3 miradas seguidas (unos 8 segundos) | 8 miradas seguidas (unos 20 segundos), o la tercera vez en 5 minutos |
| Más de una cara | 2,5 segundos | 2 miradas seguidas (unos 5 segundos) | 3 miradas seguidas (unos 8 segundos) |
| Cabeza girada | 2,5 segundos | 2 miradas seguidas girada (un episodio) | 4 episodios en 5 minutos, o 8 miradas seguidas (unos 20 segundos) |
| Móvil | 5 segundos o más | 2 avistamientos en 30 segundos | 4 avistamientos en 2 minutos |
| Otra persona | 5 segundos o más | 2 miradas seguidas con dos o más personas | 3 miradas seguidas |
| Voz | 1 segundo | 4 segundos de voz | 10 segundos seguidos, o 3 episodios de 4 a 9 segundos en 5 minutos |

| Elemento | Valor |
|---|---|
| Periodo de silencio tras registrar cabeza, móvil, otra persona o voz | 2 minutos la primera vez; se dobla cada vez (4, 8) hasta 10 minutos. Cada cosa lleva su cuenta |
| Periodo de silencio tras registrar ninguna cara o más de una cara | El mismo: 2 minutos, doblando hasta 10; cada una con su cuenta |
| Vuelta de la cara («Vuelve a haber una sola cara…») | Tras 2 miradas seguidas con una sola cara, y solo si la pérdida se había registrado |
| Mirada que no encuentra ninguna cara | Se repite con los ajustes de la foto de identidad y, con aceleración gráfica, con una imagen más grande, antes de contar |
| Espera entre dos miradas a la cara | Diez veces lo que tardó la mirada anterior (y nunca menos de 2,5 segundos entre miradas). Sin aceleración gráfica una mirada tarda de 2 a 4 segundos en las pruebas del mantenedor |
| Cara ausente en equipos lentos | Además de las miradas cuenta el tiempo: aviso con 2 miradas y 7 segundos; registro con 3 miradas y 20 segundos |
| Boca durante una voz | No se vigila donde una mirada tarda más de 0,3 segundos |
| Postura habitual de la cabeza | Valor central de las últimas 120 miradas (unos 5 minutos); no se juzga hasta tener 8 miradas ni sin exactamente una cara |
| Seguridad mínima del modelo para contar un móvil / una persona | 50 % / 60 % |
| Ritmo de la búsqueda de móvil en equipos lentos | Cuatro veces lo que tardó la mirada anterior, con un mínimo de 5 segundos |
| Cuándo se apaga sola la búsqueda de móvil o de otra persona | Sin aceleración gráfica o sin poder cargar el modelo (no arranca), o tras 3 miradas seguidas de más de 1,5 segundos |
| Descarga del modelo de objetos | Unos 9 MB, del propio sitio, la primera vez |
| Qué cuenta como voz | Sonido en la banda del habla, 10 decibelios por encima del ruido de fondo, con tono de voz humana (80 a 400 hercios) |
| Segundos que no se juzgan por tecleo | 1,5 segundos tras cada tecla |
| Fin de un episodio de voz | 3 segundos sin voz |
| Voz que no para | Vuelve a proponerse para el registro cada 30 segundos, dentro del periodo de silencio |
| Cara que no se parece a la foto de identidad | El evento necesita 2 imágenes de la cámara seguidas por debajo del umbral |
| Paso «Micrófono» antes de empezar | Se da por hecho cuando el micrófono oye algún sonido |


## Puntuación de integridad
Empieza en 100. Cada concepto resta puntos hasta su tope. Nunca baja de 0.
| Concepto (como aparece en el resumen) | Puntos por cada uno | Tope |
|---|---|---|
| Veces que el estudiante salió del examen | 4 | 30 |
| Tiempo fuera del examen | 1 por cada 10 segundos completos | 15 |
| Veces que el estudiante salió de pantalla completa | 5 | 20 |
| Veces que se conectó una segunda pantalla | 15 | 30 |
| Intentos de copiar, cortar, pegar o abrir el menú contextual | 2 | 12 |
| Intentos de imprimir o capturar la pantalla | 5 | 10 |
| Intentos de abrir las herramientas de desarrollo | 5 | 10 |
| Veces que se detuvo la cámara, el micrófono o la pantalla compartida | 10 | 20 |
| Veces que se registró que apartaba la mirada de la pantalla | 3 | 12 |
| Veces que se oyó una voz | 3 | 12 |
| Veces que se vio algo parecido a un móvil | 8 | 24 |
| Veces que pareció haber otra persona en la imagen | 6 | 18 |
| Indicios de máquina virtual o de sesión remota | 10 (una sola vez por sesión) | 10 |
| Imágenes con más de una cara | 5 | 20 |
| Imágenes en las que la cara no se parece a la foto de identidad | 8 | 30 |
| Imágenes sin ninguna cara | En proporción: 25 por la parte de imágenes de la cámara sin cara, entre las que tienen recuento | 25 |
| Preguntas con entrada generada por un programa | 10 | 30 |
| Respuestas que cambiaron sin que nadie escribiera ni hiciera clic | 8 | 24 |
| Navegador controlado por un programa de automatización | 40 | 40 |
| Extensiones del navegador que modificaron la página | 5 | 15 |
| Respuestas con la palabra oculta para asistentes de IA | 40 | 40 |
| Veces que la página del examen dejó de responder | 5 | 15 |
| Veces que se detuvo la segunda cámara | 5 | 15 |
| Veces que el estudiante volvió a un intento sin terminar | 5 | 15 |
| Páginas respondidas más rápido de lo que lee una persona | 5 | 20 |
| Páginas tecleadas con un ritmo mecánico | 8 | 16 |

No restan puntos: «Intentó abrir otra página del sitio», «Conexión perdida», «Sesión bloqueada», los eventos informativos (entre ellos «La búsqueda de móvil o de otra persona no pudo funcionar en este equipo» y «El navegador dibuja sin tarjeta gráfica…») y la opinión de la revisión con IA.
Las tres filas de caras se calculan con las imágenes guardadas de la cámara del ordenador (no con la foto de identidad ni con la segunda cámara), imagen a imagen: no con los eventos de la vigilancia en vivo. Por eso el resumen puede contar una imagen suelta «sin ninguna cara» o que «no se parece» sin que haya un evento en la cronología. El tiempo fuera suma las ausencias de las que el estudiante volvió.
Una sesión anota como mucho una vuelta a un intento sin terminar (al empezar) y un aviso de navegador controlado por un programa, así que en la práctica restan 5 y 40 puntos.

| Confianza | Puntuación |
|---|---|
| Alta | 80 o más |
| Moderada | De 50 a 79 |
| Baja | Menos de 50 |

## Valoración de automatización
| Valoración | Se da cuando |
|---|---|
| Probablemente automatizado | Navegador controlado por un programa (1 vez basta), o alguna respuesta con la palabra oculta, o 5 o más preguntas con entrada generada por un programa, o 3 o más respuestas que cambiaron solas; o alguna página tecleada con ritmo mecánico junto con cualquier indicio de la fila siguiente |
| Algunos indicios | Alguna pregunta con entrada generada por un programa, o alguna respuesta que cambió sola, o 2 o más páginas respondidas demasiado rápido; o alguna página tecleada con ritmo mecánico sin nada más |
| Sin indicios | Nada de lo anterior |

| Elemento | Valor |
|---|---|
| Respuesta que «cambió sola» | Cambia más de 4 segundos después de la última tecla o clic reales |
| Página respondida demasiado rápido | Con alguna respuesta y menos de 2,5 segundos por pregunta |
| Página tecleada con ritmo mecánico | 60 pulsaciones o más y, o bien la variación de las pausas entre teclas no llega a una quinta parte de la pausa media, o bien la pausa media es menor de 40 milisegundos. Las pausas de 5 segundos o más no cuentan |
| Indicio de máquina virtual o de sesión remota | El nombre de la tarjeta gráfica que da el navegador; se mira una vez, al iniciar la sesión. No cambia la valoración de automatización |
| Avisos por página de entrada generada por programa o de cambio sin teclado | Uno por tipo y pregunta; 10 por página como mucho |
| Avisos de extensiones | Uno por tipo de elemento; 5 por sesión como mucho |
| Palabras de la trampa | Dos, inventadas, de 8 letras y distintas entre sí y en cada sesión: una en el texto invisible y otra en la imagen tenue. Se buscan al enviar el intento, sin distinguir mayúsculas |

## Qué cuenta como infracción (y suma para el bloqueo)
Salir del examen; salir de pantalla completa; conectar una segunda pantalla; que se detenga la cámara; que se detenga el micrófono; que deje de compartirse la pantalla; navegador controlado por un programa; que la página deje de responder más tiempo que el margen; respuesta con la palabra oculta. Todo lo demás es advertencia o información y no suma: en particular, nada de lo que detectan la cámara y el micrófono en vivo (cara, cabeza, móvil, otra persona, voz) ni el indicio de máquina virtual.

## Columna «Detalles» de la cronología
Cuatro datos se muestran con palabras: «Caras: N», «Volumen sobre el ruido de la sala: N dB» (60 como mucho), «Movía la boca: Sí» o «No» (solo si se pudo mirar) y «Certeza: N %» (la seguridad con la que el modelo vio el móvil, de 0 a 100). Los demás recuentos salen con nombres cortos en inglés:
| Nombre | Significado |
|---|---|
| page | Número de la página del cuestionario (la primera es 0) |
| questions | Preguntas en la página |
| answered | Cambios en las respuestas de la página |
| keys, clicks | Número de teclas pulsadas y de clics (nunca qué teclas) |
| pasted | Veces que se intentó pegar |
| silent, synthetic | Cambios sin teclado ni ratón; entradas generadas por un programa |
| mean, sd | Media y dispersión, en milisegundos, del tiempo entre teclas |
| match | Similitud de 0 a 100 |
| count | Según el evento: episodios de cabeza girada o de voz, avistamientos del móvil, o personas vistas |
| ms | Lo que tardó una mirada de la búsqueda de móvil, en milisegundos |
| tag | Marca corta: el elemento que añadió una extensión; la palabra reconocida en el nombre de la tarjeta gráfica; el motivo por el que no funcionó la búsqueda de móvil (sin aceleración gráfica o equipo lento); o cuál de las dos palabras de la trampa apareció (la del texto o la de la imagen) |

## Permisos de fábrica
| Permiso (nombre en pantalla) | Roles |
|---|---|
| Ver los informes y las evidencias de Exam Guard | Profesor, Profesor sin permiso de edición, Gestor |
| Descargar el informe de Exam Guard | Profesor, Gestor |
| Desbloquear sesiones de Exam Guard | Profesor, Profesor sin permiso de edición, Gestor |
| Eliminar sesiones de Exam Guard y sus evidencias | Profesor, Gestor |
| Enviar sesiones de Exam Guard a la revisión con IA | Profesor, Gestor |
| Hacer cuestionarios protegidos sin Exam Guard | Ninguno |

## Revisión con IA
| Elemento | Valor |
|---|---|
| De fábrica | Apagada para el sitio y «No» en cada cuestionario |
| Cuándo se puede elegir en un cuestionario | El sitio la permite y hay clave (servicios con nombre), o hay dirección y modelo («Otro servicio o servidor propio») |
| Servicios | Uno para todo el sitio, cada uno con su clave y su facturación |
| Modelo de DeepSeek que acepta imágenes | Solo `deepseek-flash` |
| Reintento automático con otro modelo si la petición se declina | Solo con Claude |
| Probado contra el servicio real | Solo Claude, y solo el camino de la clave rechazada |
| Qué sesiones se pueden revisar | Las terminadas: «Finalizada», «Abandonada» o «Bloqueada» |
| Sesiones por petición a mano | Hasta 1.000 de una vez |
| Revisión diaria | Una vez al día, entre las 3 y las 4 de la madrugada (hora del servidor); sesiones sin revisión cuya última actividad fue hace más de 10 minutos y menos de 3 días; nunca las de vista previa |
| «Las sesiones con alertas» | Alguna infracción, puntuación por debajo de 100 o valoración de automatización distinta de «Sin indicios» |
| Sesiones que pone en cola la revisión diaria | 200 de fábrica para todo el sitio (ajuste, de 1 a 5.000); las pedidas a mano no cuentan |
| Duración de una ejecución de la tarea que envía | 15 minutos como mucho; si queda trabajo y el servicio responde, sigue en otra |
| Eventos enviados por sesión | Hasta 200 advertencias e infracciones; los informativos no se envían |
| Imágenes enviadas por sesión | 6 de fábrica (ajuste, de 0 a 20): foto de identidad, después las marcadas, después otras |
| Qué no se envía | Nombre del estudiante e identificadores de Moodle |
| Estados | «En espera», «Falló» o la opinión: «Nada relevante», «Conviene revisarla», «Indicios serios», «No se puede saber» |
| Opinión sobre cada alerta | «Parece real», «Parece una falsa alarma», «No está claro»; hasta 30 por sesión |
| Fallo de conexión o servicio ocupado | La sesión sigue «En espera» y se reintenta en la siguiente ejecución |
| Servicio que rechaza la petición | Esa sesión, «Falló»; la ejecución se detiene y el resto sigue «En espera» |
| Respuesta no utilizable | Esa sesión, «Falló»; la ejecución continúa |
| Sesión en «Falló» | No se reintenta sola; hay que pedirla de nuevo |
| Efecto sobre calificación, puntuación o estado | Ninguno |


## Conservación
| Qué | Cuándo se elimina |
|---|---|
| Imágenes de la cámara, de la pantalla y de la segunda cámara, y foto de identidad | A los 7 días de empezar la sesión (ajuste del sitio); con 0, cuando se elimine la sesión |
| Sesiones terminadas, con sus eventos y las imágenes que les queden | A los 90 días de empezar (ajuste del sitio); con 0, nunca por plazo |
| Lo que queda de una sesión cuando solo se eliminan sus imágenes | Estado, cronología, resumen, puntuación, confianza, valoración de automatización, el recuento de caras y la similitud de cada imagen, y la opinión de la IA si la tiene |
| Con qué frecuencia se comprueban los dos plazos | Una vez cada hora, con el cron de Moodle |
| Sesiones de un intento | Al borrar el intento |
| Todas las sesiones de un cuestionario | Al borrar el cuestionario |
| Una sesión concreta | Cuando alguien con permiso la elimina; no se puede deshacer. Con ella se va su opinión de la IA |
| Datos de un usuario | Con una solicitud de borrado de datos personales de Moodle |
| Opciones del cuestionario | Al poner «Pluginia Exam Guard» en «No» o borrar el cuestionario |

## Compatibilidad
Moodle 4.5 LTS a 5.3. PHP 8.1 o posterior. PostgreSQL, MariaDB y MySQL. Licencia GPL v3 o posterior. De fábrica, sin servicios externos, licencias ni cuentas; la revisión con IA, opcional y apagada, envía datos al servicio que configure el sitio. Idiomas: español, inglés y portugués de Brasil. Navegador del estudiante: Chrome o Edge en un ordenador para todas las protecciones; la búsqueda de móvil o de otra persona necesita además aceleración gráfica.
