# Ajustes y pruebas antes de escalar

## Regla de intervención
Buscar primero la solución en la configuración. Cambiar solo el elemento que explica el síntoma y comprobar el efecto antes de tocar otro.
Hacer las pruebas en un sitio de pruebas o en un cuestionario de prueba, con cuentas de estudiante creadas para ello y preguntas inventadas. Nunca probar sobre un examen real en marcha ni con las evidencias de personas reales.
Con un examen en marcha, lo primero es que el estudiante pueda continuar: desbloquear, volver a abrir la página segura o cambiar de navegador. El análisis se hace después, con las evidencias.
No cambiar las opciones de un cuestionario mientras hay estudiantes dentro: el servidor aplica las nuevas al momento y las páginas ya abiertas siguen con las antiguas.
No proponer, para que desaparezca una queja, quitar protecciones sin decir qué se deja de vigilar, ni dar el permiso de hacer cuestionarios protegidos sin Exam Guard, ni eliminar sesiones. Si proceden, es decisión del profesorado o de la institución.
No proponer activar «Permitir la comparación de caras» ni «Permitir la revisión con IA» como arreglo de nada: son decisiones de fondo que se toman con el delegado de protección de datos. La segunda envía eventos e imágenes de personas a un servicio externo.
No proponer la revisión con IA como sustituto de mirar las evidencias: da una opinión y puede equivocarse.
Recordar que lo que guarda una prueba son imágenes de quien la hace: eliminarlas al terminar o dejar que venza el plazo.

## Lista de revisión
| Capa | Revisar | Ajuste que puede hacer el cliente |
|---|---|---|
| Servidor | HTTPS, cabecera `Permissions-Policy` (ahora también con `microphone`), cron y tareas en segundo plano, salida del servidor hacia el servicio de IA si se usa | Lo corrige quien administra el servidor |
| Moodle | Seguridad del navegador del cuestionario, Safe Exam Browser, modo de grupos, fechas e intentos | El ajuste del cuestionario |
| Sitio | Margen sin señal, intervalos, tope de imágenes, conservación de las evidencias y de las imágenes, comparación de caras, revisión con IA (permitida, servicio, clave, modelo, imágenes por sesión, tope diario) | Página de ajustes del plugin |
| Cuestionario | Opciones marcadas (las de cabeza, móvil y cara necesitan «Imágenes de la cámara»), avisos al estudiante, número de infracciones para bloquear y modo de «Revisión con IA» | Configuración del cuestionario, «Restricciones extra sobre los intentos» |
| Permisos | Quién ve, descarga, desbloquea, elimina, envía a la revisión con IA o está exento | Dar o quitar un permiso a un rol |
| Estudiante | Navegador y aceleración gráfica, permisos de cámara, micrófono y pantalla, pantallas conectadas, móvil, lugar del examen (luz, silencio, mesa despejada) | Instrucciones previas y un ensayo |

## Pruebas controladas (una variable cada vez)

### P1. Recorrido completo
1. En un cuestionario de prueba, «Pluginia Exam Guard» en «Sí» con las opciones de fábrica. Entrar con una cuenta de estudiante de prueba en Chrome o Edge.
2. Esperado: aviso en la página del cuestionario; al intentar, «Abrir la página segura de examen»; las reglas del examen con dibujos («Qué usa este examen», «Qué debes hacer», «Qué no debes hacer», «Qué ocurre si se incumple una regla») y el desplegable «Leer todas las condiciones» con el texto completo; «Continuar» solo tras marcar la casilla; «Antes de empezar» con «Una sola pantalla»; «Empezar el examen» abre el examen en pantalla completa con la barra «Examen protegido».
3. Enviar el intento. Esperado en el informe: una sesión «Finalizada» sin infracciones, con confianza «Alta» y «Sin indicios». La puntuación es 100 solo si no se registró nada: responder una página en menos de 2,5 segundos por pregunta, por ejemplo, ya resta puntos.

### P2. Fuera de la página segura
1. Con el examen de P1 abierto, abrir otra pestaña, ir a la página del cuestionario y pulsar el botón de Moodle para continuar el intento. No pulsar «Abrir la página segura de examen» ahí, o la primera sesión terminará.
2. Esperado: las preguntas no se muestran; aparece el aviso con «Abrir la página segura de examen». Cambiar de pestaña deja en la sesión de prueba una salida del examen: es lo previsto.

### P3. Salir del examen y avisos
1. Con «Avisar al estudiante cuando se registra algo» marcada, durante el examen cambiar a otra ventana y volver; después salir de pantalla completa con Escape (en Chrome y Edge, manteniéndola pulsada).
2. Esperado: un aviso sobre el examen («Has salido de la ventana del examen. Quédate en el examen.», «Has salido de la pantalla completa. Vuelve a ella para continuar.») con la línea «Esto ha quedado registrado y tu profesor lo verá.», el contador «Infracciones:» aparece y sube, y al salir de pantalla completa el examen se oculta hasta pulsar «Volver a pantalla completa». En las evidencias: «Salió del examen…» y «Salió de pantalla completa» como infracciones, que restan 4 y 5 puntos, más el tiempo fuera.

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
2. Esperado: con la ventana, «Has compartido una ventana o una pestaña…»; con la pantalla entera, el paso en verde. Durante el examen, dejar de compartir: «La cámara, el micrófono o la pantalla compartida se han detenido» hasta «Activar de nuevo». En las evidencias, foto de identidad y galerías.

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

### P14. Vigilancia en vivo: piloto antes de un examen real
Ninguno de sus umbrales está validado con estudiantes reales, así que esta prueba no es opcional si se van a usar.
1. En un cuestionario de prueba con «Imágenes de la cámara», marcar una sola de las opciones nuevas cada vez, con «Avisar al estudiante cuando se registra algo» marcada.
2. Cabeza: mirar a un lado un momento y volver; después hacerlo varias veces seguidas. Esperado: nada la primera vez salvo, quizá, el aviso «Estás apartando la mirada…»; a la cuarta vez en cinco minutos, o tras unos 20 segundos seguidos, el aviso de registro y la advertencia con su imagen. Mirar al teclado no debe producir nada.
3. Móvil: enseñar un móvil a la cámara y mantenerlo. Esperado: aviso «Parece que hay un móvil a la vista. Guárdalo.» y, si sigue a la vista, la advertencia «En la imagen hay algo que parece un móvil». Probar también objetos parecidos que vaya a haber en la mesa.
4. Voz (con «Escuchar si hay voces»): paso «Micrófono» antes de empezar; durante el examen, hablar 5 segundos y callar; después hablar más de 10. Esperado: aviso a los 4 segundos; registro a los 10. Teclear sin hablar no debe producir nada.
5. Repetir lo registrado enseguida. Esperado: no se registra otra vez hasta pasados 2 minutos. Vale también para «ninguna cara» y «más de una cara».
6. Leer cada advertencia con su imagen en las evidencias y comprobar que el examen no se ocultó y que el contador «Infracciones:» no apareció ni subió por ellas, aunque el aviso dijera que quedaba registrado.
7. Repetir con varios equipos y personas (distinta luz, gafas, cámaras a un lado) antes de fiarse. Anotar cuántas falsas alarmas hubo. En un equipo sin aceleración gráfica, salir de la imagen y medir cuánto tarda en avisar y en registrar: será bastante más que 20 segundos.
El mantenedor ha probado los avisos y registros de «ninguna cara», de la vuelta de la cara y de «voz» con una cámara y un micrófono simulados, en un navegador sin aceleración gráfica. No ha probado la dirección de la cabeza con una persona real ni la búsqueda de móvil en vivo sobre una tarjeta gráfica real: este piloto es la primera prueba real de ambas.

### P15. Búsqueda de móvil en los equipos del examen
1. Con «Buscar un móvil u otra persona», abrir el examen de prueba en los equipos y navegadores que se van a usar.
2. Esperado: el paso de la cámara tarda algo más la primera vez (descarga de unos 9 MB). En las evidencias, con «Mostrar también los eventos informativos», no debe aparecer «La búsqueda de móvil o de otra persona no pudo funcionar en este equipo». Si aparece, ese equipo no tendrá esa vigilancia.

### P16. Revisión con IA (solo si el sitio decide usarla)
1. Después de aprobarlo con protección de datos: en un sitio de pruebas, permitirla y dar los datos del servicio. Esperado: aparece «Revisión con IA» en el formulario del cuestionario.
2. Elegir «A petición, las sesiones que yo elija». Hacer un intento de prueba con alguna incidencia y enviarlo.
3. En el informe, marcar la sesión y «Revisar con IA las sesiones elegidas»; leer la página de confirmación y «Enviar al servicio de IA». Esperado: «Sesiones enviadas a la revisión con IA: 1…» y la columna «Opinión de la IA» en «En espera».
4. Ejecutar el cron. Esperado: la columna pasa a una opinión o a «Falló»; en las evidencias, el apartado «Opinión de la IA» con su advertencia, o «La revisión con IA falló: …» con el motivo.
5. Comprobar que la puntuación, la valoración de automatización, el estado y la calificación no han cambiado.
El mantenedor indica que en esta versión solo se ha ejercitado el camino de fallo (con una clave no válida, contra Claude), no una opinión completada con éxito; con ChatGPT, Gemini y DeepSeek no se ha hecho ninguna llamada real. Esta prueba es necesaria, con el servicio que se vaya a usar, antes de contar con la función.


## Cuándo preparar una solicitud para el mantenedor
Cuando, con la configuración revisada y las pruebas hechas, el comportamiento no coincide con lo documentado, o se necesita algo que la versión no tiene.
Incluir: versión del plugin y de Moodle, navegador y sistema, opciones del cuestionario, síntoma con el texto exacto del mensaje, comportamiento esperado según la referencia, ajustes probados y su resultado, textos de la cronología sin datos personales y criterio de aceptación. Nunca imágenes de estudiantes.
Peticiones que son decisiones de producto, no errores: poder ajustar los umbrales de la vigilancia en vivo, que lo que detectan la cámara y el micrófono cuente para el bloqueo, grabar vídeo o sonido, anotar cuando una comprobación distinta de la búsqueda de móvil no está disponible en el navegador, admitir navegadores que no saben cuántas pantallas hay sin desactivar la opción para todos, avisar al profesorado de un bloqueo o de una opinión de la IA, pausar el tiempo durante un bloqueo, que la opinión de la IA cambie algo por sí sola, o ver el gasto del servicio de IA dentro de Moodle.
