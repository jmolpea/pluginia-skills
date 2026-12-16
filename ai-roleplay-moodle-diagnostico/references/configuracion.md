# Configuración de AI Roleplay (versión 1.3.0 beta 4; lo marcado «desde la 1.3.0» no existe en la 1.2.0, y lo marcado «desde la beta 4», tampoco en las betas anteriores)

Nombres tal como aparecen en pantalla en español. Entre paréntesis, el valor de fábrica. Revisado el 16-12-2026. Explicación ampliada para personas: https://claude.ai/artifact/9rrxnBoMsHAgMzhKErn92D

## Ajustes del sitio
Ruta: Administración del sitio › Extensiones › Módulos de actividad › AI Roleplay. Una sola página con secciones; arriba hay un enlace al manual de configuración. Todo se aplica tras «Guardar cambios».

### Licencia
- Clave de licencia (vacía). Ligada a la dirección exacta del sitio. Recomendación: pedir clave nueva ante cualquier cambio de dirección (http/https, www, subcarpeta).

### Claves API de proveedores de IA
- Clave API principal de OpenAI. Modelos GPT, voces de OpenAI, OpenAI Realtime y moderación.
- Clave API secundaria de OpenAI (opcional). Solo para las voces de OpenAI; sirve para separar ese gasto.
- Clave API de Anthropic. Modelos Claude. Sin voces.
- Clave API de Google Gemini. Modelos Gemini, voces de Gemini y Gemini Live.
- Clave API de DeepSeek. Modelos DeepSeek. Sin voces. Trata datos en China: consultar con protección de datos.
- Probar la conexión con la IA › «Ejecutar la prueba de conexión». Comprueba licencia, los dos modelos recomendados del proveedor de chat y el proveedor de voz, con los ajustes guardados. No comprueba el modelo concreto de cada actividad ni el tiempo real.
Recomendación: una clave dedicada a Moodle y un límite de gasto mensual en la cuenta del proveedor.

### Texto a voz (voces de los avatares)
- Proveedor de TTS (OpenAI): OpenAI, Google Gemini, Voces del navegador, Sin voz. Determina la lista de voces de las actividades. Al cambiarlo, las actividades suenan con las voces por defecto del nuevo proveedor hasta que el docente vuelva a elegir.
Recomendación: OpenAI o Gemini para calidad; navegador para coste cero; con Anthropic o DeepSeek como proveedor de chat hay que elegir aquí otra opción.

### Voz en tiempo real
- Motor de voz (Por turnos): Por turnos, OpenAI Realtime, Gemini Live. Vale para todo el sitio, salvo en las actividades que eligen otro «Modo de voz» cuando el ajuste siguiente lo permite. Su descripción advierte que en tiempo real la transcripción que se guarda y se evalúa, también la del avatar, la comunica el navegador del alumno y no se puede contrastar con la llamada; recomienda mantener activada la revisión del profesor.
- Desde la beta 4, El profesorado elige el motor de voz de cada actividad (activado en instalaciones nuevas; desactivado en sitios que se actualizan desde la 1.2 o desde una beta anterior, para no saltarse la elección del administrador). Activado, el formulario de la actividad muestra «Modo de voz» y el docente puede usar la voz en directo en una actividad aunque el sitio esté «Por turnos», o al revés; solo aparecen los motores cuya clave tiene el sitio. Desactivado, el formulario no muestra «Modo de voz» y todas las actividades usan el «Motor de voz» del sitio, aunque tengan guardada otra elección.
- Modelo de OpenAI Realtime / Modelo de Gemini Live. Visibles solo con su motor.
- Voz en tiempo real por defecto (marin / Kore). Se usa cuando la voz del avatar no existe en el motor en directo.
Recomendación: activar solo tras actualizar el aviso de privacidad, con actividades de un avatar y empezando por un grupo pequeño; cuesta bastante más por minuto. Para probarlo en una sola actividad, dejar el sitio «Por turnos», activar la elección del profesorado y elegir el motor en «Modo de voz» de esa actividad.

### Proveedor de chat y modelos
- Proveedor de chat (OpenAI): OpenAI, Anthropic (Claude), Google Gemini, DeepSeek. Vale para conversación y evaluación de las actividades nuevas.
- Modelos de OpenAI / Anthropic / Gemini / DeepSeek (todos). Qué modelos puede elegir el docente. Vacío equivale a todos.
- Estimaciones de coste. Texto informativo.
Recomendación: no retirar la clave de un proveedor anterior mientras haya actividades con sus modelos.

### Calificación
- Revisión del profesor antes de publicar (marcada, sin bloquear). Valor inicial de las actividades nuevas. Con «Bloqueado» se impone a todas, incluidas las existentes.

### Seguridad
- Activar moderación de contenido de OpenAI (sí). Solo con modelos de OpenAI y por turnos.
- Máximo de tokens por llamada API (4096). Afecta en la práctica a la evaluación.
- Anonimización de estudiantes. Informativo; siempre activa. El nombre de pila sí se envía.
- Sal de anonimización (vacía). Normalmente no se toca.

### Aviso RGPD
- Texto del aviso RGPD (texto estándar). HTML. Vacío: se muestra el estándar. El estándar menciona el nombre de pila y los dos modos de voz. Debajo del texto, cada actividad añade siempre un párrafo, que no se puede quitar, con lo que envía según su motor de voz real: por turnos, nombre de pila y texto, sin voz; en tiempo real, la voz (del navegador a OpenAI o Google) y el nombre de pila. Recomendación: nombrar al proveedor real y enlazar la política de privacidad. Los sitios actualizados conservan su texto guardado: el estándar anterior decía que el audio no se envía al proveedor de IA, falso en tiempo real; si se usa el tiempo real, cambiarlo. Mientras el texto guardado sea ese y el motor sea de tiempo real, el ajuste muestra un aviso amarillo; el plugin nunca cambia el texto.

### Avanzado
- Tiempo de espera de la solicitud API (segundos) (120).
- Máx. llamadas API por usuario por minuto (10).
- Máximo de llamadas a la API por minuto (todo el sitio) (300).
Recomendación: subir el límite por usuario a 16-20 en práctica de idiomas con frases cortas; dimensionar el del sitio a 5 llamadas por alumno simultáneo.

## Ajustes de la actividad
Ruta: en el curso, Añadir una actividad o un recurso › AI Roleplay. Arriba del formulario hay un enlace al manual de configuración.

### General
- Nombre de la actividad (obligatorio).
- Descripción. Texto para el curso; la IA no lo usa.
- Intentos máximos (2).
- Entrega grupal (no). Solo anota el grupo del alumno en cada intento; no crea trabajo en equipo.

### Disponibilidad
- Permitir sesiones desde (desactivado).
- Cerrar sesiones a partir de (desactivado).

### Escenario y rol del participante
- Desde la 1.3.0, campos guiados del escenario (vacíos, hasta 500 caracteres): ¿Dónde ocurre y qué ha pasado?, ¿Qué debe conseguir el participante?, Datos, recursos y límites, ¿Qué debe quedar acordado o entregado al final? (en betas anteriores, «¿Cómo debe cerrar la conversación?»). Los ven el alumno, los avatares y el evaluador. Desde la beta 4 van en orden fijo, sin flechas, con una nota arriba: «El participante verá este apartado antes de empezar, y todos los avatares lo conocen».
- Rol del participante (vacío). Desde la beta 4 va justo después de «¿Dónde ocurre y qué ha pasado?», con un ejemplo dentro del cuadro. Quién es el participante: su cargo y qué puede decidir. Se muestra como «Tu rol en este escenario» y lo conocen todos los avatares.
- Descripción del escenario (vacía; desde la 1.3.0 se llama «Detalles adicionales (opcional)»). La ven el alumno, los avatares y el evaluador. Poner lo esencial al principio.
- Duración de la sesión (minutos) (10).
- Micrófono (Manos libres (envío tras una pausa)); otras: Pulsar para hablar y pulsar para enviar; Mantener pulsado para hablar. Las actividades anteriores a 1.1.0 conservan «Mantener pulsado».
- Desde la beta 4, Modo de voz (Ajuste del sitio: …). Opciones: el ajuste del sitio; Por turnos (≈ 0,01–0,03 USD por minuto); OpenAI Realtime, voz en directo (≈ 0,02–0,04 USD más por minuto que por turnos); Gemini Live, voz en directo (≈ hasta 0,02 USD más por minuto que por turnos). Solo aparece si el administrador activó «El profesorado elige el motor de voz de cada actividad», y solo con los motores cuya clave tiene el sitio. La voz en directo solo se aplica con un avatar; con más, la actividad va por turnos. Su ayuda estima una sesión de 10 minutos en unos 0,10–0,30 USD por turnos y unos 0,30–0,70 USD con voz en directo (precios públicos de diciembre de 2026, orientativos). Las actividades existentes quedan en «Ajuste del sitio».

### Evaluación por áreas (desde la 1.3.0)
- Áreas de evaluación (Estándar: las cuatro dimensiones fijas). «Áreas personalizadas» muestra Número de áreas y, por área, Nombre del área, ¿Cómo se califica? y Peso relativo (1–100). Las actividades anteriores siguen en Estándar.
- Desde la beta 4 cada área es una ficha con ✕ para quitarla y un botón «+ Añadir área» (hasta 10), sin flechas. Las cuatro primeras vienen rellenas con las áreas estándar como ejemplo editable. Corregido en la beta 4: en la beta 3, con áreas personalizadas, solo se podía escribir en la última.
- Indicaciones extra para la corrección (opcional) (vacías; antes «Instrucciones de evaluación»), al final de esta sección. Lo que las áreas no dicen: qué cuenta como error grave, qué valorar especialmente y cómo quiere la retroalimentación (tono, extensión, idioma). No cambian las áreas ni los pesos. El alumno no las ve.

### Avatares
- Número de avatares (1).
- Desde la beta 4, con menos avatares, los bloques «Avatar 2» y «Avatar 3» desaparecen enteros (antes podían quedar campos bloqueados).
- Por avatar: Nombre (Alex, Jordan, Morgan); Rol / Título (Interlocutor); desde la 1.3.0, cinco campos guiados del personaje (vacíos, hasta 400 caracteres; solo los recibe la IA del personaje; nota «Guion privado…»); Personalidad y estilo de interacción (vacía; el alumno no la ve; desde la 1.3.0, «Detalles adicionales (opcional)»); Voz (antes «Voz TTS»; desde la beta 4 cada opción dice si suena masculina, femenina o neutra y su estilo, p. ej. «Onyx — masculina · grave y con autoridad»); Apariencia del avatar (el avatar incluido de su número; desde la 1.3.0, también 40 retratos; desde la beta 4 se elige pulsando el retrato en una galería a todo el ancho, sin lista, con la casilla «Tu imagen» para subir una propia y la vista previa «Así lo verá el participante»); Fondo (Original; antes «Fondo del retrato»); Subir imagen personalizada del avatar (al elegir «Tu imagen»).
- Fondo: siete colores (Original, Celeste, Menta, Arena, Lila, Azul noche, Blanco); desde la beta 4, seis lugares ilustrados (Oficina, Aula, Sala de reuniones, Tienda, Consulta médica, Fábrica) y «Fondo propio», con «Subir fondo propio» (PNG, JPG, GIF o WebP, hasta 2 MB, un archivo; mejor horizontal; sin imagen se ve Original). Delante de un lugar o fondo propio el personaje se muestra más pequeño, en una ficha más ancha. Luce mejor con los retratos de la galería, de fondo transparente.
- Solo el avatar 1, desde la beta 4: Primera frase (opcional) y Frase de despedida (opcional) (vacías; hasta 300 caracteres cada una). Si se escriben, el avatar 1 empieza o se despide siempre con esa frase exacta; vacías, las redacta la IA.
- Estudio de diseño con IA (desde la 1.3.0), arriba del formulario: propone un diseño que se aplica al formulario solo al pulsar «Aplicar al formulario» y se guarda a mano. «Incluir los campos actuales de diseño» viene desmarcado. Desde la beta 4: encargo de hasta 40 000 caracteres, botón «🎤 Dictar» (reconocimiento de voz del navegador), botón «📎 Adjuntar documento» (.txt, .md, .csv, .docx, .odt; lo lee el navegador y lo añade al encargo; PDF no) y propuestas que rellenan todos los campos con detalle, también la primera frase, la despedida y un fondo de lugar.
Recomendación: lo que el alumno no debe saber va en la personalidad, no en el escenario. Nombres distintos y fáciles de pronunciar si hay varios avatares.

### Modelos de IA
- Modelo de IA para la conversación del juego de roles (recomendado del proveedor). Prima la rapidez.
- Modelo de IA para evaluación final (recomendado del proveedor). Prima el criterio; se ejecuta una vez por intento.

### Calificación y flujo de trabajo
- Calificación máxima (100). Conviene fijarla antes de que haya intentos; si se cambia después, las notas guardadas se convierten a la nueva escala.
- Revisión del profesor antes de publicar (valor del sitio). En gris si el administrador la bloquea.
- Notificar al estudiante cuando se publique la calificación (sí).

### Seguridad de la actividad
- Límites para los personajes (opcional) (antes «Restricciones de contenido adicionales (opcional)»). Lo que los personajes nunca deben hacer o decir, además de las protecciones del sitio: temas que evitar, lenguaje, datos que no deben inventar y qué hacer si el alumno se sale del caso. Se aplican durante la conversación, también en tiempo real; no a la corrección.

### Ajustes comunes y finalización
- Modo de grupo y agrupamiento: filtran y limitan lo que ve cada profesor en «Entregas».
- Finalización › El estudiante debe completar una sesión de roleplay. Se cumple al terminar una sesión, antes de la evaluación. Para exigir nota, usar las condiciones de calificación de Moodle.

## Páginas del profesorado
- Entregas: desde la beta 4 empieza con «Resumen de la clase» (participantes evaluados, nota media, porcentaje con un 50 % o más, áreas a reforzar, diagrama de araña de la media, media por área de menor a mayor con «Reforzar» por debajo de 60 y distribución de notas en cinco tramos de 20 %). Después, la lista de intentos y el detalle con avisos, resumen, conversación, «Perfil de la evaluación» (diagrama de araña del intento frente a la media de la actividad y barras por área con la diferencia, p. ej. «+12 frente a la media»), desglose, «Recalcular evaluación final», nota y comentario, «Publicar calificación», «Guardar cambios», «Retirar la nota y devolverla a revisión» y borrado.
- Excepciones de usuario/grupo: Tipo de excepción, Usuario o Grupo, Intentos máximos, Apertura, Cierre.
- Reinicio del curso: casillas para borrar intentos y evaluaciones, y para borrar excepciones (marcadas de fábrica).

## Desde un asistente de IA (Pluginia Connect)
Con Pluginia Connect 0.5.0 o posterior y su conexión de construcción activada, un asistente de IA puede crear o cambiar la actividad con los ajustes del formulario, salvo las imágenes subidas (imagen personalizada y fondo propio) (desde la 1.3.0, también campos guiados, retratos, fondo y áreas de evaluación; desde la beta 4, primera frase y despedida, fondos de lugar y modo de voz, este último en directo solo si el administrador deja elegir), y siempre con confirmación en el asistente o aprobación en Moodle. Los ajustes del sitio no se pueden tocar desde ahí. Detalle en la referencia de funcionamiento y de límites.

## Perfiles de configuración recomendados
| Objetivo | Sitio | Actividad |
|---|---|---|
| Coste mínimo | TTS del navegador, motor por turnos | Modelo económico para conversar, 5 minutos, 1-2 intentos |
| Experiencia más natural | Motor OpenAI Realtime o Gemini Live, aviso RGPD actualizado | Un avatar |
| Voz en directo solo en algunas actividades | Motor por turnos y «El profesorado elige el motor de voz de cada actividad» activado | «Modo de voz» en directo, un avatar |
| Prueba con nota | Revisión del profesor activada | 1 intento, fechas, modelo recomendado para evaluar |
| Práctica de idiomas | Límite por usuario 16-20 | Intentos ilimitados, publicación automática, «Pulsar para hablar» |
| Menores o temas delicados | Moderación activada, modelos de OpenAI | Límites para los personajes, revisión del profesor |
