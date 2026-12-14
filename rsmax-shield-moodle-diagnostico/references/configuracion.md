# Configuración de RSMAX Shield

Los nombres son los de la pantalla en español. El manual público explica cada ajuste con ejemplos y simuladores: https://claude.ai/artifact/Ef1wQ2wGw9C6UeA1NTms2P

## Dónde está cada cosa
- Ajustes: Administración del sitio › Extensiones › Extensiones locales › RSMAX Shield. Una página con apartados, en este orden: Antes de empezar, Puntuación, Patrones de acceso, Clasificación de texto con IA, Revisión y acciones, Línea base de actividad, Comprobaciones de cuentas nuevas, Dominios y Conservación.
- Pesos y umbrales de las reglas: Extensiones locales › RSMAX Shield: reglas de detección.
- Páginas de trabajo: Administración del sitio › Informes › RSMAX Shield (Panel, Cola de revisión, Línea base de actividad, Métricas del detector, Grupos de cuentas, Reincidentes, Accesos, Exportar datos y Modelo entrenado). Panel, Línea base, Grupos de cuentas, Métricas y Accesos llevan arriba las pestañas Resumen, Actividad, Cuentas, Rendimiento del detector y Accesos para pasar de una a otra.
- Comprobaciones de seguridad: Administración del sitio › Informes › Comprobaciones de seguridad (las que empiezan por «RSMAX Shield:»).
- Tareas: Administración del sitio › Servidor › Tareas › Tareas programadas.
- Permisos: Administración del sitio › Usuarios › Permisos › Definir roles.

## Ajustes generales
| Ajuste | De fábrica | Para qué y cuándo tocarlo |
|---|---|---|
| Activar RSMAX Shield | Activado | Interruptor general. Desactivado no se recoge ni analiza nada; el borrado por plazos sigue |
| Roles excluidos del análisis | Gestor, Profesor, Profesor sin permiso de edición | Quien tiene uno de esos roles en cualquier curso o en el sitio no se analiza. Añadir los roles propios del personal. Añadir «Estudiante» dejaría al plugin sin nadie a quien mirar |
| Días que una cuenta se considera reciente | 30 | Las cuentas recientes se recalculan con regularidad aunque no hagan nada. Subirlo si las cuentas falsas esperan semanas |

## Puntuación
| Ajuste | De fábrica | Para qué y cuándo tocarlo |
|---|---|---|
| Umbral de revisión | 50 | Más bajo: más casos y más cuentas legítimas señaladas. Más alto: más spam que se escapa. Ajustarlo mirando Métricas del detector; se puede probar y guardar también desde el gráfico «Cuentas por puntuación» de Grupos de cuentas |
| Umbral de riesgo alto | 75 | Aviso inmediato y propuestas. Subirlo si hay demasiados avisos |
| Señales basadas en la dirección IP | Automático (recomendado) | Otras opciones: Siempre activadas, Siempre desactivadas. Forzar «desactivadas» detrás de un proxy que no se puede configurar. «Siempre activadas» con un proxy mal configurado hace sumar puntos a todo el mundo |
| Direcciones IP de confianza | Vacío | Una dirección o rango CIDR por línea; lo que sigue a # es comentario. Para aulas, oficinas o VPN propias. Vale desde que se guarda |

## Patrones de acceso
| Ajuste | De fábrica |
|---|---|
| Rociado de contraseñas: nombres de usuario distintos | 10 |
| Rociado de contraseñas: minutos | 10 |
| Abuso del bloqueo: cuentas protegidas en una hora | 3 |
| Abuso del bloqueo: bloqueos de una misma cuenta en un día | 2 |
| Acceso nunca visto: de quién | Todos los usuarios (también: Solo docentes, gestores y administradores; Nadie) |
| Acceso nunca visto: inicios de sesión previos | 5 |
Si un aula compartida provoca alertas, es mejor añadir su dirección a las IP de confianza que subir los números. Con «Nadie» en acceso nunca visto no se guarda desde qué sistemas y países entra cada usuario.

## Clasificación de texto con IA
| Ajuste | De fábrica | Notas |
|---|---|---|
| Clasificar publicaciones con IA | Desactivado | Necesita un proveedor con «Generar texto» en Administración del sitio › General › IA. Revisarlo antes con protección de datos; puede tener coste |
| Límite diario de llamadas | 200 | 0 detiene el clasificador |
| Puntuación desde la que se envían las publicaciones | 30 | Subirlo para gastar menos |
| Días en que una cuenta nueva se envía siempre | 7 | 0 en sitios con muchas altas legítimas |
| Caracteres enviados como máximo | 2000 | Entre 200 y 20.000 |
| Enviar también los mensajes privados | Desactivado | Solo si la política de privacidad lo permite expresamente |

## Revisión y acciones
| Ajuste | De fábrica | Notas |
|---|---|---|
| Nivel de autonomía | 1. Avisar | 0 Observar, 1 Avisar, 2 Proponer, 3 Automático |
| Acciones que se proponen | Suspender la cuenta; Ocultar lo que ha publicado | También existe Vaciar el perfil. Solo desde el nivel 2 y para riesgo alto |
| Acciones automáticas | Ninguna | Solo cuentan en el nivel 3 |
| Umbral automático | 90 | Nunca por debajo del de riesgo alto |
| Poner en cuarentena las entradas de blog de cuentas nuevas de riesgo | Desactivado | Necesita nivel de autonomía 1 o más |
| Poner en cuarentena los debates de foro que abren las cuentas nuevas de riesgo | Desactivado | Necesita nivel de autonomía 1 o más y las publicaciones programadas del foro activadas en el sitio |
| Cuarentena: días durante los que una cuenta es nueva | 7 | |
| Cuarentena: puntuación a partir de | 75 | |
| Destinatarios de los avisos | Todas las personas que pueden revisar la cola | Se pueden elegir personas concretas o «Nadie» |
| Dirección del webhook | Vacío | Solo https |
| Secreto del webhook | Vacío | Firma cada mensaje; usarlo siempre que haya webhook |

## Línea base de actividad
| Ajuste | De fábrica |
|---|---|
| Alertar de anomalías de actividad | Activado |
| Qué días se parecen | Cada día de la semana por separado (también: De lunes a viernes, y el fin de semana; Grupos propios) |
| Grupos propios de días | 1,1,2,2,2,3,3 (siete números, empezando por el lunes) |
| Días de arranque de cursos: cursos desde | 0 (desactivado) |
| Cómo se mide lo «normal» | Media y desviación típica (también: Mediana y desviación absoluta mediana, robusto) |
| Desviaciones sobre lo normal para alertar | 3 |
| Mínimo de eventos para alertar | 10 |
| Días de historial necesarios | 4 |
| Semanas de historial utilizadas | 12 |

## Comprobaciones de cuentas nuevas
| Ajuste | De fábrica | Notas |
|---|---|---|
| Comprobar que el dominio del correo puede recibir correo | Desactivado | Usa el DNS del servidor; no sale ningún dato de la persona |
| Consultar Stop Forum Spam sobre las cuentas nuevas | Desactivado | Envía correo, IP y nombre de usuario a un tercero. Decidirlo con protección de datos, añadirlo al aviso de privacidad y leer las condiciones de uso del servicio |
| Servidor de Stop Forum Spam | Automático | Europa para que las consultas no salgan de Europa; también Estados Unidos |
| Consultas a Stop Forum Spam en 24 horas | 2000 | Freno ante un ataque que cree miles de cuentas |
| Volver a revisar las cuentas nuevas a las (horas) | 24, 48 | Hasta cinco valores; vacío lo desactiva. Ejemplo: 24, 48, 168 |

## Dominios
| Ajuste | De fábrica | Para qué |
|---|---|---|
| Dominios de confianza | Vacío | Sus enlaces no cuentan como externos (incluye subdominios). Rellenarlo al instalar con los sitios de la institución |
| Más dominios de correo desechable | Vacío | Se añaden a la lista que trae el plugin |
| Dominios que no son desechables | Vacío | Para un proveedor que usan los estudiantes y aparece como desechable |
| Dominios de correo compartidos por mucha gente | Vacío | Nunca cuentan como reincidentes. Añadir el dominio de la institución; los subdominios se escriben uno a uno |

## Conservación
| Ajuste | De fábrica |
|---|---|
| Conservar las variables y el análisis de publicaciones durante | 180 días |
| Conservar el diario de autenticación durante | 30 días |
| Conservar los contadores horarios de actividad durante | 730 días |
| Conservar las alertas durante | 180 días |
| Casos resueltos y sus acciones | 730 días |
| Casos etiquetados | 0 (indefinidamente) |
| Conservar las copias del contenido eliminado durante | 30 días |
Acortar «Casos resueltos y sus acciones» impide deshacer acciones antiguas desde la ficha una vez pasado el plazo.

## Reglas de detección
Página propia. Cada regla tiene sus puntos (0 la desactiva; negativos en las señales de confianza) y algunas un umbral propio. Cambiar los pesos de uno en uno y comprobar el efecto en Métricas del detector. Tras un cambio, las cuentas se vuelven a puntuar poco a poco en segundo plano.

## Permisos (contexto del sistema)
| Permiso (nombre en pantalla) | Para qué | De fábrica |
|---|---|---|
| Ver el panel de RSMAX Shield | Panel, línea base, métricas, grupos, reincidentes y accesos | Gestor |
| Revisar la cola de RSMAX Shield | Ver la cola y las fichas, etiquetar, cerrar y reabrir casos; recibir avisos; abrir la ficha de una alerta y marcar alertas como vistas; en Grupos de cuentas, elegir puntos, enviarlos a la cola y abrir la ficha de una cuenta | Gestor |
| Actuar sobre cuentas desde RSMAX Shield | Ejecutar, aprobar, rechazar y deshacer acciones | Gestor |
| Configurar RSMAX Shield | Ajustes y reglas; cargar un modelo y decidir si se usa; guardar el umbral de revisión desde Grupos de cuentas | Gestor |
| Exportar datos de RSMAX Shield | Descargar los datos, sin identificadores | Gestor |
| Eliminar todo lo que escribió una cuenta confirmada como spam | Purga y descarga de las copias | Ningún rol; solo administradores del sitio |
Para que alguien revise sin poder configurar ni actuar: un rol del sistema con los dos primeros permisos, asignado en Asignar roles globales.

## Configuraciones de partida
- Registro abierto (formulario u OAuth 2): revisar las comprobaciones de seguridad de autorregistro y de cuentas creadas con servicios externos; activar la comprobación del dominio del correo; dejar las revisiones a las 24 y 48 horas; Stop Forum Spam solo tras hablar con protección de datos.
- Cuentas creadas por el personal o por importación: casi ninguna regla sumará; el valor está en los patrones de acceso y la línea base.
- Detrás de un proxy o CDN: configurar el proxy inverso en Moodle; mientras tanto, señales de IP en Automático o Siempre desactivadas.
- Mucha gente desde una misma red: añadir la salida de esa red a las IP de confianza.
- Revisión diaria: nivel 1 y, cuando la cola funcione, nivel 2. Revisión ocasional: nivel 1 con el resumen diario, umbral de revisión algo más alto y, si los blogs o los foros están abiertos, valorar la cuarentena correspondiente.
- Siempre: rellenar «Dominios de confianza» y «Dominios de correo compartidos por mucha gente».
- Sin salida de datos del sitio: no activar la IA ni Stop Forum Spam y dejar vacío el webhook. Es como viene de fábrica.
