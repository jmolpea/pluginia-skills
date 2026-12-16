# Límites y valores de fábrica: Pluginia Exam Guard 0.9.0-beta

Valores leídos en el código de la versión 0.9.0-beta (versión interna 2026121601) el 16-12-2026. Un límite documentado es un hecho; que haya causado un caso concreto es una conclusión aparte.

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
| Segunda cámara con el móvil | Sin marcar |
| Trampa para asistentes de IA | Sin marcar |
| Marca de agua con el nombre del estudiante | Sin marcar |
| Avisar al estudiante cuando se registra algo | Marcada |
| Bloquear al llegar a este número de infracciones | 0 (nunca); de 0 a 9.999. Fuera de ese rango: «Debe ser un número entre 0 y 9999. Con 0 no hay límite.» |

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
| Eventos mostrados en la cronología | 2.000 |
| Filas del informe por página | 25 |
| Sesiones en el panel en directo | 300; se actualiza cada 10 segundos |
| Aviso «Esto ha quedado registrado y tu profesor lo verá.» | Unos 4 segundos |

## Imágenes
| Elemento | Valor |
|---|---|
| Formato | JPEG |
| Tamaño de una imagen | De 100 bytes a 400 KB |
| Lado de una imagen | De 32 a 1.920 píxeles |
| Ancho al que el navegador reduce | Cámara 640, pantalla 1.280, segunda cámara 640 píxeles |
| Tiempo mínimo entre dos imágenes del mismo tipo | 2 segundos |
| Imágenes tomadas por una incidencia | Como mucho una de cámara y una de pantalla cada 5 segundos |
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
| Veces que se detuvo la cámara o la pantalla compartida | 10 | 20 |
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

No restan puntos: «Intentó abrir otra página del sitio», «Conexión perdida», «Sesión bloqueada» y los eventos informativos.
Las tres filas de caras se calculan con las imágenes de la cámara del ordenador (no con la foto de identidad ni con la segunda cámara). El tiempo fuera suma las ausencias de las que el estudiante volvió.
Una sesión anota como mucho una vuelta a un intento sin terminar (al empezar) y un aviso de navegador controlado por un programa, así que en la práctica restan 5 y 40 puntos.

| Confianza | Puntuación |
|---|---|
| Alta | 80 o más |
| Moderada | De 50 a 79 |
| Baja | Menos de 50 |

## Valoración de automatización
| Valoración | Se da cuando |
|---|---|
| Probablemente automatizado | Navegador controlado por un programa (1 vez basta), o alguna respuesta con la palabra oculta, o 5 o más preguntas con entrada generada por un programa, o 3 o más respuestas que cambiaron solas |
| Algunos indicios | Alguna pregunta con entrada generada por un programa, o alguna respuesta que cambió sola, o 2 o más páginas respondidas demasiado rápido |
| Sin indicios | Nada de lo anterior |

| Elemento | Valor |
|---|---|
| Respuesta que «cambió sola» | Cambia más de 4 segundos después de la última tecla o clic reales |
| Página respondida demasiado rápido | Con alguna respuesta y menos de 2,5 segundos por pregunta |
| Avisos por página de entrada generada por programa o de cambio sin teclado | Uno por tipo y pregunta; 10 por página como mucho |
| Avisos de extensiones | Uno por tipo de elemento; 5 por sesión como mucho |
| Palabra de la trampa | Inventada, de 8 letras, distinta en cada sesión; se busca al enviar el intento, sin distinguir mayúsculas |

## Qué cuenta como infracción (y suma para el bloqueo)
Salir del examen; salir de pantalla completa; conectar una segunda pantalla; que se detenga la cámara; que deje de compartirse la pantalla; navegador controlado por un programa; que la página deje de responder más tiempo que el margen; respuesta con la palabra oculta. Todo lo demás es advertencia o información y no suma.

## Columna «Detalles» de la cronología
Algunos eventos llevan recuentos con nombres cortos en inglés:
| Nombre | Significado |
|---|---|
| page | Número de la página del cuestionario (la primera es 0) |
| questions | Preguntas en la página |
| answered | Cambios en las respuestas de la página |
| keys, clicks | Número de teclas pulsadas y de clics (nunca qué teclas) |
| pasted | Veces que se intentó pegar |
| silent, synthetic | Cambios sin teclado ni ratón; entradas generadas por un programa |
| mean, sd | Media y dispersión, en milisegundos, del tiempo entre teclas |
| faces, match | Caras contadas; similitud de 0 a 100 |
| tag | Marca corta del elemento que añadió una extensión |

## Permisos de fábrica
| Permiso (nombre en pantalla) | Roles |
|---|---|
| Ver los informes y las evidencias de Exam Guard | Profesor, Profesor sin permiso de edición, Gestor |
| Descargar el informe de Exam Guard | Profesor, Gestor |
| Desbloquear sesiones de Exam Guard | Profesor, Profesor sin permiso de edición, Gestor |
| Eliminar sesiones de Exam Guard y sus evidencias | Profesor, Gestor |
| Hacer cuestionarios protegidos sin Exam Guard | Ninguno |

## Conservación
| Qué | Cuándo se elimina |
|---|---|
| Imágenes de la cámara, de la pantalla y de la segunda cámara, y foto de identidad | A los 7 días de empezar la sesión (ajuste del sitio); con 0, cuando se elimine la sesión |
| Sesiones terminadas, con sus eventos y las imágenes que les queden | A los 90 días de empezar (ajuste del sitio); con 0, nunca por plazo |
| Lo que queda de una sesión cuando solo se eliminan sus imágenes | Estado, cronología, resumen, puntuación, confianza, valoración de automatización y el recuento de caras y la similitud de cada imagen |
| Con qué frecuencia se comprueban los dos plazos | Una vez cada hora, con el cron de Moodle |
| Sesiones de un intento | Al borrar el intento |
| Todas las sesiones de un cuestionario | Al borrar el cuestionario |
| Una sesión concreta | Cuando alguien con permiso la elimina; no se puede deshacer |
| Datos de un usuario | Con una solicitud de borrado de datos personales de Moodle |
| Opciones del cuestionario | Al poner «Pluginia Exam Guard» en «No» o borrar el cuestionario |

## Compatibilidad
Moodle 4.5 LTS a 5.3. PHP 8.1 o posterior. PostgreSQL, MariaDB y MySQL. Licencia GPL v3 o posterior. Sin servicios externos, licencias ni cuentas. Idiomas: español, inglés y portugués de Brasil. Navegador del estudiante: Chrome o Edge en un ordenador para todas las protecciones.
