# Límites y valores de fábrica: RSMAX Shield 1.2.0

Valores leídos en la versión 1.2.0 (versión interna 2026123005) el 30-12-2026. Ningún valor de fábrica ni límite que ya existiera ha cambiado respecto a la 2026121319; los ajustes nuevos de la 1.1.0-beta vienen desactivados. En la 1.2.0 la detección de ataques viene activada y la contención, desactivada. Un límite documentado es un hecho; que haya causado un caso concreto es una conclusión aparte.

## Puntuación y umbrales
| Elemento | Valor de fábrica |
|---|---|
| Rango de la puntuación | De 0 a 100 |
| Umbral de revisión (entra en la cola) | 50 |
| Umbral de riesgo alto (aviso inmediato; propuestas desde el nivel 2) | 75; nunca por debajo del de revisión |
| Umbral automático (solo nivel 3) | 90; nunca por debajo del de riesgo alto |
| Máximo que restan las señales de confianza, entre todas | 30 puntos |
| Peso máximo de una regla | 100; con 0 la regla queda desactivada |
| Días que una cuenta se considera reciente | 30 |

## Reglas de detección (puntos de fábrica)
| Regla | Puntos | Se cumple cuando |
|---|---|---|
| Clasificador de IA: spam | 60 | La IA juzgó spam algo que publicó, con confianza del 80 % o más. Sin efecto con la IA apagada |
| El mismo texto que otras cuentas | 35 | Otras 2 o más cuentas publicaron el mismo texto en los últimos 30 días |
| Ráfaga de llamadas a los servicios web (desde la 1.2.0) | 40 | Alerta del último día por superar los límites de llamadas |
| Token de servicios web nada más darse de alta (desde la 1.2.0) | 30 | Se registró ella misma y obtuvo un token en 60 minutos o menos |
| Correo en un dominio reservado (desde la 1.2.0) | 25 | Se registró con un dominio de ejemplo o de pruebas |
| Nombre de usuario que imita a la administración (desde la 1.2.0) | 10 | El nombre empieza como root, admin, soporte y similares |
| Modelo entrenado | 30 | El árbol en uso sitúa la cuenta en un grupo de al menos 5 casos con 70 % o más de spam. Sin modelo en uso no se activa |
| Alta, sin matrícula y enlace inmediato | 30 | Se registró y, en 10 minutos o menos y sin matricularse, publicó un enlace externo |
| Cuenta reciente que solo es un enlace en el perfil | 30 | Cuenta de 30 días o menos cuya única actividad es un perfil con un enlace externo |
| Mensajes privados a desconocidos | 30 | En 30 días envió mensajes a 3 o más usuarios con los que no comparte curso |
| Instrucciones dirigidas a una IA | 30 | Algo que publicó lleva órdenes para un clasificador automático |
| Denunciada en Stop Forum Spam | 30 | El servicio conoce el correo, la IP o el nombre de usuario con confianza del 50 % o más. Sin efecto hasta activar la consulta |
| Comparte dirección o dominio de correo con spam confirmado | 30 | La dirección de alta o el dominio del correo aparece ya en 2 o más casos confirmados |
| Correo desechable | 25 | La dirección es de un proveedor de correo desechable |
| Dominio de correo que no puede recibir correo | 20 | Sin servidores de correo ni dirección propia, o declara que no acepta correo. Sin efecto hasta activar la comprobación |
| El mismo dominio externo una y otra vez | 20 | 3 o más publicaciones enlazan al mismo dominio externo |
| Enlace en el perfil sin matrícula | 20 | El perfil lleva un enlace externo y la cuenta no está matriculada en nada |
| Muchas cuentas desde una dirección en un día | 20 | Otras 5 o más cuentas desde la misma dirección en 24 horas. Necesita las señales de IP |
| Varias cuentas desde una dirección en una hora | 20 | Otras 3 o más cuentas desde la misma dirección en una hora. Necesita las señales de IP |
| Texto oculto | 20 | Caracteres invisibles o HTML que no se muestra |
| Escritura que el sitio no usa | 20 | La mayor parte de lo que escribió usa una escritura que no usa ningún idioma instalado |
| Primera publicación con enlace externo | 15 | Lo primero que publicó lleva un enlace externo |
| Ráfaga de publicaciones | 15 | 4 o más publicaciones en foros o blogs en diez minutos |
| Letras engañosas | 15 | Dos alfabetos mezclados en una palabra, o letras de fantasía |
| Publica sin estar matriculada | 15 | Ha publicado algo y no está matriculada en ningún curso |
| Publicó nada más registrarse | 10 | Publicó en los 10 minutos siguientes a crearse |
| Casi todo son enlaces | 10 | 3 o más enlaces externos y el 75 % o más de sus publicaciones los llevan |
| Acortadores de enlaces | 10 | Publicaciones con un enlace acortado |
| Correo con aspecto automático | 10 | La parte anterior a la @ tiene un 30 % o más de dígitos y parece aleatoria |
| Confianza: estudiante activo | −20 | Matriculada y visitó sus cursos 3 veces o más antes de publicar |
| Confianza: creada por el personal | −15 | La creó el personal del sitio o una importación |
| Confianza: cuenta con antigüedad | −10 | Cuenta de 90 días o más matriculada en cursos |

Algunas reglas tienen además un umbral propio editable en la página de reglas (por ejemplo, la confianza mínima de la IA o el número de cuentas desde una dirección).

## Patrones de acceso
| Elemento | Valor de fábrica |
|---|---|
| Revisión de inicios de sesión | Cada 5 minutos |
| Rociado de contraseñas | 10 nombres de usuario distintos desde una dirección en 10 minutos |
| Abuso del bloqueo | 3 cuentas protegidas en una hora, o una misma cuenta 2 veces en 24 horas |
| Intentos que cuentan como bloqueo | El umbral de bloqueo del sitio; 10 si el sitio no bloquea |
| Acceso nunca visto | Tras 5 inicios de sesión previos del usuario; para todos los usuarios |
| Señales de IP en Automático: silenciado | Cuando la mitad o más de los usuarios con antigüedad (cuentas de más de 30 días, última semana) llegan desde las mismas 3 direcciones; se mide una vez al día y hacen falta al menos 20 usuarios para medir |
| Direcciones IP de confianza | Hasta 500 líneas; IPv4 o IPv6; dirección suelta o rango CIDR |

## Clasificación con IA (apagada de fábrica)
| Elemento | Valor de fábrica |
|---|---|
| Llamadas al día | 200 (0 detiene el clasificador) |
| Llamadas por ejecución de la tarea | 20; la tarea se ejecuta cada 10 minutos |
| Puntuación desde la que se envía | 30 |
| Días en que una cuenta nueva se envía siempre | 7 (0 envía solo por puntuación) |
| Caracteres enviados | 2.000 (entre 200 y 20.000) |
| Dominios enlazados que se envían | Hasta 10 |
| Texto mínimo para enviarlo | 20 caracteres |
| Mensajes privados | No se envían salvo ajuste expreso |
| Confianza para sumar puntos | 80 % |

## Comprobaciones de cuentas nuevas (apagadas de fábrica)
| Elemento | Valor |
|---|---|
| Espera máxima de la consulta a Stop Forum Spam | 3 segundos |
| Consultas a Stop Forum Spam en 24 horas | 2.000; por encima, «sin dato» |
| Confianza para sumar puntos | 50 % |
| Reintentos mientras Moodle no conoce la dirección del usuario | Hasta 5 comprobaciones por cuenta |
| Respuesta del DNS sobre un dominio | Se guarda 24 horas |
| Revisiones posteriores al alta | A las 24 y 48 horas; hasta 5 marcas, entre 1 y 720 horas; vacío las desactiva |
| Tarea de revisión | Cada 10 minutos; cuentas que alcanzaron una marca hace más de un día sin haberse revisado (por ejemplo, tras un cron parado) ya no se revisan |

## Revisión, acciones y cuarentena
| Elemento | Valor de fábrica |
|---|---|
| Nivel de autonomía | 1. Avisar |
| Acciones que se proponen (nivel 2) | Suspender la cuenta y Ocultar lo que ha publicado |
| Acciones automáticas (nivel 3) | Ninguna |
| Cuarentena de entradas de blog | Desactivada |
| Cuarentena de debates de foro | Desactivada; solo debates enteros, nunca respuestas sueltas ni foros de debate único; necesita las publicaciones programadas del foro |
| Cuarentena: días durante los que una cuenta es nueva | 7 (entre 1 y 365); vale para las dos cuarentenas |
| Cuarentena: puntuación a partir de | 75; nunca por debajo del umbral de revisión |
| La cuarentena se deshace sola cuando baja la puntuación (desde la 1.1.0-beta) | Desactivado |
| Horas por debajo del umbral antes de deshacerse (desde la 1.1.0-beta) | 24 (entre 1 y 720); se comprueba al puntuar la cuenta y una vez al día |
| Avisar a los administradores cuando el propio plugin necesite atención (desde la 1.1.0-beta) | Desactivado; como mucho un mensaje por los mismos problemas y otro a los 7 días |
| Tarea programada que cuenta como parada (comprobación «El propio plugin») | Activada y con más de 6 horas de retraso; una tarea que un administrador desactivó se menciona y no cuenta |
| Veces que el sistema deshace por su cuenta una cuarentena (desde la 1.1.0-beta) | Una por cuenta; la siguiente solo la publica un revisor |
| Proveedor de IA que cuenta como fallando | La mitad o más de las llamadas de ayer y hoy, con 5 llamadas o más |
| Alerta vista que empeoró | Cuenta durante 7 días desde que empeoró |
| Respuestas en debates ajenos que lista la acción de ocultar | Hasta 200 |
| Publicaciones que muestra la ficha de un caso | Hasta 50 |
| Nota de una etiqueta | Hasta 1.000 caracteres; solo se guarda con «Guardar etiqueta», nunca con «Cerrar sin etiqueta» |
| Motivo de una etiqueta | Obligatorio; desde la versión interna 2026122601 el desplegable empieza en «Elija un motivo» |
| Muestra de auditoría | 20 cuentas recientes al azar no señaladas |

## Purga y copias
| Elemento | Valor |
|---|---|
| Quién puede | Ningún rol de fábrica; solo administradores del sitio, salvo que uno de ellos dé el permiso |
| Condición | Caso con la etiqueta «Spam confirmado» |
| Elementos por purga | Hasta 2.000 de cada tipo; si hay más, la pantalla lo avisa y se repite |
| Purgas simultáneas de una cuenta | Una; la segunda recibe un aviso de que hay otra en marcha |
| Conservación de la copia | 30 días; 0 la conserva hasta que alguien la elimine |
| Desde cuándo cuenta el plazo de la copia | Desde que se guardó; el plazo vigente vale también para las copias ya guardadas, así que acortarlo elimina en la siguiente limpieza diaria las que ya lo superan |
| Fecha que enseña la ficha del caso | Desde la versión interna 2026122600, la que aplica la limpieza diaria con el plazo vigente; cambia si se cambia el plazo |
| Copia de una cuenta ya borrada del sitio | 30 días como máximo, diga lo que diga el ajuste |
| Qué recupera la restauración | Perfil y entradas de blog (como borrador). No recupera mensajes de foro ni privados |

## Línea base de actividad
| Elemento | Valor de fábrica |
|---|---|
| Alertas de anomalía | Activadas |
| Qué días se parecen | Cada día de la semana por separado |
| Desviaciones sobre lo normal para alertar | 3 (de 1 a 10) |
| Mínimo de eventos para alertar | 10 |
| Días de historial necesarios | 4 de ese tipo de día (cuatro semanas con cada día por separado) |
| Semanas de historial utilizadas | 12 (de 4 a 104) |
| Días de arranque de cursos | 0 (desactivado) |
| Cálculo | Cada día, hacia las 2:00 (hora del servidor) |

## Conservación
| Dato | Plazo de fábrica |
|---|---|
| Variables, puntuaciones y análisis de publicaciones | 180 días sin cambios |
| Diario de autenticación | 30 días |
| Contadores horarios (sin datos personales) | 730 días |
| Alertas | 180 días |
| Casos resueltos y sus acciones | 730 días; los abiertos no se borran |
| Cerrar los casos abiertos que nadie atiende al cabo de (desde la 1.1.0-beta) | 0 (nunca); un día como mínimo si se fija; aviso en el panel 7 días antes; hasta 2.000 casos por ejecución, elegidos entre los que sí se pueden cerrar |
| Casos etiquetados (sin identificadores) | Indefinidamente |
| Copias del contenido eliminado | 30 días |
| Borrado | Tarea diaria hacia las 3:00, también con el plugin desactivado |

## Tareas programadas (horario de fábrica, hora del servidor)
| Tarea | Frecuencia |
|---|---|
| Recalcular usuarios pendientes y recientes | Cada 15 minutos |
| Volver a revisar las cuentas horas después del alta | Cada 10 minutos |
| Agregar la actividad de la plataforma por horas | Cada 15 minutos |
| Clasificar publicaciones con IA | Cada 10 minutos |
| Vigilar ataques en curso y avisar (desde la 1.2.0) | Cada minuto |
| Detectar patrones de acceso | Cada 5 minutos |
| Enviar avisos de cuentas de riesgo alto y alertas de plataforma | Cada 5 minutos |
| Enviar el resumen diario de la cola de revisión | Cada día, sobre las 7:00 |
| Calcular la actividad normal del sitio | Cada día, sobre las 2:00 |
| Mirar si el propio plugin funciona (desde la 1.1.0-beta) | Cada día, sobre las 6:00 |
| Borrar los datos que han superado su plazo de conservación | Cada día, sobre las 3:00; desde la 1.1.0-beta también cierra casos caducados y deshace cuarentenas, si esos ajustes están activados (nunca la de una cuenta sin puntuación vigente) |

Cada tarea periódica trabaja como mucho unos 45 segundos por ejecución y sigue en la siguiente.

## Panel, fichas de alerta y gráficos
| Elemento | Valor |
|---|---|
| Alertas en el panel | Las 25 más recientes: 5 a la vista y el resto plegadas en «Alertas anteriores» |
| Cifras del panel | Cinco, cada una comparada con los 7 días anteriores y con una línea de los últimos 14 días |
| Gráficos de actividad del panel | Inicios de sesión e inicios fallidos, últimas 48 horas, un punto por hora |
| Aviso de recuento atrasado en un gráfico | Cuando la tarea que cuenta la actividad lleva más de 2 horas sin ejecutarse |
| Puntos que recibe el navegador por gráfico | 1.500 como mucho; en periodos más largos cada punto agrupa 3, 6, 12 o 24 horas y conserva la hora que más superó su nivel |
| Gráfico de alertas de cada día | Últimos 14 días |
| Cuentas listadas en la ficha de una alerta | Hasta 50; la ficha dice cuántas quedan fuera |
| Quién consta como quien vio una alerta | Desde la versión interna 2026122600, la primera persona que la marcó y la hora en que lo hizo; no cambian después |
| De dónde salen las cuentas de una ficha | De los registros de acceso, que se conservan 30 días de fábrica; pasado ese plazo la ficha lo avisa y no lista cuentas |
| Periodos de la página de Actividad (línea base) | 7, 30 o 90 días, 1 año o 2 años; un enlace antiguo con otro periodo abre 7 días |
| Tramo mínimo al ampliar con la franja | 6 horas o el 2 % del periodo, lo que sea mayor |
| Cuentas listadas en «Hora elegida» | Hasta 50, las de más eventos primero; el panel dice si hay más |
| Cuentas enviadas a la cola de una vez | Hasta 50 |
| Permisos para ver las cuentas de una hora y enviarlas a la cola | Ver el panel y revisar la cola, los dos |
| Filas de «Todos los contadores» | Siete (los seis contadores con línea base y las altas con cuenta externa); 300 puntos por fila como mucho |
| Semanas que promedia «Desviación por día y hora» | Las del periodo elegido, entre 4 y 26 |
| Cifra escrita en una casilla de «Desviación por día y hora» | Cuando la media redondeada llega a una desviación, por encima o por debajo |
| Periodos de la página de Accesos | 24 horas, 7, 30 o 90 días; otro valor abre 7 días |
| Orígenes listados en Accesos | Los 10 con más inicios de sesión fallidos; el resto, juntos en «Otros orígenes» |
| Cómo se muestra un origen | Código de 8 caracteres sacado de la huella de la dirección; nunca la dirección |
| Título «Un origen concentra…» | Cuando el mayor origen tiene la mitad o más de los inicios fallidos con origen conocido |
| De dónde salen los orígenes | Del diario de autenticación (30 días de fábrica); un aviso dice desde cuándo hay datos si el periodo es más largo |
| Tipos de alerta en «Ataques detectados» | Prueba masiva de contraseñas y bloqueo de cuentas protegidas |
| Ataques dibujados en «Ataques detectados» | Los 200 más recientes del periodo |
| Duración dibujada de una prueba masiva de contraseñas | Del primer intento que contó su alerta a la última vez que empeoró; un día como mucho |
| Duración dibujada de un bloqueo de cuentas protegidas | Ninguna: una marca en el momento en que se detectó |
| Permisos para abrir una alerta desde Accesos | Ver el panel y revisar la cola, los dos |

## Métricas, grupos y modelo
| Elemento | Valor |
|---|---|
| Etiquetas para que las métricas dejen de advertir | 50 |
| Etiquetas que se usan en las métricas | Hasta 10.000, las más recientes |
| Curvas de métricas | Todos los umbrales de 0 a 100; los que dan las mismas cifras se enseñan como un solo punto |
| Curvas en gris | Con menos de 50 casos etiquetados |
| Curva ROC | Necesita cuentas etiquetadas como spam y como legítimas |
| Evolución semanal de las métricas | 12, 26 o 52 semanas; 12 de entrada |
| Semana de la evolución | Empieza a medianoche en la zona horaria del sitio, el primer día de la semana de su calendario (lunes si no se configuró otro) |
| Intervalo dibujado en la evolución | Confianza del 95 % |
| Resumen del título de la evolución | Las cuatro últimas semanas juntas |
| Puntuación usada en la evolución | La que tenía el caso al etiquetarlo, frente al umbral en uso ahora |
| Grupos de cuentas | Hacen falta al menos 20 cuentas recientes; se analizan hasta 5.000 |
| Número de grupos | Entre 2 y 8; el plugin elige el que mejor los separa |
| Cuánto dura el resultado de agrupar | Hasta el siguiente análisis o hasta que se purguen las cachés del sitio |
| Puntos del diagrama de cuentas | Hasta 1.500; con más cuentas, una muestra repartida por igual |
| Grupos con color propio en el diagrama | Los 3 de mayor puntuación media; el resto, en gris |
| Puntos a los que llega el teclado en el diagrama | Los 20 de mayor puntuación; los demás, desde la tabla |
| Cuentas enviadas a la cola desde el diagrama | Sin tope: en tandas de 50; con más de 50 pide confirmación |
| Eventos en la ficha de una cuenta | Hasta 200; si hay más, se dejan fuera los más antiguos, salvo el alta |
| Barras de «Cuentas por puntuación» | Puntuaciones de 1 a 100; las cuentas con 0 no se dibujan |
| Umbral que se puede probar y guardar desde el gráfico | De 1 a 100 |
| Permisos en la página de Cuentas | Ver el panel: los gráficos. Además revisar la cola: lazo, envío y ficha. Además configurar: guardar el umbral |
| Informe Reincidentes | Hasta 200 filas; dos o más casos confirmados por rastro |
| Archivo de modelo | Hasta 256 KB; árbol de hasta 8 niveles y 255 nodos |
| Modelos guardados | Hasta 20 |
| Regla del modelo | Grupo de al menos 5 casos con 70 % o más de spam |
| Casos etiquetados que se vuelven a puntuar en Resumen, Rendimiento y Cuentas | Los 10.000 más recientes; la puntuación de cada uno se guarda en caché hasta que cambian las reglas o se purgan las cachés |
| Tiempo medido con 200.000 cuentas y 10.000 casos etiquetados (equipo de desarrollo) | Cada gráfico del panel, menos de medio segundo en el servidor; la primera vista tras cambiar las reglas o purgar cachés, unos 3 s |
| Pestaña Accesos con un diario grande | Con 430.000 entradas en 30 días: menos de 0,4 s a 90 días en MariaDB y PostgreSQL (desde la versión interna 2026121319; antes, unos 3 s en MariaDB y MySQL) |

## Compatibilidad
Moodle 4.5 LTS a 5.3. PHP 8.1 o posterior. PostgreSQL, MariaDB y MySQL (las pruebas se han hecho con PostgreSQL y MariaDB). Licencia GPL v3 o posterior. Sin dependencias externas.

## Ataques, incidentes y contención (desde la 1.2.0)
Todas las cifras son un punto de partida, no medidas en el sitio del cliente.
| Elemento | Valor de fábrica |
|---|---|
| Fallos en todo el sitio en 10 minutos (media, alta, crítica) | 100, 300 y 1.000; si la línea base espera más, la cifra mayor |
| Altas en 10 minutos (media, alta, crítica) | 10, 30 y 100 |
| Ataque repartido contra una cuenta | 20 fallos desde 4 direcciones en una hora |
| Ataque repartido contra el sitio | 10 direcciones con 5 fallos cada una en una hora |
| Intentos uniformes | 10 cuentas con el mismo número de fallos, desde 3; alta desde 50 cuentas o con una protegida |
| Entrada tras intentos fallidos | 10 fallos en 24 horas; alta si la cuenta es protegida o cambia la contraseña en 30 minutos |
| Altas en serie | 5 con el mismo nombre en una hora, o 3 desde una dirección en un minuto; alta al triple |
| Llamadas de una cuenta en 10 minutos | 1.000, 3.000 y 10.000 |
| Llamadas a la misma función en 10 minutos | 500, 1.500 y 5.000 |
| Multiplicador para las páginas del sitio / para una integración | 3 / 10 |
| Llamadas de una cuenta nueva en su primera hora | 100 |
| Personas por las que se puede preguntar en una hora | 200 |
| Días durante los que una cuenta es nueva (consultas de personas) | 7 |
| Conservación de los contadores de servicios web | 7 días (de 1 a 90) |
| Limitar la búsqueda de personas | Desactivado; pide 3 caracteres |
| Proxy delante de Moodle | Ninguno; secreto de 16 caracteres como mínimo; lista de Cloudflare del 30-12-2026 |
| Propuesta del modo Cloudflare | 95 % de los accesos de cuentas con antigüedad durante 7 días |
| Alertas que se unen a un incidente | Relacionadas en 60 minutos |
| Incidente cerrado que se reabre | Alerta relacionada en 7 días |
| Espera entre avisos de un incidente | 10 minutos |
| Reintentos del webhook | 4: a 1, 2, 4 y 8 minutos |
| Aviso de que nadie vigila | La tarea lleva 10 minutos sin ejecutarse |
| Observación antes de proponer una integración | 14 días |
| Contención | Desactivada, con las cuatro medidas sin marcar |
| Rechazo de llamadas | 15 minutos; se duplica al repetirse en 7 días; máximo 24 horas |
| Corte de una cuenta nueva | Registrada sola hace menos de 7 días |
| Rechazo de un origen | 60 minutos; se duplica; máximo 24 horas; con 5 usuarios fallados o 3 cuentas creadas en una hora (mínimo 2), o una alerta de servicios web |
| Altas ralentizadas | 30 minutos; 2 por origen y 20 en todo el sitio |
| Tope de seguridad | Más de 20 cuentas en 10 minutos detiene la contención automática |
| Tras levantar una medida a mano | 24 horas sin repetirse de forma automática; 2 horas en las altas |
