# Límites y valores por defecto: AI Roleplay 1.3.0

Verificados leyendo la versión 1.3.0 beta 4 (interna 2026121605), revisión del 16-12-2026. Lo marcado «desde la 1.3.0» no existe en la 1.2.0; lo marcado «desde la beta 4», tampoco en las betas anteriores. Un límite confirmado no demuestra que haya causado un incidente concreto.

## Sesión, intentos y fechas
| Elemento | Valor verificado |
|---|---|
| Duración de la sesión | 5, 10, 15, 20 o 30 minutos. De fábrica 10. El reloj lo lleva el servidor; no hay pausa. |
| Aviso de final | Señal sonora y mensaje «Queda 1 minuto» al faltar 60 segundos. |
| Margen tras el final | 45 segundos: dentro de ese margen aún se aceptan la última respuesta y la despedida. |
| Cierre de sesiones abandonadas | Tarea cada 5 minutos; una sesión abandonada puede tardar hasta unos 5 minutos más en cerrarse. |
| Evaluación en segundo plano | Se encarga con unos 2 minutos de retraso tras el cierre desde el navegador; inmediata si cierra la tarea. |
| Intentos máximos (actividad) | 1, 2, 3, 4, 5, 10 o Ilimitado. De fábrica 2. |
| Intentos máximos (excepción) | 1 a 20, Ilimitado o «Por defecto». Es un total, no un añadido. |
| Qué gasta un intento | Que la sesión llegue a empezar. Un intento creado y no empezado no cuenta. |
| Fechas | «Permitir sesiones desde» y «Cerrar sesiones a partir de», opcionales; el cierre debe ser posterior a la apertura. Solo limitan el inicio de sesiones nuevas. |
| Excepciones | Una por usuario y una por grupo. La de usuario manda; entre varias de grupo se aplica lo más favorable por campo. |
| Avatares | 1, 2 o 3. De fábrica 1. Nombre obligatorio en los que se usan. |
| Voz en directo | Solo con 1 avatar; con 2 o 3 la actividad va por turnos, elija lo que elija el sitio o la actividad. |

## Texto: tamaños y recortes
| Elemento | Valor verificado |
|---|---|
| Nombre de la actividad | 255 caracteres. |
| Respuesta escrita del alumno | El cuadro de texto admite 2.000 caracteres. |
| Respuesta del alumno en el servidor | Se usan los primeros 5.000 caracteres; se eliminan las etiquetas HTML. Una respuesta vacía se rechaza («Tu respuesta estaba vacía…»). |
| Frase en tiempo real | Cada frase guardada se limita a 5.000 caracteres. |
| Respuesta de un avatar | Pedida de 1 a 3 frases, con un tope fijo y corto de longitud, independiente del ajuste de tokens del sitio. |
| Límites para los personajes (antes «Restricciones de contenido adicionales») | Se usan los primeros 2.000 caracteres. |
| Primera frase y Frase de despedida (desde la beta 4) | Hasta 300 caracteres cada una; solo el avatar 1. Vacías, las redacta la IA. |
| Escenario en la evaluación | Primeros 3.000 caracteres del texto sin formato. En la conversación no se ha verificado ningún recorte. |
| Rol del participante en la evaluación | Primeros 1.000 caracteres. |
| Indicaciones extra para la corrección (antes «Instrucciones de evaluación») | Primeros 8.000 caracteres; se eliminan caracteres de control. |
| Conversación enviada al evaluador | Hasta 60.000 caracteres. Si se supera, se descartan los turnos más antiguos y se conserva el final. |
| Reanudación en tiempo real | Al reconectar se recuerdan los últimos 40 turnos, hasta 1.000 caracteres cada uno. |
| Editor del escenario | Sin archivos ni imágenes adjuntas. |

## Evaluación y notas
| Elemento | Valor verificado |
|---|---|
| Rúbrica estándar | Comunicación 30 %, adherencia al rol 25 %, manejo del escenario 25 %, calidad del lenguaje 20 %. Única en la 1.2.0; de fábrica desde la 1.3.0. |
| Áreas personalizadas (desde la 1.3.0) | De 1 a 10. Nombre hasta 80 caracteres y distinto en cada área; forma de puntuar obligatoria, hasta 800; peso entero de 1 a 100, convertido a porcentaje sobre la suma. |
| Puntuación por parte | 0 a 100; la nota global se recalcula en el servidor con dos decimales. |
| Calificación máxima | Entero de 1 a 10000. De fábrica 100. Al cambiarla, las notas ya guardadas se convierten a la nueva escala (desde la 1.1.1). |
| Participación mínima | Menos de 20 palabras del alumno: aviso y revisión obligatoria. 0 palabras: nota 0 sin llamar a la IA. |
| Nota manual del profesor | Entre 0 y la calificación máxima. |
| Recalcular evaluación | No disponible en intentos calificados sin conversación guardada. Espera de 5 minutos entre dos recálculos del mismo intento por el mismo profesor; máximo 5 al día (día UTC) por profesor e intento. |
| Espera del alumno | La página consulta el estado cada 5 segundos durante unos 10 minutos; después indica que puede salir y volver. |
| Evaluación atascada | Tras 30 minutos «Evaluándose» puede volver a tomarse. |
| Al libro de calificaciones | La mejor nota entre los intentos publicados. |

## Llamadas a la IA, tiempos y cuotas
| Elemento | Valor verificado |
|---|---|
| Máx. llamadas API por usuario por minuto | De fábrica 10. Mínimo efectivo 1 (0 no lo desactiva). Ventana de un minuto de reloj. |
| Máximo de llamadas por minuto (todo el sitio) | De fábrica 300. Mínimo efectivo 1. Incluye conversación, voz, evaluación, tareas y la prueba de conexión. |
| Llamadas por intervención | Dos con voz de OpenAI o Gemini (respuesta y voz); una con voz del navegador o sin voz. La moderación de OpenAI no consume cuota. |
| Regla de dimensionado del sitio | Unas 5 llamadas por minuto por alumno en sesión simultánea. |
| Tiempo de espera de la solicitud API | De fábrica 120 s. Mínimo efectivo 30 s. Afecta sobre todo a la evaluación. |
| Respuesta de un avatar | Como máximo 45 s de espera (o el ajuste anterior si es menor). |
| Voz de servidor | Como máximo 25 s por frase. |
| Moderación de OpenAI | Como máximo 10 s; si falla, la conversación sigue sin filtrar. |
| Conexión de tiempo real | 20 s para establecerla. Máximo de 6 conexiones por alumno y minuto; por encima, la sesión sigue por turnos. |
| Frases guardadas en tiempo real | Máximo de 120 por alumno y minuto; las que excedan no se guardan. |
| Ritmo del texto en tiempo real | El texto guardado de un intento no puede superar 2.000 caracteres más 40 por segundo transcurrido desde que el servidor empezó el reloj; lo que exceda no se guarda. Una conversación normal queda muy por debajo. |
| Reintentos | Hasta 3 intentos por llamada ante saturación o error del proveedor, con esperas crecientes y sin superar el tiempo disponible. |
| Máximo de tokens por llamada API | De fábrica 4096. Mínimo efectivo 256. Con modelos que razonan, el plugin eleva el tope (hasta 16.000 en evaluación) aunque el ajuste sea menor. |
| Proceso de evaluación | Hasta 5 minutos cuando lo pide el alumno; hasta 10 al recalcular. |

## Modelos
| Proveedor | Conversación (de fábrica) | Evaluación (de fábrica) | Otros ofrecidos |
|---|---|---|---|
| OpenAI | GPT-6 Sol | GPT-6 Sol | GPT-6 Luna (económico), GPT-6 Astra (premium) |
| Anthropic | Claude Sonnet 5 | Claude Sonnet 5 | Claude Haiku 4.5 (económico), Claude Opus 5.5 (premium), Claude Opus 5 |
| Google Gemini | Gemini 3.8 Flash | Gemini 3.8 Flash | Gemini 3.5 Flash-Lite (económico), Gemini 3.1 Pro (vista previa) |
| DeepSeek | DeepSeek V4.1 Flash | DeepSeek V4 Pro | — |
Modelos de generación anterior (varios GPT-5.x, GPT-4.x, Claude 4.x y Gemini 2.5) no se ofrecen para elegir, pero siguen funcionando en actividades que ya los usan y aparecen como «(generación anterior)». Algunos modelos retirados por DeepSeek y Google se sustituyen automáticamente por su reemplazo.
El proveedor de cada actividad se deduce del modelo que tiene guardado, no del proveedor actual del sitio.
Tiempo real, de fábrica: modelo de OpenAI Realtime «gpt-realtime-2.1-mini» y de Gemini Live «gemini-3.8-live». Nombres de hasta 100 caracteres (letras, números, punto, guion y guion bajo).

## Voces
| Uso | Voces | De fábrica |
|---|---|---|
| OpenAI por turnos | Alloy, Ash, Coral, Echo, Fable, Onyx, Nova, Sage, Shimmer | Avatares 1-3: Onyx, Nova, Echo |
| Gemini por turnos | Aoede, Charon, Fenrir, Kore, Leda, Orus, Puck, Zephyr | Avatares 1-3: Charon, Kore, Puck |
| Navegador o sin voz | «Automática (voz del navegador en el idioma del curso)» | Automática |
| OpenAI Realtime | marin, cedar, alloy, ash, ballad, coral, echo, sage, shimmer, verse | marin |
| Gemini Live | Kore, Puck, Charon, Fenrir, Aoede, Leda, Orus, Zephyr | Kore |
Si la voz guardada en un avatar no existe en el proveedor actual, suena la voz por defecto de ese proveedor (Onyx en OpenAI, Kore en Gemini). En tiempo real se usa la voz del avatar 1 si existe en el motor; si no, la «Voz en tiempo real por defecto».
Anthropic y DeepSeek no ofrecen voces.
Desde la beta 4 cada voz de OpenAI y Gemini indica en la lista si suena masculina, femenina o neutra, y su estilo.

## Archivos e imágenes
| Elemento | Valor verificado |
|---|---|
| Imagen personalizada del avatar | Un archivo por avatar; PNG, JPG, JPEG, GIF o WebP; hasta 2 MB. Se muestra fija. |
| Avatares incluidos | Tres en vídeo (en reposo y hablando). Desde la 1.3.0, además 40 retratos animados, fijos con «reducir movimiento». |
| Sin imagen subida con «Imagen personalizada» («Tu imagen») | Se muestra el avatar incluido que corresponde a su número. |
| Fondo propio (desde la beta 4) | Un archivo por avatar; PNG, JPG, JPEG, GIF o WebP; hasta 2 MB; mejor horizontal. Sin imagen subida se ve el fondo Original. |
| Fondos incluidos | Siete colores; desde la beta 4, además seis lugares ilustrados (Oficina, Aula, Sala de reuniones, Tienda, Consulta médica, Fábrica). |

## Otros
| Elemento | Valor verificado |
|---|---|
| Sal de anonimización | Vacía, o de 32 a 128 caracteres (letras, números, guion, guion bajo). Vacía: se usa un identificador interno del sitio. |
| Navegadores con voz | Chrome, Edge y Safari. Otros, o sin micrófono: respuestas escritas. |
| Coste orientativo que muestra el plugin | Sesión de 10 minutos: 0,05–0,15 USD con modelos recomendados de OpenAI o Anthropic; 0,01–0,04 USD con los económicos, Gemini Flash o DeepSeek Flash. Voz de servidor: unos 0,01 USD por respuesta. Voz del navegador: gratis. Tiempo real: en los ajustes del sitio, «bastante más por minuto», sin cifra. Desde la beta 4, «Modo de voz» de la actividad indica por minuto: por turnos ≈ 0,01–0,03 USD; OpenAI Realtime ≈ 0,02–0,04 USD más que por turnos; Gemini Live ≈ hasta 0,02 USD más; y una sesión de 10 minutos ≈ 0,10–0,30 USD por turnos y ≈ 0,30–0,70 USD en directo (precios públicos de diciembre de 2026). Son estimaciones, no mediciones. |
| Control de gasto | El plugin no mide ni limita dinero; solo llamadas por minuto, duración e intentos. El tope de gasto se fija en la cuenta del proveedor. |

## Creación desde un asistente de IA (Pluginia Connect)
| Elemento | Valor verificado |
|---|---|
| Requisitos | Pluginia Connect 0.5.0 o posterior con la conexión de construcción activada; AI Roleplay 1.2.0 o posterior (1.3.0 para los campos de diseño guiado y las áreas). |
| Obligatorio al crear | Descripción del escenario (con texto) y al menos un avatar con nombre. |
| Descripción del escenario | Hasta 20.000 caracteres. Se limpia como el editor de Moodle. |
| Rol del participante | Hasta 4.000 caracteres. |
| Avatares | De 1 a 3. Nombre y Rol / Título, hasta 255 caracteres; personalidad, hasta 8.000. Apariencia: una de las tres incluidas (43 desde la 1.3.0). Voz: una de las del proveedor de voz del sitio. |
| Indicaciones extra para la corrección | Hasta 8.000 caracteres. |
| Límites para los personajes | Hasta 2.000 caracteres. |
| Primera frase y Frase de despedida (desde la beta 4) | Hasta 300 caracteres cada una. |
| Modo de voz (desde la beta 4) | Ajuste del sitio (de fábrica), por turnos, OpenAI Realtime o Gemini Live. Los dos en directo se rechazan si el administrador no deja elegir el motor por actividad. Sin clave o con más de un avatar, la actividad va por turnos. |
| Duración, intentos, micrófono | Los mismos valores que el formulario. |
| Calificación máxima | De 1 a 10.000. De fábrica 100. |
| Fechas | Con zona horaria, entre los años 2000 y 2100; vacías = sin límite. El cierre debe ser posterior a la apertura. |
| Modelos | Solo los que el administrador dejó disponibles; de fábrica, el recomendado del sitio. |
| Revisión del profesor | De fábrica, el valor del sitio; si el administrador la bloquea, no se puede cambiar. |
| Imagen personalizada del avatar | No disponible: el conector no maneja archivos. |
| Campos guiados (desde la 1.3.0) | Escenario, hasta 500 caracteres cada uno; personaje, hasta 400. Fondo: uno de los siete colores; desde la beta 4, también uno de los seis lugares o «Fondo propio» (sin imagen subida en el formulario, Original). |
| Fondo propio e imagen personalizada | No se pueden subir: el conector no maneja archivos. |
| Áreas de evaluación (desde la 1.3.0) | Lista de 0 a 10. Vacía = estándar. Mismos límites que en el formulario; rechaza nombres repetidos sin distinguir mayúsculas. |

## Diseño guiado y estudio de diseño (desde la 1.3.0)
| Elemento | Valor verificado |
|---|---|
| Campos guiados del escenario | Cuatro, hasta 500 caracteres cada uno. Vacíos de fábrica. |
| Campos guiados del personaje | Cinco por avatar, hasta 400 caracteres cada uno. Vacíos de fábrica. |
| Encargo al estudio | Desde la beta 4, de 1 a 40 000 caracteres, contando el documento adjunto y las preguntas y respuestas anteriores (en betas anteriores, 12 000); con «Incluir los campos actuales», el conjunto del formulario también hasta 40 000. Por encima: «Revisa la extensión del texto: de 1 a 40 000 caracteres». |
| Documento adjunto al estudio (desde la beta 4) | .txt, .md, .csv, .docx u .odt, leído en el navegador. Si es más largo, se usan sus primeros 36 000 caracteres y se avisa. PDF u otro formato: «No se pudo leer el documento…». |
| Dictado en el estudio (desde la beta 4) | Solo en navegadores con reconocimiento de voz; idioma de Moodle del docente. |
| Preguntas del estudio | Como máximo tres por respuesta. |
| Propuesta del estudio | De 1 a 3 personajes con nombre y como máximo 10 áreas; si no hay ningún personaje válido: «No se pudo preparar la propuesta…». Desde la beta 4 rellena todos los campos, cerca de su máximo, también las frases fijas; como fondo propone un color o un lugar, nunca «Fondo propio». |
| Coste del estudio | Una llamada al proveedor por petición; cuenta en «Máx. llamadas API por usuario por minuto». |

## Gráficos y resumen de la clase (desde la beta 4)
| Elemento | Valor verificado |
|---|---|
| Diagrama de araña | Necesita al menos 3 áreas. Con 1 o 2, solo barras. |
| Comparación con la media en un intento | Solo si todas las áreas del intento tienen media en la actividad; si no, el diagrama muestra solo el intento. |
| Qué intentos cuentan | El último intento calificado de cada alumno (también si sigue «En revisión»). Los no calificados no cuentan. |
| Grupos | Con grupos separados y sin acceso a todos los grupos, solo los alumnos de los grupos del profesor; el selector de grupo filtra el resumen. |
| Etiqueta «Reforzar» | Áreas con media inferior a 60. |
| «Con un 50 % o más» | Porcentaje de alumnos cuya nota es al menos el 50 % de la calificación máxima. |
| Distribución de notas | Cinco tramos de 20 % de la calificación máxima. |
| Áreas | Se juntan por su nombre exacto. |
| Cuándo aparece el resumen | Con al menos un intento calificado en la lista. |
