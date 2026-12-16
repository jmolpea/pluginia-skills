# Configuración de Pluginia Exam Guard

Los nombres son los de la pantalla en español. El manual público explica cada ajuste con ejemplos y simuladores: https://claude.ai/artifact/Mov34EiZsihohVW6RaRELf

## Dónde está cada cosa
- Ajustes para todo el sitio: Administración del sitio › Extensiones › Módulos de actividad › Cuestionario › Pluginia Exam Guard.
- Opciones de un cuestionario: configuración del cuestionario › «Restricciones extra sobre los intentos» › «Pluginia Exam Guard» en «Sí». Las demás opciones aparecen al elegir «Sí».
- Informe y panel en directo: enlaces «Informe de Exam Guard» y «Panel en directo de Exam Guard» en la página del cuestionario, visibles para quien puede ver los informes. Desde el informe se llega a las evidencias de cada sesión.
- Tarea programada: Administración del sitio › Servidor › Tareas › Tareas programadas › «Cerrar las sesiones de Exam Guard sin actividad y eliminar las evidencias antiguas».
- Permisos: Administración del sitio › Usuarios › Permisos › Definir roles, o los permisos del curso o del propio cuestionario.
- Quién vio, desbloqueó o eliminó qué: el registro de Moodle (Informes › Registros) con los eventos «Sesión protegida…», «Evidencias de la sesión protegida vistas» e «Informe de Exam Guard visto».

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

Un número fuera de su rango no se guarda: la página muestra «Escribe un número entero entre (mínimo) y (máximo).» y conserva el valor anterior. Los intervalos entre imágenes valen para las páginas que se abran después de guardarlos; una ya abierta sigue con los que cargó. El margen sin señal, el tope de imágenes y los dos plazos de conservación se aplican en el servidor desde que se guardan; los plazos, en la siguiente ejecución de la tarea programada. Acortar «Días de conservación de las imágenes» elimina también las imágenes de las sesiones anteriores que queden fuera del nuevo plazo; alargarlo no recupera ninguna.

## Opciones de cada cuestionario
| Opción | De fábrica | Qué hace y qué conviene saber |
|---|---|---|
| Pluginia Exam Guard | No | En «Sí», el cuestionario solo se puede hacer en la página segura de examen. En «No» se borran las opciones guardadas |
| Pantalla completa y bloqueo del portapapeles | Marcada | Pantalla completa obligatoria; copiar, cortar, pegar, menú contextual, impresión y teclas de las herramientas de desarrollo bloqueados y registrados. Impide también pegar dentro de las respuestas. Salir de la ventana del examen se registra con o sin esta opción |
| Bloquear pantallas adicionales | Marcada | El examen no empieza y se oculta mientras haya más de una pantalla conectada. Requiere Chrome o Edge en un ordenador: un navegador que no sabe cuántas pantallas hay queda rechazado |
| Imágenes de la cámara | Sin marcar | Foto de identidad al inicio e imágenes a intervalos. Si la cámara se detiene, el examen se oculta hasta que vuelva |
| Imágenes de la pantalla | Sin marcar | El estudiante comparte toda la pantalla; imágenes a intervalos y cuando ocurre algo. Requiere Chrome o Edge en un ordenador |
| Comprobar que hay una sola cara | Sin marcar | El navegador del estudiante cuenta las caras y marca las imágenes sin cara o con más de una. Solo con las imágenes de la cámara |
| Comparar la cara con la foto de identidad | Sin marcar | Solo aparece si el sitio permite la comparación. Datos biométricos: usarla solo si la organización lo ha aprobado. Solo con las imágenes de la cámara |
| Segunda cámara con el móvil | Sin marcar | El estudiante escanea un código con su móvil, que envía imágenes de la mesa. Única opción que cubre un segundo dispositivo o una persona al lado |
| Trampa para asistentes de IA | Sin marcar | Instrucción invisible con una palabra inventada en cada pregunta. Útil en preguntas de ensayo o de respuesta corta |
| Marca de agua con el nombre del estudiante | Sin marcar | Nombre y fecha en texto muy tenue sobre el examen, para que una foto o captura muestre de quién es |
| Avisar al estudiante cuando se registra algo | Marcada | Aviso breve y contador en cada incidencia. Desmarcar para una supervisión silenciosa |
| Bloquear al llegar a este número de infracciones | 0 | De 0 a 9.999; con 0 no se bloquea nunca. El tiempo del cuestionario sigue corriendo durante el bloqueo |

Si se cambian las opciones con un examen en marcha, el servidor aplica las nuevas al momento (número de infracciones para bloquear, tipos de imagen que acepta), pero las páginas seguras ya abiertas siguen con las opciones con las que se cargaron. Conviene no tocarlas durante un examen.

## Permisos
| Permiso (nombre en pantalla) | Para qué | De fábrica |
|---|---|---|
| Ver los informes y las evidencias de Exam Guard | Informe, evidencias, imágenes y panel en directo | Profesor, Profesor sin permiso de edición, Gestor |
| Descargar el informe de Exam Guard | Botones de descarga del informe | Profesor, Gestor |
| Desbloquear sesiones de Exam Guard | «Desbloquear» una sesión bloqueada | Profesor, Profesor sin permiso de edición, Gestor |
| Eliminar sesiones de Exam Guard y sus evidencias | «Eliminar» una sesión con sus eventos e imágenes | Profesor, Gestor |
| Hacer cuestionarios protegidos sin Exam Guard | Hacer el cuestionario como uno normal (por ejemplo, una adaptación acordada) | Ningún rol |
Con grupos separados en el cuestionario, quien no puede acceder a todos los grupos solo ve y gestiona las sesiones de los miembros de sus grupos.
Para eximir a un estudiante concreto: un rol con el último permiso, asignado a esa persona en ese cuestionario. Queda sin supervisión ni evidencias; es una decisión de la institución.

## Ajustes de Moodle y del servidor de los que depende
- HTTPS en todo el sitio.
- Si el servidor envía la cabecera `Permissions-Policy`, que permita `camera`, `display-capture`, `fullscreen` y `window-management` para el propio sitio.
- Cron en marcha.
- En el cuestionario, no usar a la vez la seguridad del navegador con ventana emergente a pantalla completa ni Safe Exam Browser.
- El modo de grupos del cuestionario decide qué sesiones ve cada profesor.

## Configuraciones de partida
- Prueba de concepto o examen de poco riesgo: «Sí» con las opciones de fábrica (pantalla completa, una sola pantalla, avisos). No guarda imágenes.
- Examen con evidencias: añadir «Imágenes de la cámara» e «Imágenes de la pantalla», y un número de infracciones para bloquear que deje margen a despistes (por ejemplo, entre 5 y 10) con profesorado disponible para desbloquear durante el examen.
- Examen de alto riesgo: añadir «Segunda cámara con el móvil», «Comprobar que hay una sola cara» y «Marca de agua con el nombre del estudiante». Poner límite de tiempo al cuestionario para que las imágenes se repartan hasta el final; sin límite de tiempo, revisar «Imágenes de cada tipo en una sesión» frente a la duración prevista.
- Preguntas de ensayo o respuesta corta: «Trampa para asistentes de IA».
- Estudiantes con navegadores variados: decidir antes si se exige Chrome o Edge o si se desmarca «Bloquear pantallas adicionales» y no se usan «Imágenes de la pantalla»; decirlo en las instrucciones del examen.
- Adaptaciones (lectores de pantalla, dictado, necesidad de pegar texto): valorar desmarcar «Pantalla completa y bloqueo del portapapeles» en una copia del cuestionario para esas personas, o eximirlas con el permiso correspondiente.
- Con imágenes: acordar con el profesorado que las revise dentro de «Días de conservación de las imágenes» (7 de fábrica), o fijar antes del examen un plazo que cubra la revisión y las reclamaciones. Subirlo después no recupera lo eliminado.
- Siempre: un ensayo con un cuestionario de prueba antes del examen real, con los mismos equipos y navegadores, e informar a los estudiantes de lo que se registra.
- Sin tratamiento de datos biométricos: no activar «Permitir la comparación de caras». Es como viene de fábrica.
Estas configuraciones son un punto de partida razonado a partir de cómo funciona cada opción; el plugin no recomienda combinaciones ni números concretos.
