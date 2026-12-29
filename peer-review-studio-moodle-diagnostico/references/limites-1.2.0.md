# Límites y valores por defecto: Peer Review Studio 1.2.0

Verificados en el código de la versión 1.2.0 (interna 2026122901) el 29-12-2026, salvo las filas marcadas como estimación. Distinguir siempre el límite del plugin del límite de Moodle o del servidor (tamaño de subida, cron, proveedor de IA).

## Requisitos
| Elemento | Valor |
|---|---|
| Moodle | 4.5 a 5.3 |
| Licencia, clave o ajustes de sitio propios | Ninguno |
| Cron de Moodle | Imprescindible para emparejar por fechas, recordar, reasignar, escalar y publicar |
| IA | Opcional; requiere un proveedor de IA de Moodle con la acción «Generar texto» |

## Entrega
| Elemento | Límite o valor |
|---|---|
| Entregas por alumno y actividad | 1 (editable hasta que tiene revisor) |
| Ficheros por entrega | 20, sin subcarpetas |
| Tamaño de cada fichero | El máximo de subida del curso; el plugin no añade otro |
| Tipos de fichero | Sin restricción propia para entregar |
| Tipo de entrega por defecto | Subida de fichero |
| Nombre de la actividad | Obligatorio, hasta 255 caracteres |

## Revisores y seguimiento
| Elemento | Límite o valor |
|---|---|
| Revisiones que cada alumno debe completar | Por defecto 2, mínimo 1 |
| Objetivo de revisiones recibidas por entrega | Por defecto 2, mínimo 1; máximo real = alumnos con entrega menos 1 |
| Asignación automática | Activada por defecto |
| Modo del grupo de revisores | Por defecto «Cualquier alumno elegible» |
| Evitar revisiones recíprocas | Desactivado por defecto |
| Recordar a revisores inactivos | Por defecto 2 días; 0 lo desactiva; un solo recordatorio por revisión |
| Reasignar revisiones no completadas | Por defecto 4 días; 0 lo desactiva; debe ser mayor que el recordatorio |
| Reasignaciones automáticas | Se reencola mientras la entrega no acumule más de 3 revisiones retiradas |
| Frecuencia de la tarea programada | Cada 10 minutos |
| Espera de bloqueo al emparejar o guardar una entrega | Hasta 10 segundos; si no, mensaje «Tu entrega ya se está guardando…» o se pospone el reparto |
| Mismo revisor para la misma entrega | Nunca dos veces, ni tras una retirada |

## Rúbrica
| Elemento | Límite o valor |
|---|---|
| Criterios | De 1 a 5 |
| Niveles por criterio | De 2 a 4; un criterio con etiqueta y menos de 2 niveles da error |
| Etiquetas de criterio y de nivel | Hasta 255 caracteres |
| Peso del criterio | Por defecto 1; mínimo 0,1 (un valor menor da el error «El peso del criterio debe ser 0,1 o mayor») |
| Puntuación de nivel | No negativa; al menos un nivel del criterio debe valer más de 0 |
| Rúbrica de fábrica | 3 criterios de peso 1, niveles con 1, 2, 3 y 4 puntos |
| Nota mínima con la rúbrica de fábrica | 25 % del máximo de la entrega |
| Con revisiones ya hechas | No se pueden quitar criterios ni niveles; lo demás sí y se recalcula |

## Calificación
| Elemento | Límite o valor |
|---|---|
| Calificación máxima de la entrega | Por defecto 100; no negativa |
| Calificación máxima de revisión | Por defecto 0 (desactivada); no negativa |
| Máximo de la actividad en el libro | Suma de ambos; si la suma es 0, la actividad no tiene calificación |
| Calificación para aprobar | No puede superar esa suma |
| Nota fijada por el docente | Entre 0 y la suma de máximos (se recorta); admite coma o punto decimal |
| Avisos por nota fijada | Uno al fijarla o cambiarla; ninguno al guardar la misma nota ni al quitarla |
| Redondeo | 2 decimales |
| Entrega sin ninguna revisión | Sin nota (no 0) |

## Panel del tutor
| Elemento | Límite o valor |
|---|---|
| Filas de participantes por página | 25 |
| Entregas listadas en «Requiere atención» | Hasta 20 |
| Nombres en un aviso de escalado | Hasta 10, después puntos suspensivos |
| Búsqueda | Por nombre; por correo solo si el sitio muestra el correo como dato de identidad |
| Participantes sin entrega | No aparecen |
| Lista «Notas de IA de 100 o 0 anteriores a la versión 1.1.1» (desde 1.2.0) | Hasta 100 filas, con el recuento del resto; solo notas de IA de exactamente 100 o 0 anteriores al momento en que el sitio alcanzó la 1.1.1; no aparece si no hay ninguna |
| Recuadro «¿Puede salir bien el emparejamiento?» (función opcional, desde 1.2.0) | Apagado de fábrica; cuenta a los matriculados activos que pueden entregar y revisar; es un cálculo, no un reparto; con grupos separados, el tutor que no puede ver todos los grupos ve solo el cálculo de sus grupos (con una nota que lo dice; los demás grupos no se cuentan ni se nombran) y no ve el recuadro si no está en ningún grupo o si los revisores se toman de grupos distintos |

## Revisión por IA
| Elemento | Límite o valor |
|---|---|
| Activada por defecto | No |
| Peso de la nota de la IA | Por defecto 30 %; de 0 a 100 |
| Respaldo por IA | Desactivado por defecto; solo configurable con la IA activada |
| Mostrar a la IA el trabajo revisado | Desactivado en actividades nuevas; activado al actualizar solo en las que ya tenían la IA; solo configurable con la IA activada |
| Permitir que la IA vea el trabajo revisado (ajuste del sitio) | Desactivado por defecto; sin él, la opción de la actividad no tiene efecto |
| Escala de las notas de IA | 0 a 100, después se lleva a la escala de la actividad |
| Respuesta de IA con nota fuera de 0 a 100 o sin nota | Desde 1.1.1 se descarta y cuenta como un fallo (se reintenta); hasta 1.1.0 se recortaba a 0 o a 100 |
| Respuesta de IA con nota válida y sin comentario | Desde 1.2.0 se descarta y cuenta como un fallo (se reintenta, con el mismo tope de reintentos); hasta 1.1.1 se guardaba con el comentario vacío |
| Respuesta de IA que llega tras borrar a su autor o revisor, o tras vaciar la actividad | Desde 1.1.1 se descarta sin guardar nada |
| Nombres de los ficheros adjuntos | Desde 1.1.1 no se envían a la IA (solo posición y tipo) |
| Formatos que la IA puede leer | Texto en línea; documentos .docx y .odt; ficheros de texto (txt, md, csv, tsv, json, xml, yaml, tex, rtf, html, css y código fuente habitual) o cualquier fichero que Moodle identifique como texto |
| Formatos que impiden la nota de IA | Cualquier otro en la entrega: PDF, imágenes, .doc, hojas de cálculo, presentaciones, comprimidos, audio, vídeo |
| Tamaño de fichero legible | Hasta 20 MiB por fichero; uno mayor cuenta como ilegible |
| Cuerpo de un .docx u .odt | Hasta 8 MiB de contenido interno |
| Texto total de una entrega | Hasta 120.000 caracteres; si lo supera, la IA no la califica (no se recorta) |
| Lectura parcial | No existe: o se lee la entrega completa o no se califica |
| Imágenes, tablas incrustadas como imagen, gráficos | No se envían |
| Peticiones por actividad (estimación) | Hasta una por entrega más una por revisión enviada, más las de respaldo |
| A nombre de quién cuenta cada petición | Del autor (entrega) o del revisor (revisión); aplican los límites por usuario y de sitio de Moodle |
| Reintentos ante fallo del proveedor (estimación) | Reintentos automáticos de Moodle con esperas crecientes; el plugin abandona cuando la espera entre dos intentos llega a unos 30 minutos (en torno a una hora en total) |
| Reintentos ante límite de peticiones (estimación) | Igual, pero abandona cuando la espera alcanza unas 4 horas (varias horas en total) |
| Tras abandonar | La evaluación de IA no se vuelve a intentar sola; la nota queda sin esa parte. Desde 1.2.0, con la función opcional «Reanudar la calificación por IA abandonada cuando llegue una revisión nueva» (apagada de fábrica), la nota de la entrega se vuelve a pedir con cada revisión posterior; la valoración de una revisión no se reanuda |
| Reintento diario del respaldo (desde 1.2.0) | 3 días en una instalación nueva; 0 («Ninguno») en un sitio que ya tenía el plugin y actualiza, hasta que el administrador lo cambie; de 0 a 7; uno por día, cada uno con sus reintentos cortos; el aviso a tutores llega tras fallar el último. Con 0, aviso al abandonar el primer día |
| Lo que el reintento diario no cubre | Autor sin política de IA aceptada o trabajo ilegible: aviso inmediato a los tutores, sin reintento. Respaldo que deja de estar disponible con intentos pendientes (primer día o reintentos diarios): un único aviso a los tutores en el siguiente intento, sin más reintentos. Nota fijada por un docente: el respaldo se detiene sin avisar a nadie |
| Página de prueba del administrador | Una petición mínima; admite hasta 5 minutos de espera |
| Modelo, temperatura, tokens, coste | No los fija el plugin: dependen del proveedor de IA del sitio |

## Copiar la rúbrica de otra actividad (función opcional, desde 1.2.0)
| Elemento | Límite o valor |
|---|---|
| Activada por defecto | No (ajuste del sitio) |
| Quién puede | Quien puede gestionar actividades en la actividad de destino y en la de origen |
| Actividades de origen ofrecidas | Hasta 200; primero las del mismo curso, después las de los cursos en que la persona está matriculada, después el resto del sitio (se examinan como mucho 1000 actividades); nunca la propia |
| Qué copia | La rúbrica entera: criterios, descripciones, pesos, niveles y puntuaciones. Nada más |
| Cuándo se rechaza | Si ya hay revisiones hechas con la rúbrica de la actividad de destino; si llega una mientras se sustituye, la copia se deshace |
| Relación posterior | Ninguna: es una copia; los cambios en una no llegan a la otra |

## Creación desde un asistente de IA (Pluginia Connect)
Topes que aplica el asistente además de las reglas del formulario. En el formulario no hay máximo para estos campos; en el asistente sí.
| Ajuste | Valores que acepta el asistente |
|---|---|
| Requisitos | Pluginia Connect 0.5.0 o posterior con la conexión de construcción de cursos activada; Peer Review Studio 1.1.0 o posterior |
| Obligatorios al crear | Modo de flujo de trabajo y rúbrica |
| Revisiones que cada alumno debe completar | 1 a 20 (fábrica 2) |
| Objetivo de revisiones recibidas por entrega | 1 a 20 (fábrica 2) |
| Recordar a revisores inactivos tras (días) | 0 a 365 (fábrica 2; 0 = apagado) |
| Reasignar revisiones no completadas tras (días) | 0 a 365 (fábrica 4; 0 = apagado) |
| Calificación máxima de la entrega | 0 a 1000 (fábrica 100) |
| Calificación máxima de revisión | 0 a 1000 (fábrica 0) |
| Calificación para aprobar | 0 a 2000 y nunca mayor que la suma de las dos máximas |
| Peso de la nota de la IA (%) | 0 a 100 (fábrica 30) |
| Prompts del docente para la IA | Hasta 8000 caracteres de texto plano cada uno; vacío = texto de fábrica |
| Fechas | Con zona horaria, entre los años 2000 y 2100; vacía = sin fecha |
| Rúbrica | 1 a 5 criterios; 2 a 4 niveles por criterio; nombres de criterio y de nivel de 1 a 255 caracteres; descripción hasta 2000; peso 0,1 a 100 (fábrica 1); puntuación de nivel 0 a 1000, al menos un nivel por encima de 0 |
| Texto | Se guarda como texto plano, igual que en el formulario |

## Validación (formulario y asistente, mismas reglas)
- Revisiones requeridas y objetivo por entrega: al menos 1.
- Días de recordatorio y de reasignación: no negativos; con los dos activos, la reasignación debe ser mayor que el recordatorio.
- Calificaciones máximas no negativas; calificación para aprobar no mayor que su suma.
- Segunda revisión por IA: rechazada si el curso tiene la IA desactivada o el sitio no tiene proveedor; peso entre 0 y 100.
- Modo Programado: exige cierre de entregas posterior a la apertura y fecha límite de revisión posterior al cierre.
- Rúbrica: al menos un criterio; cada criterio con al menos 2 niveles, sin puntuaciones negativas y con algún nivel por encima de 0; peso de al menos 0,1; con revisiones ya hechas, no se pueden quitar criterios ni niveles.

## Lo que el plugin no hace en 1.2.0
No hay entregas en grupo, autoevaluación, revisión por el docente con rúbrica, borradores de revisión, edición de una revisión enviada, anonimato del revisor frente al tutor, exportación de notas propia, ni límite de carga por revisor. No lee PDF ni imágenes para la IA. No guarda el texto enviado a la IA. No recalcula las notas de IA antiguas (solo lista las de 100 o 0 anteriores a 1.1.1). No simula el reparto real antes de abrir la actividad (la función opcional hace un cálculo de viabilidad). No reanuda una evaluación de IA abandonada por tiempo, solo al llegar una revisión nueva y con la función opcional encendida.
