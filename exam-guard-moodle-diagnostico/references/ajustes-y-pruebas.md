# Ajustes y pruebas antes de escalar

## Regla de intervención
Buscar primero la solución en la configuración. Cambiar solo el elemento que explica el síntoma y comprobar el efecto antes de tocar otro.
Hacer las pruebas en un sitio de pruebas o en un cuestionario de prueba, con cuentas de estudiante creadas para ello y preguntas inventadas. Nunca probar sobre un examen real en marcha ni con las evidencias de personas reales.
Con un examen en marcha, lo primero es que el estudiante pueda continuar: desbloquear, volver a abrir la página segura o cambiar de navegador. El análisis se hace después, con las evidencias.
No cambiar las opciones de un cuestionario mientras hay estudiantes dentro: el servidor aplica las nuevas al momento y las páginas ya abiertas siguen con las antiguas.
No proponer, para que desaparezca una queja, quitar protecciones sin decir qué se deja de vigilar, ni dar el permiso de hacer cuestionarios protegidos sin Exam Guard, ni eliminar sesiones. Si proceden, es decisión del profesorado o de la institución.
No proponer activar «Permitir la comparación de caras» como arreglo de nada: es una decisión de fondo que se toma con el delegado de protección de datos.
Recordar que lo que guarda una prueba son imágenes de quien la hace: eliminarlas al terminar o dejar que venza el plazo.

## Lista de revisión
| Capa | Revisar | Ajuste que puede hacer el cliente |
|---|---|---|
| Servidor | HTTPS, cabecera `Permissions-Policy`, cron | Lo corrige quien administra el servidor |
| Moodle | Seguridad del navegador del cuestionario, Safe Exam Browser, modo de grupos, fechas e intentos | El ajuste del cuestionario |
| Sitio | Margen sin señal, intervalos, tope de imágenes, conservación de las evidencias y de las imágenes, comparación de caras | Página de ajustes del plugin |
| Cuestionario | Opciones marcadas y número de infracciones para bloquear | Configuración del cuestionario, «Restricciones extra sobre los intentos» |
| Permisos | Quién ve, descarga, desbloquea, elimina o está exento | Dar o quitar un permiso a un rol |
| Estudiante | Navegador, permisos de cámara y pantalla, pantallas conectadas, móvil | Instrucciones previas y un ensayo |

## Pruebas controladas (una variable cada vez)

### P1. Recorrido completo
1. En un cuestionario de prueba, «Pluginia Exam Guard» en «Sí» con las opciones de fábrica. Entrar con una cuenta de estudiante de prueba en Chrome o Edge.
2. Esperado: aviso en la página del cuestionario; al intentar, «Abrir la página segura de examen»; lista de lo que se registra; «Continuar» solo tras marcar la casilla; «Antes de empezar» con «Una sola pantalla»; «Empezar el examen» abre el examen en pantalla completa con la barra «Examen protegido».
3. Enviar el intento. Esperado en el informe: una sesión «Finalizada» sin infracciones, con confianza «Alta» y «Sin indicios». La puntuación es 100 solo si no se registró nada: responder una página en menos de 2,5 segundos por pregunta, por ejemplo, ya resta puntos.

### P2. Fuera de la página segura
1. Con el examen de P1 abierto, abrir otra pestaña, ir a la página del cuestionario y pulsar el botón de Moodle para continuar el intento. No pulsar «Abrir la página segura de examen» ahí, o la primera sesión terminará.
2. Esperado: las preguntas no se muestran; aparece el aviso con «Abrir la página segura de examen». Cambiar de pestaña deja en la sesión de prueba una salida del examen: es lo previsto.

### P3. Salir del examen y avisos
1. Con «Avisar al estudiante cuando se registra algo» marcada, durante el examen cambiar a otra ventana y volver; después salir de pantalla completa con Escape (en Chrome y Edge, manteniéndola pulsada).
2. Esperado: «Esto ha quedado registrado y tu profesor lo verá.», el contador «Incidencias registradas» sube, y al salir de pantalla completa el examen se oculta hasta pulsar «Volver a pantalla completa». En las evidencias: «Salió del examen…» y «Salió de pantalla completa» como infracciones, que restan 4 y 5 puntos, más el tiempo fuera.

### P4. Segunda pantalla
1. Con «Bloquear pantallas adicionales», conectar un segundo monitor antes de empezar y después durante el examen.
2. Esperado: antes, el paso «Una sola pantalla» con «Hay más de una pantalla conectada…» y «Empezar el examen» desactivado; durante, «Segunda pantalla detectada» hasta desconectarla, y una infracción.

### P5. Bloqueo y desbloqueo
1. «Bloquear al llegar a este número de infracciones» en 2. Salir del examen dos veces.
2. Esperado: «Examen bloqueado»; en la página del cuestionario, el mensaje de bloqueo y ningún botón para intentar; en el informe, «Bloqueada» con «Desbloquear».
3. Desbloquear con una cuenta de profesor. Esperado: la sesión pasa a «Finalizada»; el estudiante abre de nuevo la página segura y continúa el mismo intento; la sesión nueva empieza con cero infracciones y anota la vuelta a un intento sin terminar.

### P6. Cerrar la página y volver
1. A mitad del examen, cerrar la pestaña. Volver al cuestionario y abrir la página segura.
2. Esperado: la primera sesión «Finalizada»; hay que aceptar y repetir las comprobaciones; las respuestas dadas siguen ahí; la segunda sesión anota «Volvió a un intento que una sesión anterior dejó sin terminar».

### P7. Cámara y pantalla
1. Marcar «Imágenes de la cámara» e «Imágenes de la pantalla». En el paso de pantalla, elegir primero una ventana y después toda la pantalla.
2. Esperado: con la ventana, «Has compartido una ventana o una pestaña…»; con la pantalla entera, el paso en verde. Durante el examen, dejar de compartir: «La cámara o la pantalla compartida se han detenido» hasta «Activar de nuevo». En las evidencias, foto de identidad y galerías.

### P8. Segunda cámara
1. Marcar «Segunda cámara con el móvil». Escanear el código con un móvil, entrar con la misma cuenta de prueba y pulsar «Iniciar la cámara».
2. Esperado: «Enviando imágenes. Deja esta página abierta.» en el móvil y el paso en verde en el ordenador. Entrar en el móvil con otra cuenta: «Este enlace de la segunda cámara no es válido…».
3. Durante el examen, cerrar la página del móvil. Esperado: pasado el tiempo de espera, el indicador «Segunda cámara» cambia y se anota la advertencia; el examen no se oculta.

### P9. Grupos y permisos
1. Cuestionario con grupos separados y dos estudiantes de prueba en grupos distintos; un profesor sin permiso de edición solo en uno.
2. Esperado: ese profesor ve en el informe y en el panel solo al estudiante de su grupo; ve «Desbloquear» en sesiones bloqueadas, pero no «Eliminar» ni la descarga.

### P10. Navegador no válido
1. Con las opciones de fábrica, abrir la página segura en el navegador que se quiere comprobar.
2. Esperado: si no puede cumplir alguna opción, «Tu navegador no permite hacer este examen…». Desmarcar en el cuestionario de prueba la opción sospechosa y repetir, para saber cuál es.

### P11. Duración y tope de imágenes
1. Calcular con la referencia de límites cuántas imágenes caben en la duración prevista. Con límite de tiempo en el cuestionario el intervalo se reparte solo, también para lo que se guarda de la segunda cámara; sin límite de tiempo, las imágenes se acaban al llegar al tope.
2. Si no caben o quedan demasiado espaciadas, subir «Imágenes de cada tipo en una sesión» o los intervalos y repetir un ensayo corto. Esperado: la frase del resumen con el número de imágenes crece al ritmo calculado, y el indicador «Segunda cámara» sigue activo aunque no se guarde cada imagen que envía el móvil.

### P12. Trampa para asistentes de IA (opcional)
1. Con «Trampa para asistentes de IA» y una pregunta de ensayo, hacer un intento normal y enviarlo.
2. Esperado: ninguna infracción por la trampa y el enunciado se ve igual. No hace falta provocar un positivo para comprobar que la opción no molesta; si se quiere, hacerlo con una cuenta de prueba y sin sacar conclusiones sobre un asistente concreto.

### P13. Conservación
1. Solo en un sitio de pruebas: con una sesión de prueba con imágenes que empezó hace más de un día, poner «Días de conservación de las imágenes» en 1 y ejecutar la tarea programada.
2. Esperado: la sesión sigue en el informe con la misma puntuación; en sus evidencias ya no hay galerías ni «Identidad», «Imágenes guardadas» da ceros y aparece «Imágenes ya eliminadas por haber terminado su plazo de conservación: N.». En una sesión más reciente, «Las imágenes se eliminarán automáticamente el (fecha).».
3. Con sesiones de prueba antiguas, bajar «Días de conservación de las evidencias» y ejecutar la tarea. Esperado: desaparecen del informe las sesiones terminadas que empezaron antes del plazo.
4. No hacer esta prueba en producción: acortar un plazo alcanza a las sesiones reales y lo eliminado no se recupera.

## Cuándo preparar una solicitud para el mantenedor
Cuando, con la configuración revisada y las pruebas hechas, el comportamiento no coincide con lo documentado, o se necesita algo que la versión no tiene.
Incluir: versión del plugin y de Moodle, navegador y sistema, opciones del cuestionario, síntoma con el texto exacto del mensaje, comportamiento esperado según la referencia, ajustes probados y su resultado, textos de la cronología sin datos personales y criterio de aceptación. Nunca imágenes de estudiantes.
Peticiones que son decisiones de producto, no errores: anotar cuando una comprobación no está disponible en el navegador, admitir navegadores que no saben cuántas pantallas hay sin desactivar la opción para todos, avisar al profesorado de un bloqueo, pausar el tiempo durante un bloqueo, grabar vídeo o sonido.
