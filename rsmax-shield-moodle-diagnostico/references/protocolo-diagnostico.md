# Protocolo de casos

## Ficha mínima
Pedir según la consulta, nunca todo de golpe:
- Versión de Moodle y del plugin (Administración del sitio › Extensiones › Vista general de extensiones).
- Estado del cron: última ejecución de «Recalcular usuarios pendientes y recientes» (Administración del sitio › Servidor › Tareas › Tareas programadas) y, si falla, su salida.
- Si «Activar RSMAX Shield» está marcado y cuál es el nivel de autonomía.
- Para una cuenta concreta: captura de la ficha del caso con los datos personales tapados (evidencias con sus puntos, comprobaciones de la cuenta, lo que ha publicado, acciones). Si no hay caso, qué hizo la cuenta y cuándo, sin identificarla.
- Para alertas: captura de la alerta en el panel (tipo, gravedad, hora) y el estado de la comprobación de seguridad «dirección del visitante».
- Para avisos: destinatarios configurados y preferencias de mensajería de la persona afectada.
- Para comprobaciones de cuentas nuevas: qué muestra «Comprobaciones de la cuenta» en la ficha y cómo se creó la cuenta (formulario, OAuth 2, por el personal).
- Para la purga: el mensaje literal y lo que muestra la fila de la purga en la ficha.
- Para métricas: número de casos etiquetados y si se han pedido muestras de auditoría.
No pedir nombres, correos, nombres de usuario, direcciones IP, secretos ni copias de contenido eliminado.

## Árbol síntoma → causas → comprobación

### El panel está vacío y no hay casos
Causas: cron parado; plugin desactivado; todavía no ha pasado tiempo; todas las cuentas tienen un rol excluido o las crea el personal; ninguna cuenta llega al umbral.
Comprobar: última ejecución de la tarea de recálculo; interruptor general; roles excluidos; umbral de revisión.
Acción: arreglar el cron; esperar unas horas; para el histórico anterior a la instalación, pedir a quien administra el servidor la carga de histórico por consola.

### Una cuenta legítima está en la cola
Recorrer las evidencias una a una con la tabla de reglas.
- Enlaces a recursos de la institución: faltan «Dominios de confianza».
- «Muchas cuentas desde una dirección»: aula o red compartida sin declarar en las IP de confianza, o proxy sin configurar.
- «Correo desechable» con un proveedor legítimo: añadirlo a «Dominios que no son desechables».
- «Comparte dirección o dominio de correo con spam confirmado» con el dominio de la institución: añadirlo a «Dominios de correo compartidos por mucha gente».
- «Escritura que el sitio no usa»: el sitio no tiene instalado el idioma de esa persona.
Acción: etiquetarla como legítima (alimenta las métricas), corregir la lista que corresponda y, solo si el patrón se repite, revisar el peso de la regla en Métricas del detector.

### Spam que no entra en la cola
Causas: la cuenta se comporta como un estudiante y publica un único enlace (límite conocido de las reglas; es el trabajo de la IA); señales de IP silenciadas; la cuenta tiene un rol excluido; la creó el personal (señal de confianza); umbral de revisión alto.
Comprobar: qué reglas se cumplirían con la tabla; estado de las señales de IP; roles de la cuenta.
Acción: bajar el umbral con el gráfico de métricas delante; valorar la IA con protección de datos; pedir muestras de auditoría para medir lo que se escapa.

### Ninguna cuenta suma puntos por la dirección IP
Causa: señales de IP silenciadas porque Moodle ve la dirección de un proxy o casi todos entran por la misma red; o ajuste en «Siempre desactivadas».
Comprobar: comprobación de seguridad «dirección del visitante»; ajuste «Señales basadas en la dirección IP».
Acción: configurar el proxy inverso en Moodle. No forzar «Siempre activadas» sin eso.

### Alertas de rociado o de bloqueo que resultan ser un aula
Causa: mucha gente legítima tras una misma dirección.
Acción: añadir esa dirección o rango a «Direcciones IP de confianza». Recordar que vale desde que se guarda: las alertas ya registradas no desaparecen.

### No sé a qué cuentas se refiere una alerta, o qué hacer con ella
Acción: en el panel, «Cuentas y qué hacer» abre la ficha de la alerta (hace falta el permiso de revisar la cola). Lista las cuentas y da los pasos con sus enlaces.
En un rociado, mirar primero las cuentas marcadas en rojo (la dirección entró en ellas): forzar el cambio de contraseña o suspender desde la edición de la cuenta en Moodle, y después localizar la dirección en el registro del día para bloquearla.

### La ficha de una alerta no lista cuentas, o faltan botones
Causas de la lista vacía: los nombres probados no existen en el sitio; los registros de acceso de esa alerta ya pasaron su plazo de conservación; es una alerta de actividad inusual que no es de altas (son cifras del sitio).
Causas de que falten botones: cada uno necesita su permiso de Moodle (ver registros, editar usuarios); las cuentas de administradores del sitio no llevan el botón de editar.
Si falta el enlace «Cuentas y qué hacer»: la persona ve el panel pero no tiene el permiso de revisar la cola.

### Una alerta dice «Vista» sin decir por quién, o no consta quien dice haberla marcado
Sin nombre: la cuenta de quien la marcó se borró o esa persona pidió el borrado de sus datos; la alerta sigue vista. Al actualizar a la versión interna 2026122600 también se quita el nombre de las cuentas que ya estaban borradas.
Consta otra persona: desde la 2026122600 vale la primera que la marcó; una segunda pulsación desde una página abierta antes no cambia nada. En la 2026121319 la segunda persona sustituía a la primera.
Comprobar: la versión interna instalada.

### La línea base muestra un bloque de texto con llaves y comillas
Síntoma: en la página de la línea base de actividad aparece texto suelto del tipo «], "chart": { "title": "Logins"…» junto a los gráficos.
Causa: fallo conocido de la versión interna 2026121310. La página imprimía un ejemplo interno de muestra; es siempre el mismo texto y no contiene datos del sitio.
Acción: actualizar el plugin a la versión interna 2026121311 o posterior. No hay nada que corregir en los ajustes ni en los datos.

### En la pestaña Actividad, «Hora elegida» no lista cuentas
Causas: la persona ve el panel pero no tiene el permiso de revisar la cola (la página lo dice bajo las cifras); el panel dice «El detalle de esa hora ya no se conserva» porque el diario de autenticación o el registro estándar de Moodle ya no guardan esa hora; en esa hora no hay ninguna cuenta registrada (por ejemplo, intentos fallidos solo contra nombres que no existen).
Comprobar: qué mensaje enseña el panel; los permisos de la persona; el ajuste «Conservar el diario de autenticación durante» y el plazo del registro estándar de Moodle.
Acción: dar el permiso si procede. Para horas antiguas no hay nada que recuperar: queda el recuento.

### En «Hora elegida» falta «Enviar a la cola» junto a una cuenta
Causas: la cuenta ya tiene un caso abierto (enseña «Abrir el caso»); es un administrador o tiene un rol excluido del análisis; el contador elegido son los inicios fallidos, donde las cuentas listadas son las atacadas y no se envían a revisión.
Acción: ninguna; es el comportamiento previsto. Para saber de dónde vinieron los intentos fallidos, mirar la pestaña Accesos y, si hay alerta, su ficha.

### En Accesos los orígenes son códigos y no direcciones IP
Causa: es el comportamiento previsto. El plugin no guarda direcciones, solo su huella, y de ella enseña ocho caracteres. El mismo código es siempre la misma dirección.
Acción: para conocer la dirección, abrir la alerta del origen (barra roja) y seguir su primer paso, que lleva al registro estándar de Moodle. Si el origen no tiene alerta, la dirección solo puede buscarse en el registro de Moodle por fecha y hora.

### En Accesos, «De dónde vienen los inicios de sesión fallidos» sale vacío o con menos intentos que el gráfico de arriba
Causas: el gráfico de arriba usa los contadores por hora, que se conservan más tiempo; los orígenes salen del diario de autenticación (30 días de fábrica). También quedan fuera los intentos sin dirección, que se cuentan como «Sin origen conocido».
Comprobar: el aviso sobre el gráfico, que dice desde qué fecha hay orígenes; el ajuste «Conservar el diario de autenticación durante».
Acción: ninguna para el pasado. Si se quiere más historial de orígenes, ampliar ese plazo vale para lo que ocurra desde entonces.

### En Accesos el origen con más intentos fallidos es la red del propio centro, o casi todo viene de un solo origen
Causas: desde un campus, una oficina o una VPN entra mucha gente y se equivoca mucha gente; o Moodle está detrás de un proxy sin configurar y todas las visitas parecen venir de la misma dirección (entonces la página avisa de que la dirección no identifica al visitante).
Comprobar: si el origen lleva «de confianza»; si aparece el aviso; en la tabla, cuántos nombres de usuario distintos probó (pocos por origen apunta a olvidos; muchos, a un ataque); la comprobación de seguridad sobre la dirección del visitante.
Acción: añadir la red propia a «Direcciones IP de confianza» (vale para los intentos que lleguen desde entonces) o configurar el proxy en Moodle. No afirmar que es un ataque sin mirar los nombres probados y si hay alerta.

### En Accesos no se abre la alerta de una barra
Causas: la persona ve el panel pero no tiene el permiso de revisar la cola (la página lo dice al pie); en orígenes, la barra no es roja y por tanto no tiene alerta.
Acción: dar el permiso si procede.

### En «Ataques detectados» un ataque largo sale como varias barras cortas, o no sale una alerta que sí está en el Resumen
Causas: cada alerta es de un día y su barra llega hasta la última vez que la alerta empeoró; ahí solo se dibujan las pruebas masivas de contraseñas y los bloqueos de cuentas protegidas, no la actividad inusual ni los accesos desde un sistema o un país nuevo.
Acción: ninguna; es el comportamiento previsto.

### No se puede elegir una hora del gráfico de Actividad
Causa: la hora todavía no se ha contado (tramo en blanco al final de la línea), o se usa el teclado, que recorre las horas por encima del nivel de alerta cuando las hay.
Acción: esperar a que la tarea que cuenta la actividad se ejecute, o pulsar el punto con el ratón.

### Un gráfico del panel no carga o se queda en «Cargando las cifras»
Causas: tras actualizar, el navegador o Moodle sirven todavía los archivos de la versión anterior; la sesión ha caducado; un error del servidor al pedir las cifras.
Comprobar: si «Reintentar» lo resuelve; si pasa en otro navegador; si el resto de la página (cifras y alertas) sí aparece.
Acción: purgar las cachés de Moodle y recargar. Si persiste, pedir el mensaje exacto y la versión interna.

### Un gráfico del panel dice «Todavía no se ha contado actividad» o su línea se corta antes de la hora actual
Causa: la tarea programada que cuenta la actividad por horas no se ha ejecutado, o lleva un rato sin hacerlo (el aviso sobre el gráfico dice cuánto). Las horas sin contar se dejan en blanco: no significa que no haya habido actividad.
Comprobar: en Tareas programadas, cuándo se ejecutó por última vez la tarea que agrega la actividad por horas; que el cron de Moodle funciona.
Acción: arreglar el cron. Los contadores se rellenan solos en las siguientes ejecuciones.

### Un gráfico del panel no tiene franja gris
Causa: todavía no hay historial suficiente para saber qué es lo habitual; con los valores de fábrica hacen falta unas cuatro semanas. El aviso sobre el gráfico lo dice.
Acción: ninguna; esperar. Mientras tanto no hay alertas de actividad inusual para ese contador.

### Los gráficos se ven sin colores ni formato tras actualizar
Causa: la hoja de estilos del plugin es nueva desde la versión interna 2026121310 y Moodle sirve la anterior desde su caché.
Acción: purgar las cachés de Moodle.

### Sigue habiendo alertas de un rango añadido a las IP de confianza
Causas: el cambio no afecta a lo ya registrado; rango mal escrito; el tráfico sale por otra dirección.
Comprobar: el rango con el probador del manual; la hora de las alertas frente a la del cambio.

### No se ven los ajustes de la IA, el servidor o el límite de Stop Forum Spam, o «Secreto del webhook»
Previsto desde la versión interna 2026122601: se muestran cuando «Clasificar publicaciones con IA» o «Consultar Stop Forum Spam sobre las cuentas nuevas» están marcados, o cuando «Dirección del webhook» tiene algo escrito (el secreto aparece al salir del campo).
No se ha perdido nada: un ajuste oculto conserva su valor y se guarda como estaba. Los dos ajustes de la cuarentena se ven siempre.
Comprobar: marcar el interruptor sin guardar y mirar si aparecen. Si no aparecen ni así, purgar las cachés de Moodle y recargar.

### No llegan avisos
Causas: nivel de autonomía 0; destinatarios en «Nadie» o sin esa persona; la persona desactivó el aviso en sus preferencias de mensajería; la persona no tiene permiso para revisar la cola; cron parado; el correo saliente del sitio falla (el plugin entrega a la mensajería de Moodle).
Comprobar: nivel, destinatarios, preferencias, tarea de avisos. Desde la 1.0.1-beta, mirar la comprobación de seguridad «RSMAX Shield: quién recibe los avisos»: si ninguna persona elegida puede recibirlos, los avisos se dan por enviados y no llegan a nadie (no se reenvían a otra persona).

### Stop Forum Spam siempre dice «sin dato»
Causas: el servidor no puede conectar con internet o con el servicio; el servicio tarda más de 3 segundos; se alcanzó el tope de consultas en 24 horas; la cuenta la creó el personal (no se comprueba); la cuenta se registró con el formulario y aún no ha iniciado sesión (Moodle no conoce su dirección y la consulta se completa después).
Comprobar: cómo se creó la cuenta, si ha iniciado sesión, salida de la tarea de revisión.
Nota: «sin dato» no suma puntos ni impide el alta; es el comportamiento previsto ante un fallo de red.

### La comprobación del dominio del correo dice «sin dato»
Causa: el servidor no puede resolver nombres de internet.

### La IA no clasifica nada
Causas: no hay proveedor con «Generar texto»; ajuste desactivado; límite diario 0 o agotado; ninguna cuenta es nueva ni llega a la puntuación mínima; textos de menos de 20 caracteres; mensajes privados (no se envían salvo ajuste).
Nota: muchos «no concluyente» no son un fallo: es lo que se registra cuando la respuesta no tiene el formato pedido o contradice lo que el plugin ve en el texto.

### La cuarentena no hace nada
Causas: ajuste desactivado; nivel de autonomía 0 (queda solo propuesta); la cuenta tiene más días de los indicados; no llega a la puntuación; la cuenta no ha escrito en el blog ni ha abierto debates. En los foros, además: el ajuste de debates es otro y está apagado; las publicaciones programadas del foro están desactivadas en el sitio; lo que la cuenta escribió son respuestas dentro de debates ajenos; el foro es de debate único.
Una entrada o un debate de spam visibles unos minutos es lo esperado: actúa en el cron.

### «Ocultar lo que ha publicado» no ocultó los debates
Causa: los mensajes programados del foro están desactivados en el sitio. La acción lo dice.
Las respuestas dentro de debates ajenos nunca se ocultan: la ficha las lista para borrarlas a mano.

### «Guardar etiqueta» no hace nada, o el navegador señala «Decisión»
Previsto desde la versión interna 2026122601: el desplegable empieza en «Elija un motivo» y hay que elegir uno. Para resolver el caso sin decidir está «Cerrar sin etiqueta», más abajo.

### Se escribió una nota, se pulsó «Cerrar sin etiqueta» y la nota no está
Previsto en todas las versiones: cerrar sin etiqueta no guarda ni el motivo ni la nota, y rechaza las acciones que esperaban una decisión. Desde la 2026122601 la página lo dice junto al botón. Para dejar la nota hay que volver a abrir el caso, elegir un motivo y pulsar «Guardar etiqueta».

### «Este caso ya está resuelto, así que no se ha cambiado nada…»
Desde la versión interna 2026122600: otra persona resolvió el caso mientras la ficha estaba abierta, o el botón se pulsó dos veces. No se ha cambiado nada; la ficha enseña lo decidido. Para etiquetarlo de otra forma, «Volver a abrir el caso» primero.
En la 2026121319 no existía este aviso: un caso etiquetado como spam podía quedar como «Cerrado sin etiqueta» si llegaba después un cierre desde otra página. Si se ve un caso así, reabrirlo y etiquetarlo de nuevo.

### No aparece «Eliminar todo el contenido»
Causas: el caso no está confirmado como spam; la persona no es administradora del sitio ni tiene el permiso de eliminar.

### La purga dice que no se pudo escribir y comprobar la copia
Causa: el servidor no pudo guardar el ZIP (espacio, permisos del directorio de datos) o la copia no coincidía al releerla. No se ha eliminado nada.
Acción: corregir la causa y repetir.

### La purga dice que hay otra en marcha, o la ficha dice que se interrumpió
Otra en marcha: solo se ejecuta una purga por cuenta a la vez; esperar y abrir el caso de nuevo.
Interrumpida: la copia quedó guardada antes de eliminar nada y su enlace sigue en la ficha; repetir la purga elimina lo que falte.

### Tras la purga quedan mensajes de la cuenta
Previsto: no se eliminan los debates y respuestas a los que contestaron otras personas; se listan con enlace para decidir a mano. Tampoco los mensajes que la cuenta recibió. Con más de 2.000 elementos de un tipo hay que repetir.

### La fecha hasta la que se conserva la copia de una purga ha cambiado, o la copia se eliminó antes de lo que decía la ficha
La limpieza diaria cuenta el plazo de «Conservar las copias del contenido eliminado durante» vigente ese día, desde que se guardó la copia; si la cuenta se borró del sitio, 30 días como mucho. Acortar el plazo elimina en la siguiente limpieza las copias que ya lo superan.
Desde la versión interna 2026122600 la ficha enseña esa misma fecha y cambia con el ajuste. En la 2026121319 enseñaba la fecha anotada el día de la purga, que podía ser posterior a la eliminación real.
Comprobar: el valor actual del ajuste, si se cambió después de la purga y si la cuenta sigue existiendo. Una copia ya eliminada no se puede recuperar.

### No hay alertas de actividad inusual
Causas: falta historial (cuatro semanas con los valores de fábrica); ajuste desactivado; horas con menos de 10 eventos; el pico no supera 3 desviaciones.

### Métricas con pocas etiquetas o recall «demasiado bueno»
Causas: menos de 50 casos etiquetados (las curvas salen en gris); solo se etiqueta lo que el detector señala.
Acción: etiquetar más y pedir muestras de auditoría.

### El gráfico semanal de métricas no coincide con las cifras de arriba, o cambia entero
Causas: son dos lecturas distintas. Las cifras, la matriz y las curvas vuelven a puntuar cada caso con las reglas de ahora; el gráfico semanal usa la puntuación que tenía cada caso al etiquetarlo. Si se cambiaron pesos, difieren. Al mover el umbral de revisión cambia toda la serie semanal, también las semanas pasadas, porque siempre compara con el umbral en uso ahora.
Acción: explicar la diferencia; para valorar un cambio de pesos, mirar la matriz y las curvas; para ver la tendencia, el gráfico semanal sin tocar el umbral entre una lectura y otra.

### Semanas sin punto o con una barra muy alta en el gráfico semanal
Causas: semana sin casos etiquetados, sin ninguna cuenta etiquetada señalada (no hay precisión) o sin spam etiquetado (no hay recall); pocos casos en la semana (barra alta: la cifra dice poco).
Acción: mirar en la tabla del gráfico cuántos casos hubo cada semana; no concluir que el detector empeora por una semana con pocos casos.

### La curva ROC o la curva principal dicen que no se pueden dibujar
Causas: solo hay etiquetas de una clase (la ROC necesita spam y legítimas; la principal, al menos una cuenta etiquetada como spam).
Acción: pedir una muestra de auditoría y etiquetarla.

### Grupos de cuentas no enseña el diagrama
Causas: no se ha agrupado nunca; se purgaron las cachés del sitio después del último análisis (el resultado es temporal); hay menos de 20 cuentas recientes; el cálculo en segundo plano todavía no se ha ejecutado (depende del cron).
Acción: pulsar «Agrupar ahora las cuentas recientes» y recargar pasado un momento; comprobar que el cron funciona. El gráfico de cuentas por puntuación sale aunque no haya grupos.

### En Grupos de cuentas faltan el lazo, la ficha de cuenta o «Guardar umbral»
Causas: el lazo, el envío a la cola y la ficha piden el permiso de revisar la cola; guardar el umbral, el de configurar. Con solo el permiso de ver el panel se ven los gráficos y se puede mover la línea sin guardar. En pantalla táctil el lazo empieza apagado.
Comprobar: qué permisos tiene la persona en el contexto del sistema.

### Al elegir un punto: «Las cuentas se han vuelto a agrupar…»
Causas: alguien repitió el análisis con la página abierta; los puntos dibujados ya no corresponden a las cuentas actuales. No se abrió ningún caso.
Acción: recargar la página.

### Se guardó otro umbral y la cola no cambia
Causas: es lo previsto. Tras guardar, las cuentas se vuelven a puntuar por tandas en las siguientes ejecuciones de la tarea programada, y la cola cambia a medida que se puntúan.
Comprobar: última ejecución de la tarea de recálculo; el registro de cambios de configuración del sitio dice quién cambió el umbral y cuándo.

### «Cuentas por puntuación» no cuadra con el diagrama o con la cola
Causas: el gráfico cuenta todas las cuentas con puntuación y el diagrama solo las recientes; las cuentas con puntuación 0 no se dibujan; la cola solo tiene las cuentas que ya se han vuelto a puntuar y cuyo caso sigue abierto.
Acción: mirar la línea bajo el título y «Ver como tabla»; no tratar la diferencia como un error.

### Resumen, Rendimiento del detector o Cuentas tardan unos segundos al abrirlos
Causas: se cambió una regla, se cargó o retiró un modelo entrenado o se purgaron las cachés, y hay miles de casos etiquetados: la primera visita vuelve a puntuarlos todos (unos 3 s con 10.000).
Acción: volver a abrir la página; si sigue tardando en cada visita, anotar cuántos casos etiquetados hay y si la caché de aplicación del sitio funciona.

### La pestaña Accesos tarda varios segundos a 30 o 90 días
Causas: una versión anterior a la 1.0.0-beta con MariaDB o MySQL y un diario de accesos grande (la consulta recorría todos los inicios de sesión del periodo); desde la 1.0.0-beta la actualización añade lo que lo evita.
Acción: comprobar la versión instalada y que la actualización terminó; si ya es la 1.0.0-beta, anotar el motor de base de datos y cuántos inicios de sesión al día tiene el sitio.

### El modelo entrenado no se puede cargar o no suma
Causas: el archivo no cumple el formato cerrado (se rechaza entero); no se pulsó «Usar este modelo»; el peso de la regla está a 0; la cuenta cae en un grupo con menos de 5 casos o menos del 70 % de spam.
Comprobar: que la huella que muestra la página es la que imprimió el entrenamiento.

### Una alerta que se marcó como vista vuelve a salir como nueva
Causas: desde la 1.0.1-beta, su gravedad subió después de marcarla; no es un fallo.
Comprobar: la ficha de la alerta dice cuándo se había visto y con qué gravedad. Quién la había visto está en el registro de Moodle y se exporta con los datos de ese revisor.
Acción: revisarla de nuevo y volver a marcarla. Si solo empeoran las cifras con la misma gravedad, sigue «Vista» y, desde la 1.1.0-beta, se puede «Marcar como vista de nuevo».

### Un caso se cerró solo, o lo que estaba en cuarentena se publicó sin que nadie lo decidiera
Causas (desde la 1.1.0-beta, solo si alguien activó el ajuste): la cuarentena se deshizo sola porque la puntuación bajó y se mantuvo baja; o el caso caducó porque no ocurrió nada en él durante el plazo fijado. La caducidad nunca publica nada ni cierra un caso con una cuarentena en vigor: si algo se publicó, fue por la puntuación o por una persona.
Comprobar: la ficha del caso lo dice bajo «Estado» y, si se publicó algo, en la fila de la acción («El sistema (bajó la puntuación)»); los ajustes «La cuarentena se deshace sola cuando baja la puntuación» y «Cerrar los casos abiertos que nadie atiende al cabo de».
Acción: si no se quiere, desactivar el ajuste o alargar el plazo. Un revisor puede abrir de nuevo el caso. No se ha hecho nada contra la cuenta.

### La cuarentena no se deshace aunque la puntuación bajó
Causas: el ajuste está desactivado (de fábrica); no ha pasado la espera (24 horas de fábrica) o la puntuación volvió a subir y la espera empezó de cero; una persona ya decidió algo en el caso (aunque ya no figure su nombre); la cuarentena la aprobó un revisor; el sistema ya deshizo una cuarentena de esa cuenta (solo lo hace una vez por cuenta, y la ficha lo dice); la cuenta no tiene puntuación vigente; la tarea de limpieza diaria no se ejecuta.
Comprobar: la ficha del caso dice desde cuándo está por debajo y a partir de cuándo se publicará; las acciones del caso; las tareas programadas.

### Los administradores reciben «RSMAX Shield necesita atención», o la comprobación «El propio plugin» avisa
Causas: una tarea programada del plugin retrasada más de 6 horas (cron parado; una tarea desactivada a propósito no cuenta); avisos sin nadie que los reciba; el proveedor de IA falla; una alerta empeoró después de marcarse como vista y nadie la ha marcado de nuevo.
Comprobar: el detalle de la comprobación en el informe de seguridad, que lista cada cosa con su cifra; las tareas programadas; los destinatarios; el proveedor de IA de Moodle.
Acción: corregir la causa. El mensaje no se repite por los mismos problemas hasta pasada una semana; para no recibirlo, desactivar el ajuste o la notificación en las preferencias.

### El panel dice que hay casos que se cerrarán sin etiqueta
Causas: alguien fijó un plazo en «Cerrar los casos abiertos que nadie atiende al cabo de» (desde la 1.1.0-beta) y hay casos a menos de 7 días de cumplirlo.
Acción: abrirlos desde la cola y decidir; cualquier decisión de una persona reinicia el plazo. Poner el ajuste a 0 lo desactiva.

## Qué no se puede confirmar desde fuera
- Que una cuenta concreta sea spam.
- Que un aviso llegó al buzón de correo de alguien.
- Que el servicio externo o el proveedor de IA estuvieran disponibles en un momento dado, salvo por lo que diga la salida de las tareas.
- La dirección IP real de un acceso: el plugin solo guarda huellas.

## Ataques, incidentes y contención (desde la 1.2.0)

### Un usuario dice que la app no le funciona
Causas: sus llamadas están rechazadas; la app está en modo emergencia; se le suspendió o se borraron sus tokens.
Comprobar: página Contención de ataques, «En vigor ahora»; su caso.
Acción: levantar la medida si es un error; si solo perdió el token, entrar de nuevo en la app.

### «Ahora mismo no se pueden crear cuentas nuevas»
Causa: altas ralentizadas por una oleada.
Acción: esperar 30 minutos, levantar la medida o subir el tope. Con el registro abierto, activar el captcha.

### Alguien recibe un error 403 en todo el sitio
Causas: su dirección está rechazada; o el 403 es del servidor o del proxy, ajenos al plugin.
Comprobar: página Contención de ataques.
Acción: levantarla. Si es una red propia u otro sistema que valida usuarios contra este Moodle, añadirla a las IP de confianza.

### La contención se ha detenido sola
Causa: tope de más de 20 cuentas en 10 minutos.
Acción: mirar las cuentas; si eran atacantes, «Dejar que la contención continúe»; si no, desactivarla y revisar los límites.

### «Simular» no enseña nada, o la contención no frena
Causas: ninguna medida marcada; no ha habido alertas de la gravedad necesaria; la cuenta es una integración, protegida o administradora; el proxy no está declarado; una persona levantó la medida hace menos de 24 horas; el archivo de configuración del sitio la desactiva.
Comprobar: lo que dice la página de contención y la gravedad de la alerta.

### El botón de rechazar un origen dice que no se puede
La vista previa da el motivo. Si es que Moodle lee la dirección de una cabecera que cualquiera puede escribir, declarar el proxy por «Cabecera secreta».

### Alertas repetidas de un sistema propio
Acción: comprobar de quién es la cuenta y declararla como integración. No subir los límites de todos.

### No sale la alerta de conexión que esquiva el proxy, o todo parece esquivarlo
Causas: proxy sin declarar; Moodle ve la dirección real y hace falta «Cabecera secreta»; rangos incompletos; el proxy no envía la cabecera.
Comprobar: comprobación «dirección del visitante».

### Llegan muchos avisos de un ataque, o no llega el de una alerta
Hay un aviso por incidente y se repite cuando empeora. Una alerta baja o media de un tipo ya avisado no genera mensaje: está en la ficha. Mirar también el tipo «Incidentes» en las preferencias de la persona.

### «Nadie está vigilando»
Causa: la tarea de vigilancia lleva más de diez minutos sin ejecutarse.
Acción: arreglar el cron; conviene que se ejecute cada minuto.

### La app no encuentra a personas
Causa: «Limitar la búsqueda de personas…» activado.
Acción: es lo previsto; dar el permiso a quien lo necesite o desactivarlo.

### Ataque en curso
Abrir el incidente; suspender las cuentas atacantes; pedir contraseña nueva a las atacadas; descargar el informe para el proveedor; pedirle que cierre el acceso directo si se esquiva el proxy. Si se extraen datos por la app, un administrador puede usar el modo emergencia, sabiendo que la pausa para todos.
