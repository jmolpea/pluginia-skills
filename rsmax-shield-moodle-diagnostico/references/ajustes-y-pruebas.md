# Ajustes y pruebas antes de escalar

## Regla de intervención
Buscar primero la solución en la configuración. Cambiar solo el elemento que explica el síntoma y comprobar el efecto antes de tocar otro.
Hacer las pruebas en un sitio de preproducción o con cuentas de prueba creadas para ello. Nunca proponer pruebas que publiquen spam real, suspendan a personas reales o purguen contenido real.
No proponer, para «hacer aparecer» casos, quitar roles de la lista de excluidos ni forzar las señales de IP sin advertir de la consecuencia: lo primero amplía a quién se perfila; lo segundo puede señalar a todo el mundo.
No proponer el nivel 3, la IA ni Stop Forum Spam como arreglo de un síntoma. Son decisiones de fondo que se toman con el detector medido y con el responsable de protección de datos.
Recordar que casi todo cambio necesita que pase el cron: esperar a la tarea correspondiente o ejecutarla desde Tareas programadas («Ejecutar ahora», si el sitio lo permite).

## Lista de revisión
| Capa | Revisar | Ajuste que puede hacer el cliente |
|---|---|---|
| Moodle | Cron, proxy inverso, registro estándar, mensajería, mensajes programados del foro, proveedor de IA | Corregir lo que marquen las comprobaciones de seguridad «RSMAX Shield:» |
| Plugin | Interruptor general, roles excluidos, umbrales, señales de IP, nivel de autonomía | El ajuste concreto en la página del plugin |
| Listas | Dominios de confianza, desechables, compartidos; IP de confianza | Añadir o quitar una línea |
| Reglas | Puntos y umbral de la regla que explica el caso | Un peso cada vez, mirando Métricas del detector |
| Permisos | Quién ve el panel, revisa, actúa, configura, exporta o purga | Dar o quitar un permiso a un rol del sistema |
| Personas | Destinatarios y preferencias de mensajería | Elegir destinatarios; cada persona, sus preferencias |

## Pruebas controladas (una variable cada vez)

### P1. ¿Se está calculando?
1. Anotar la última ejecución de «Recalcular usuarios pendientes y recientes».
2. Crear una cuenta de prueba con el formulario de registro y esperar a la siguiente ejecución.
3. Esperado: la tarea se ejecuta cada 15 minutos sin errores. La cuenta no aparece en la cola (no ha hecho nada sospechoso); eso es correcto.

### P2. ¿Señala lo que debe?
1. Con una cuenta de prueba recién creada y sin matricular, publicar en un foro abierto un mensaje con un enlace a un dominio externo que no sea de confianza, dentro de los 10 minutos siguientes al alta.
2. Esperar al cron y abrir la cola.
3. Esperado: un caso cuyas evidencias incluyen al menos alta sin matrícula y enlace inmediato (30), primera publicación con enlace externo (15) y publica sin estar matriculada (15): 60 puntos o más con los valores de fábrica. Si no aparece: roles de la cuenta, dominios de confianza, umbral y cron.

### P3. ¿Un dominio de confianza deja de sumar?
1. Repetir P2 con otra cuenta enlazando a un dominio añadido a «Dominios de confianza».
2. Esperado: las reglas de enlace externo no se cumplen.

### P4. ¿Funciona una IP de confianza?
1. Añadir la dirección de salida de la red de pruebas a «Direcciones IP de confianza» y guardar.
2. Crear después varias cuentas de prueba desde esa red.
3. Esperado: no suman en las reglas de «cuentas desde una dirección» y la ficha muestra «IP de confianza». Las cuentas creadas antes de guardar no cambian.

### P5. ¿Llegan los avisos?
1. Con nivel de autonomía 1, comprobar que la persona de prueba está entre los destinatarios y tiene activado el aviso en sus preferencias.
2. Provocar un caso de riesgo alto con una cuenta de prueba (P2 más correo desechable, por ejemplo).
3. Esperado: notificación en Moodle en unos minutos. Si llega a Moodle y no al correo, el problema es del correo saliente del sitio.

### P6. Nivel 2: propuestas
1. Subir a nivel 2 en preproducción y repetir P5.
2. Esperado: la ficha muestra las acciones propuestas con Aprobar y Rechazar; nada cambia hasta aprobar. Aprobar «Suspender la cuenta», comprobarlo y deshacerlo.

### P7. Cuarentena de blog
1. Activar la cuarentena con nivel 1 o más. Con una cuenta de prueba nueva que alcance 75 puntos, escribir una entrada de blog pública.
2. Esperado: tras el cron, la entrada es un borrador y el caso muestra la acción con «Publicar». Al pulsarlo, la entrada vuelve con su fecha original.

### P7 bis. Cuarentena de debates de foro
1. Comprobar que las publicaciones programadas del foro están activadas en el sitio. Activar la cuarentena de debates con nivel 1 o más. Con una cuenta de prueba nueva que alcance 75 puntos, abrir un debate en un foro que no sea de debate único.
2. Esperado: tras el cron, un estudiante ya no ve el debate; su autor y un profesor sí. El caso muestra la misma acción de cuarentena con «Publicar». Al pulsarlo, el debate vuelve a verse con las fechas que tenía.
3. Una respuesta de la cuenta dentro de un debate ajeno sigue visible: es lo previsto.

### P8. Purga, solo con una cuenta de prueba
1. Confirmar como spam el caso de la cuenta de prueba. Como administrador del sitio, abrir «Eliminar todo el contenido» y leer el recuento.
2. Ejecutar y descargar la copia desde la ficha.
3. Esperado: se elimina lo listado; lo contestado por otras personas queda listado con enlace; el ZIP contiene los textos y adjuntos.
4. Bajo «Descargar la copia», la ficha dice hasta cuándo se conserva. Desde la versión interna 2026122600, cambiar el plazo en los ajustes cambia esa fecha.

### P9. ¿Qué pasa si cambio un peso o un umbral?
1. Con al menos unas decenas de casos etiquetados, anotar recall, falsos positivos y precisión en Métricas del detector.
2. Cambiar un solo valor y recargar la página.
3. Esperado: las cifras cambian al momento, porque la página vuelve a puntuar los casos etiquetados con las reglas actuales. Decidir con esas cifras y deshacer si empeora.

### P10. Comprobaciones de cuentas nuevas
1. En preproducción y con el visto bueno de protección de datos, activar la comprobación del dominio del correo y crear una cuenta de prueba con un dominio que no exista.
2. Esperado: tras el cron, la ficha muestra que el dominio no puede recibir correo y la regla suma 20 puntos. Con el servidor sin DNS, «sin dato» y ningún punto.
No hacer pruebas contra Stop Forum Spam con datos de personas reales.

### P11. ¿Conservan su valor los ajustes ocultos? (desde la versión interna 2026122601)
1. En preproducción, anotar los cinco ajustes que siguen a «Clasificar publicaciones con IA».
2. Desmarcarlo, guardar, volver a marcarlo.
3. Esperado: al desmarcar dejan de verse; al marcar reaparecen con los mismos valores.

### P12. Etiquetar y cerrar (desde la versión interna 2026122601)
1. En un caso de prueba abierto, pulsar «Guardar etiqueta» sin elegir motivo. Esperado: el navegador pide elegir uno y no se guarda nada.
2. Abrir el mismo caso en dos pestañas. Etiquetarlo en una y pulsar «Cerrar sin etiqueta» en la otra. Esperado: el aviso de que el caso ya está resuelto, y la etiqueta sigue como estaba.

### P13. ¿Llegan los avisos a alguien? (desde la 1.0.1-beta)
1. Abrir Administración del sitio › Informes › Comprobaciones de seguridad y buscar «RSMAX Shield: quién recibe los avisos».
2. Esperado: «Correcto» con el número de personas; aviso si no queda nadie; informativo si solo hay webhook.

### P14. Cuarentena que se deshace sola (desde la 1.1.0-beta; solo en un sitio de pruebas)
1. Con una cuarentena de blog en vigor sobre una cuenta de prueba, activar «La cuarentena se deshace sola cuando baja la puntuación» con 1 hora.
2. Hacer que la puntuación baje (por ejemplo, añadiendo su dominio a los de confianza) y esperar a que la cuenta se vuelva a puntuar.
3. Esperado: la ficha del caso dice desde cuándo está por debajo; pasada la hora y una nueva puntuación o la limpieza diaria, la entrada se publica y la ficha dice «El sistema (bajó la puntuación)». Si la puntuación vuelve a subir, la entrada queda retenida de nuevo y esa segunda vez ya no se publica sola.

### P15. Ficha de tratamiento (desde la 1.1.0-beta)
1. Abrir Informes › RSMAX Shield › Ficha de tratamiento y compararla con los ajustes.
2. Esperado: cada cosa que sale del sitio aparece como «Sí» solo si su ajuste está activado, y los plazos coinciden con los de Conservación.

## Cuándo preparar una solicitud para el mantenedor
Cuando, con la configuración revisada y las pruebas hechas, el comportamiento no coincide con lo documentado, o se necesita algo que la versión no tiene.
Incluir: versión del plugin y de Moodle, base de datos, síntoma, comportamiento esperado según la referencia, ajustes probados y su resultado, salida de la tarea afectada sin datos personales y criterio de aceptación.
Peticiones que son decisiones de producto, no errores: cuarentena de respuestas sueltas de foro, restaurar mensajes de foro o privados, bloquear direcciones, reglas por curso, denunciar a servicios externos.

## Probar la contención sin riesgo (desde la 1.2.0)
1. Declarar las integraciones y, si lo hay, el proxy.
2. Marcar las medidas y poner la contención en «Simular». No frena a nadie.
3. A los pocos días, leer en la página Contención de ataques a quién habría frenado. Cada caso legítimo pide un ajuste: declarar una integración, añadir una IP de confianza o subir un límite.
4. Con protección de datos informada, pasar a «Activa» solo las medidas que hayan acertado.
5. Vuelta atrás: elegir «Desactivada» suelta al momento lo aplicado de forma automática.
No proponer ataques de prueba contra un sitio en producción.
