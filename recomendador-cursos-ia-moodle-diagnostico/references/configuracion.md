# Configuración: ajustes y recomendaciones

Desde 1.0.0-beta6 la página sigue este orden: Inteligencia artificial, Datos del perfil, Privacidad, Preguntas, Catálogo, Resultados, Rutas de aprendizaje, Notificaciones e Instrucciones para la IA. Ningún ajuste cambió de nombre ni de valor; en versiones anteriores los prompts estaban en «Inteligencia artificial», las rutas mostradas y el umbral en «Resultados» y «Privacidad» al final.

Todos los ajustes son de sitio: Administración del sitio › Extensiones › Bloques › Recomendador de cursos con IA › Ajustes. Solo los ve quien puede configurar el sitio. Los nombres son los de la interfaz en español. Manual público con ejemplos y simuladores: https://claude.ai/artifact/LCZgLbHfAnSBkurowGLZ95

## Requisito previo (fuera del plugin)
Proveedor de IA de Moodle con «Generar texto» activado. Opcional, «Generar imagen». El modelo, la clave, los topes por usuario y el precio se deciden ahí. Para ordenar cursos suele bastar un modelo pequeño.

## Inteligencia artificial
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| Proveedores de IA | Informativo | Indica si hay generación de texto y de imagen disponibles. | Primer sitio que mirar si el bloque no se ve. |
| Duración de la caché del ranking | 1 día | Tiempo de reutilización del ranking. | Subir con catálogos estables para gastar menos. |
| Peticiones a la IA por usuario y día | 5 | Tope de rankings nuevos por persona; incluye fallos y la corrección automática, que nunca lo supera. | Entre 3 y 5. Mínimo 1. |
| Lista sin IA cuando la IA no esté disponible | No | Desde 1.0.0-beta7. A quien no tiene recomendaciones anteriores y no puede recibirlas de la IA (límite diario o fallo), le muestra cursos que comparten palabras con sus respuestas, con el aviso de que no los ha elegido la IA. Sin peticiones a la IA. | Activar si se prefiere una lista sencilla a un mensaje de error. Compara palabras, no significados; no incluye rutas; no sustituye al proveedor. |
| Máximo de cursos por petición | 120 | Candidatos enviados; el resto se descarta por coincidencia de palabras. | Bajar para ahorrar; mejor acotar con categorías. |
| Resúmenes de curso por ejecución | 50 | Resúmenes por ejecución horaria. | Dejar. El freno real es el tope del proveedor. |

## Preguntas
Seis filas con «Texto de la pregunta», «Texto de ayuda (opcional)», «Activa» y «Orden». Vacío en las filas 1 a 4 = pregunta de fábrica traducida. Las filas 5 y 6 necesitan texto para activarse. Admiten etiquetas multilang. Recomendación: mantener una pregunta de objetivos y otra de temas y nivel, que son las que más pesan; añadir ejemplos en la ayuda. Cambiar un texto recalcula rankings.

## Datos del perfil
| Ajuste | De fábrica | Recomendación |
|---|---|---|
| Campos estándar del perfil | Ciudad, País, Institución, Departamento, Intereses y Descripción marcados | Desmarcar lo que la política de datos no permita. Sin ninguno, la IA usa solo respuestas e idioma. |
| Campos personalizados de perfil | Ninguno (solo aparece si existen) | Marcar solo campos descriptivos (puesto, área); nunca identificadores. |
«Guardado ahora» no es un ajuste: resume qué campos del perfil recibe la IA y a los cuántos días se borran los registros, o avisa de que no se borra nada si la conservación está a 0. Refleja lo guardado, no lo que se está editando.
Si se cambia lo que se envía y el sitio tiene un «Aviso de privacidad» propio, ajustarlo para que diga lo mismo. La lista que ve la persona en «Ver qué datos se usan» se actualiza sola.

## Privacidad
«Pedir consentimiento» (sí), «Aviso de privacidad» (vacío = texto de fábrica traducido, que desde 1.0.0-beta6 explica qué quita el filtro automático y que no puede reconocerlo todo), «Conservación de datos (días)» (365; mínimo efectivo 30; 0 = no se borra nada automáticamente, tampoco el registro de peticiones a la IA). Sin ajuste y siempre activo desde 1.0.0-beta7: el texto de error del proveedor se vacía del registro a los 30 días, y el botón de borrado de la persona elimina también su registro de peticiones de hace más de 24 horas. La política de uso de la IA de Moodle se exige siempre, con independencia de estos ajustes.

## Catálogo
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| Filtrar por categoría | No | Limita a categorías elegidas. | Usarlo cuando conviven cursos de catálogo con otros. |
| Categorías | Ninguna | Categorías permitidas, con subcategorías. | Con el filtro activo, elegir al menos una. |
| Métodos de matriculación | Automatriculación | Métodos que hacen candidato a un curso. | Añadir pago u otros si se usan. Sin ninguno no hay candidatos. |
| Campo de exclusión | Ninguno | Casilla de curso que significa «No recomendar». | Crear antes el campo personalizado de curso de tipo casilla. |
| Enviar campos de curso no públicos | No | Envía también campos visibles solo para profesorado o nadie. | Dejar apagado: pueden aflorar datos internos en los motivos. |

## Resultados
Los campos numéricos se validan al guardar (rangos en la referencia de límites).
«Cursos mostrados» 4, «Cursos en el ranking» 24, «Días ocultos tras un pulgar abajo» 90. Mantener el ranking igual o mayor que lo mostrado. Bloque en columna estrecha: mostrar 2 o 3.

## Rutas de aprendizaje
«Recomendar rutas de aprendizaje» (sí), «Rutas mostradas» (2), «Rutas en el ranking» (6), «Comprobar los cursos de una ruta» (no; desde 1.0.0-beta7) y «Estilo de imagen (corporativo)» (vacío = estilo plano, limpio y de colores suaves). El estilo solo actúa con proveedor de imagen. «Comprobar los cursos de una ruta» muestra a quien gestiona las rutas los cursos en los que la gente no podrá matricularse desde cada ruta; avisa, no bloquea, y no comprueba a cada persona. Recomendación: activarlo si las rutas las mantiene alguien distinto de quien configura los cursos. Las rutas se crean en «Gestionar rutas de aprendizaje».

## Notificaciones
«Avisar de cursos nuevos» (sí), «Umbral de relevancia para notificaciones» (70; solo decide qué cursos nuevos se avisan, no lo que muestra el bloque), «Actividad del usuario (días)» (90), «Usuarios por ejecución» (200). Para reducir el gasto nocturno, bajar usuarios por ejecución o días de actividad; apagar los avisos no detiene las peticiones de la tarea. Para detenerlas, desactivar la tarea programada.

## Instrucciones para la IA
| Ajuste | De fábrica | Qué hace | Recomendación |
|---|---|---|---|
| Prompt base | Solo lectura, plegado | Muestra las instrucciones fijas y su versión al pulsar «Ver el prompt base». | No editable. |
| Prompt institucional | Vacío | Tono, estilo y prioridades. Admite {sitename}, {userlang}, {maxresults}, {today}. No cambia reglas ni formato. | Pocas frases claras. Cambiarlo obliga a recalcular el ranking de todos en su siguiente visita. |

## Fuera de la página de ajustes
- Colocar el bloque: portada del sitio (modo de edición) o Área personal por defecto (Administración del sitio › Apariencia), con reinicio para todos si procede. Los usuarios pueden añadirlo a su Área personal.
- Permisos: uso (usuario identificado), añadir a la portada (gestor), añadir al Área personal (usuario identificado), gestionar rutas (gestor), ver informe (gestor).
- Preferencias de notificación de cada usuario: «Cursos nuevos que encajan con tus intereses» (aviso web activado, correo desactivado de fábrica).
- Tareas programadas: horario y activación desde la página de tareas de Moodle.

## Perfiles de configuración sugeridos
| Objetivo | Ajustes |
|---|---|
| Gasto mínimo | Caché 7 días; 2 o 3 peticiones por día; 60 cursos por petición; 12 cursos en el ranking; 50 usuarios por ejecución; modelo pequeño. |
| Catálogo grande | Filtro por categoría; campo de exclusión; revisar nombres, etiquetas y descripciones de los cursos; subir el tope por usuario del proveedor para los resúmenes. |
| Máxima privacidad | Sin campos de perfil; consentimiento activo; aviso propio; conservación de 90 a 180 días. |
| Que nadie vea un error si la IA cae | Activar «Lista sin IA cuando la IA no esté disponible», explicando a la gente que esa lista solo compara palabras. |
| Catálogo de pago | Marcar el método de pago; explicar que la matrícula se completa en la página del curso. |
