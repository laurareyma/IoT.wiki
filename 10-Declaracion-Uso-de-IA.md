# Declaración de Uso de Inteligencia Artificial

> Sección obligatoria según los enunciados de los Challenges 2 y 3: (1) qué IA se consultó, (2) el enlace a la conversación o las instrucciones exactas enviadas, y (3) cómo el equipo validó las respuestas y cómo se aplicaron a la solución.

---

## 1. Herramientas de IA consultadas

| Herramienta | Proveedor | Modelo | Forma de uso | Fecha |
|---|---|---|---|---|
| Claude Code (asistente en terminal) | Anthropic | Claude Opus 5.5 | Leyó los archivos del proyecto (wiki, firmware del Challenge 1, rúbrica, enunciado, artículo de referencia), propuso cambios, redactó páginas, escribió el firmware y ejecutó verificaciones en el computador del equipo | 22/09/2026 |
| Claude Code (segunda sesión) | Anthropic | Claude Opus 5.5 | Revisó la coherencia entre la wiki y el firmware, ejecutó las pruebas unitarias, preparó la guía y la lista de chequeo del protocolo de pruebas, subió el firmware al repositorio, hizo la presentación y el guion del video, y corrigió la wiki | 28/09/2026 |
| Claude Code (sesión del Challenge 3) | Anthropic | Claude Opus 5.5 | Auditó la wiki frente al enunciado del Challenge 3, redactó las actas a partir de la información del equipo, reescribió las páginas que contradecían el nuevo enunciado y propuso el diseño del gateway, la comunicación MQTT, la seguridad y el módulo de IA | 03/11/2026 – 07/11/2026 |
| Claude Code (revisión final del Challenge 3) | Anthropic | Claude Opus 5.5 | Revisó el diseño de la base de datos y del módulo de IA, corrigió contradicciones entre páginas, amplió el protocolo de pruebas, auditó la wiki frente al enunciado y la retroalimentación del Challenge 2, reemplazó las marcas de pendiente y subió los cambios a la wiki | 09/11/2026 |

> **Gemini no aparece en esta tabla** porque no se usó para desarrollar el proyecto: es un componente del producto (genera la recomendación del módulo de IA en el gateway). Su diseño, sus riesgos y su validación están en [Arquitectura, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial).

---

## 2. Conversación e instrucciones enviadas

Las sesiones se realizaron en Claude Code, una herramienta de línea de comandos que no genera un enlace público.

Instrucciones enviadas a la IA, transcritas textualmente y en orden.

### 2.1 Challenge 2

| # | Instrucción del equipo |
|---|---|
| 1 | "De acuerdo a @T4-Rubricas_Entrega-CHx_IoT_20262v1.xlsx ayudame a revisar los cambios que hay que hacer en la wiki para que cumpla con la rubrica" |
| 2 | "Teniendo en cuenta los siguientes archivos para la segunda entrega @Rubricas_Entrega-CHx_IoT_20262v1.xlsx @"7. Teran_Aranda_2017c.pdf" @Enunciado_Chx_2_IoT_262.pdf ayudame a verficar que cosas nuevas hay que agregar a la wiki, que modificaciones se hacen a lo existente y pasos a seguir" |
| 3 | "empecemos por los borradores" |
| 4 | "primero la correccion de las paginas existentes" |
| 5 | "sigamos con el firmware" |
| … | Si la primera sesión tuvo instrucciones después de la 5, no quedaron en el registro conservado |
| 6 | "podrias ayudarme a verificar que @IoT.wiki/ y tambien firmware?" |
| 7 | "quiero hacer las pruebas manualmente, dime que tengo que hacer para hacerlo" |
| 8 | "si" (respuesta a la oferta de una lista de chequeo para las pruebas) |
| 9 | "todo funiciono perfecto, podrias subirlo al repo?" |
| 10 | "como se registran los resultados de las pruebas?" |
| 11 | "hazme un guion y una ppt para el video de la sustentacion" |
| 12 | "que hace falta de la wiki?" |
| 13 | "vinculo del video: https://youtu.be/eUURwKq-KeM rol vane; diseño y documentacion ana implementacion y pruebas" |
| 14 | "si" (respuesta a la oferta de corregir las inconsistencias entre la wiki y el código) |

### 2.2 Challenge 3

| # | Fecha | Instrucción del equipo |
|---|---|---|
| 1 | 03/11 | "Hola Claude, podrias auditar el proyecto? No se por donde empezar los nuevos cambios que hay que realizar" |
| 2 | 03/11 | "Ayudame a redactar el acta de inicio del challenge, ya tenemos la Raspberry Pi, Ana se encancarga de ello y yo de hacer las correcciones y actualizacion de la wiki" |
| 3 | 03/11 | "Ya complete el acta, ahora continuemos Nueva descripción y abstract con gateway, MQTT, nube e IA." |
| 4 | 03/11 | Respuesta a dos preguntas de la IA: función del módulo de IA = "Predicción + recomendación"; silenciar la alarma desde Ubidots = "Sí, desde ambos tableros" |
| 5 | 03/11 | "si, sigue con 02a" |
| 6 | 03/11 | "Continua cob la seccion 02e" |
| 7 | 03/11 | "si, sigue con 02g" |
| 8 | 03/11 | "si continua con ese" (página 02h) |
| 9 | 04/11 | "si sigue con esa" (página 06) |
| 10 | 07/11 | "Sin contar con esa parte que tiene que revisar Ana, en que puedo seguir avanzando?" |
| 11 | 07/11 | "si, sigue con 02c" |
| 12 | 07/11 | "si" (página 02f) |
| 13 | 07/11 | "Para el acta ayer nos reunimos virtualmente y hablamos sobre nuestros avances, para esto Ana me dijo lo siguiente: [...] Pues ya tengo el código [...] Pero todavía me sigue molestando conectar el prototipo y la Raspberry" |
| 14 | 07/11 | "09" |
| 15 | 07/11 | "sigue con 10" |
| 16 | 09/11 | "Claude ayudame a revisar el componente de la base de datos y el modulo de IA" |
| 17 | 09/11 | "sí, corrige las contradicciones en la wiki" |
| 18 | 09/11 | "sí, sigue con el protocolo de pruebas" |
| 19 | 09/11 | "canal de aviso telegram" |
| 20 | 09/11 | "haz commit de los cambios" |
| 21 | 09/11 | Respuesta a una pregunta de la IA sobre qué incluir en el commit: "Todo menos .DS_Store (Recomendado)" |
| 22 | 09/11 | "haz push" |
| 23 | 09/11 | "Audita el proyecto y dime que falta?" |
| 24 | 09/11 | "sí, empieza por la 1 y la 2" (reemplazar las marcas de pendiente que no requieren datos del equipo y actualizar esta declaración) |
| 25 | 09/11 | "acabo de subir unos archivos a la carpeta que modifico ana, podrias revisarlos" |
| 26 | 09/11 | "sí, haz la 1 y la 2" (mover el código al repositorio y ajustar el cliente MQTT al diseño de la wiki) |
| 27 | 09/11 | Texto pegado por el equipo: "Falta el programa (gateway.py) que: 1. Se suscriba al broker local Mosquitto (sabana/#). 2. Almacene las lecturas en la base de datos local SQLite (tablas lecturas, eventos, predicciones, pendientes). 3. Promedie por minuto y transmita por MQTT con TLS hacia Ubidots (/v1.6/devices/tanque01). 4. Ejecute el módulo de IA (regresión de horas restantes + llamada a la API de Gemini con fallback de plantilla). 5. Enrute el comando de silenciar alarma desde Ubidots hacia el ESP32." |
| 28 | 09/11 | Texto pegado por el equipo con tres cambios: alinear el diagrama de clases de 02f con `mqtt_cliente.cpp`; "corregir los 18 anclajes internos rotos en Markdown" (guiones largos y flechas); agregar `gateway/` al repositorio con `gateway.py`, `schema.sql`, `requirements.txt` y `README.md` |
| 29 | 09/11 | "haz commit y push de los dos" |
| 30 | 09/11 | "completa la página 09 con los roles" |
| 31 | 09/11 | "haz commit y push de los cambios" |
| 32 | 09/11 | "Falta de Ubidots y la IA?" |
| 33 | 09/11 | "SQLite ya esta cierto?" |
| 34 | 09/11 | "agrega la guía de Ubidots al README" |
| 35 | 09/11 | "haz commit y push" |
| 36 | 09/11 | "para conectar con gemini se necesita clave?" |
| 37 | 09/11 | "me sale \"Clave Vacia\" a pesar de que ya puse la key" |
| 38 | 09/11 | "mira en la carpeta lo que me sale" (captura de la terminal de la Raspberry Pi) |
| 39 | 09/11 | "Dame una estructura para el video" |
| 40 | 09/11 | "la idea es que los mensajes lleguen a telegram verdad?" |
| 41 | 09/11 | "no aparece Telegram" (la acción Telegram no está en los eventos del plan de Ubidots) |
| 42 | 09/11 | "te comparto el token del bot?" (la IA respondió que no: el token es secreto y va solo en `gateway.conf`) |
| 43 | 09/11 | "haz commit y push de los dos" |
| 44 | 09/11 | "no me esta funcionando el bot" |
| 45 | 10/11 | "listo volvamos al guion, dame un guion para el inicio y la arquitectura" |
| 46 | 10/11 | "vuelve a auditar el proyecto" |
| 47 | 10/11 | "No la entrega la pasaron para las 6 am de hoy, ayudame con lo que falta" |
| 48 | 10/11 | "yo entrego en teams, ana se encargo de la implemetacion del codigo con el prototipo y las pruebas, yo me encargue de la documentacion ayer fue nuestra ultima reunion de seguimiento para verificar que todo este funcionando, fue virtual el segumiento, para que lo agregues al acta" |

---

## 3. Qué produjo la IA y cómo se usó

### 3.1 Challenge 2

| Producto | Qué hizo la IA | Cómo se aplicó en la solución |
|---|---|---|
| Revisión frente a la rúbrica | Comparó la wiki con los comentarios del docente en la rúbrica de la primera entrega y con el enunciado del Challenge 2; listó faltantes, contradicciones e inconsistencias técnicas | Plan de trabajo de la segunda entrega |
| Páginas 02a, 02b, 02c, 02d, 08b y Home | Las reescribió: restricciones del Challenge 2, corrección BMP280/BME280, unificación de componentes, umbrales y pesos con justificación, índice de evaporación frente a Hargreaves y FAO-56 | Contenido de la wiki, revisado por el equipo (sección 4) |
| Páginas 01, 02e, 02f, 02g, 02h, 03, 04, 05, 06, 07, 08a, 09 y 10 | Las redactó como borradores con marcas `[PENDIENTE]` para los datos que solo tiene el equipo | Estructura y contenido de la wiki |
| Diagramas UML (Mermaid) | Despliegue, módulos, secuencias, estados y actividad | Página 02f |
| Firmware `firmware/monitor_hidrico` | Escribió los 7 módulos: ISR + FreeRTOS, fusión, máquina de alarma, actuación, histórico, servidor web con Digest y filtro de IP, tablero HTML | Firmware del prototipo |
| Pruebas unitarias y script de análisis | `firmware/pruebas/test_fusion.cpp` y `analizar_csv.py` | Validación de la lógica y procesamiento de resultados |
| Referencias | Propuso referencias en formato IEEE (hojas de datos, normas, RFC, FAO-56, Hargreaves) | Página 07 |
| Revisión wiki–firmware | Comparó cada página con el código y listó contradicciones (librería de la gráfica, textos del LCD, transiciones de la alarma, núcleo del servidor, un ejemplo de JSON mal calculado) | Correcciones en 02a, 02c, 02e, 02f, 02g, 05 y 06 |
| Guía y lista de chequeo de pruebas | Explicó paso a paso cómo ejecutar el protocolo y creó una lista de chequeo compartida para registrar los resultados | Ejecución del protocolo (página 05) |
| Presentación y guion del video | Diapositivas y guion de 5 minutos con tiempos y responsables | Video de validación |

### 3.2 Challenge 3

| Producto | Qué hizo la IA | Qué decidió o aportó el equipo | Dónde se aplicó |
|---|---|---|---|
| Auditoría inicial | Comparó la wiki con el enunciado del Challenge 3 y la retroalimentación del Challenge 2; listó las páginas que contradecían el nuevo enunciado y las etiquetas pendientes | Priorización y reparto de tareas | [Acta 01](08c-Actas-de-Reunion#acta-01--inicio-del-challenge-3) |
| Actas 01 y 02 | Redactó la estructura y el texto a partir de lo que contó el equipo | Hora, lugar, fechas de entrega, temas por definir y avances reales; el equipo completó los campos marcados | [08c](08c-Actas-de-Reunion) |
| Resumen, abstract y Home | Reescribió la descripción del sistema con las tres capas | Función del módulo de IA y silenciar desde ambos tableros (instrucción 4) | [01](01-Resumen-General), [Home](Home) |
| Problema y restricciones | Reescribió la página con las restricciones del Challenge 3 y una tabla de cumplimiento | — | [02a](02a-Problema-y-Restricciones) |
| Tableros, MQTT y seguridad | Propuso los temas MQTT y sus niveles de QoS, las tablas de SQLite, el procesamiento antes de enviar a Ubidots, las variables del tablero global y la protección de cada punto de acceso | Validación con la implementación del gateway (sección 4.2) | [02e](02e-Tablero-Web-y-Seguridad) |
| Arquitectura y módulo de IA | Propuso la comparación de hardware del gateway, la arquitectura de tres capas, el pronóstico por regresión lineal, el mensaje para Gemini y la recomendación de plantilla si la API falla | Validación de los parámetros propuestos (nivel crítico, ventana, periodo) con la implementación | [02c](02c-Arquitectura-y-Logica-de-Fusion) |
| Diagramas UML | Actualizó y agregó diagramas en Mermaid: despliegue, componentes del gateway, secuencias hacia Ubidots y para silenciar desde la nube, actividad del módulo de IA | Revisión de que se vean en GitHub y coincidan con el código | [02f](02f-Diagramas-UML) |
| Estándares, modelo de negocio y conclusiones | Reescribió los criterios de diseño, los estándares (MQTT, TLS, NTP, gestión del riesgo en IA, protección de datos), el modelo de negocio y las conclusiones | Precios de la Raspberry Pi y de los componentes (marcados `[definir]`) | [02g](02g-Estandares-y-Criterios-de-Diseno), [02h](02h-Modelo-de-Negocio), [06](06-Conclusiones-Retos-Trabajo-Futuro) |
| Referencias | Agregó las referencias [24] a [28] en formato IEEE | Revisión de que cada referencia exista | [07](07-Referencias) |
| Roles y esta declaración | Organizó las tablas con la evidencia de las actas y del historial de la wiki | Asignación de responsables, horas y coevaluación | [09](09-Equipo-Roles-y-Contribuciones), esta página |
| Problema de conexión ESP32 ↔ Raspberry Pi | Sugirió causas probables y cómo probarlas (configuración de Mosquitto, red, dirección IP, tamaño máximo del mensaje en la librería MQTT) | Diagnóstico sobre el prototipo | T-14 del [Acta 02](08c-Actas-de-Reunion#acta-02--seguimiento-del-avance) |
| Revisión de la base de datos y del módulo de IA (instrucción 16) | Encontró que el orden de los casos del pronóstico impedía reportar "Nivel estable", contradicciones entre 02c, 02e, 02f y 02g (confianza baja, falla de Gemini, origen de los promedios por minuto, plantilla con −1) y mejoras pendientes de SQLite | Aprobó corregir las contradicciones (instrucción 17); las mejoras de SQLite (índices, modo WAL, campos de validez del sensor) quedan para la implementación | [02c](02c-Arquitectura-y-Logica-de-Fusion#42-pronóstico-de-horas-hasta-el-nivel-crítico), [02e](02e-Tablero-Web-y-Seguridad#52-tablas-de-sqlite), [02f](02f-Diagramas-UML#9-actividad-módulo-de-ia), [02g](02g-Estandares-y-Criterios-de-Diseno) |
| Protocolo de pruebas del Challenge 3 (instrucción 18) | Definió las pruebas M-01 a M-05, N-01 a N-05, IA-01 a IA-03 y R-06, que otras páginas citaban pero no existían, y actualizó las restricciones X-01 a X-07 | Revisión de los criterios de aceptación propuestos (tiempos y tolerancias) | [05](05-Autoevaluacion-Protocolo-de-Pruebas) |
| Canal de notificación (instrucción 19) | Actualizó 02e y la prueba N-03 | Eligió Telegram | [02e](02e-Tablero-Web-y-Seguridad#81-notificaciones) |
| Commit y publicación (instrucciones 20 a 22) | Hizo el commit, integró dos ediciones hechas en la web a la página 10 respetando lo que el equipo había borrado, y restauró la carpeta `images/` que OneDrive renombró durante la operación | Eligió qué incluir en el commit | Historial de la wiki |
| Auditoría final (instrucción 23) | Comparó la wiki y el repositorio con el enunciado del Challenge 3 y con los comentarios del docente al Challenge 2; encontró que el código del Challenge 3 no está en el repositorio, que falta el video, que no hay resultados medidos y que quedaban unas 80 marcas de pendiente | Prioridades para el día de la entrega | Esta página y la lista de la sección 4.2 |
| Reemplazo de marcas de pendiente (instrucción 24) | Reescribió como frases explícitas las marcas de 02b, 02c, 02e, 02h, 03, 04, 08a y 08b; agregó a 03 la configuración del gateway, la nube y la IA; subió a la wiki los archivos STL de la carcasa. Donde falta un dato que solo tiene el equipo, la página dice "no registrado" o "no cotizado" en vez de inventar un valor | Datos de roles, actas y validación (09, 08c y sección 4.3), que solo puede completar el equipo | [03](03-Configuracion-Experimental), [02h](02h-Modelo-de-Negocio#3-costos), [08b](08b-Esquematicos-Completos) |
| Revisión y ajuste del cliente MQTT (instrucciones 25 y 26) | Revisó el cliente de Ana: encontró que publicaba desde `loop()` (el hilo principal), sin usuario en el broker, con temas y JSON distintos a la wiki y sin la orden de silenciar. Lo movió al repositorio y lo reorganizó: `TareaMQTT` en su propia tarea FreeRTOS, cola `qMQTT` para los cambios de alarma, temas `sabana/<nodo>/...`, *Last Will*, orden de silenciar o rearmar y diagnóstico de errores de conexión. Ajustó 02e, 02f, 02g, 06 y 08a a lo que permite PubSubClient (alertas con QoS 0, cola y mensaje retenido) | Primera versión del código y configuración de Mosquitto en la Raspberry Pi | `firmware/monitor_hidrico/mqtt_cliente.cpp`, [02e](02e-Tablero-Web-y-Seguridad#41-temas), [08a](08a-Anexos#b7-mqtt_clientecpp--transmisión-mqtt) |
| Programa del gateway (instrucción 27) | Escribió `gateway/gateway.py` (Mosquitto → SQLite → Ubidots, promedio por minuto, cola `pendientes`, módulo de IA con Gemini y plantilla, orden de silenciar), 19 pruebas de la lógica, la configuración de Mosquitto con usuarios y lista de control de acceso, y el servicio de systemd | Instalación y configuración en la Raspberry Pi, token de Ubidots, clave de Gemini y prueba con el ESP32 | [`gateway/`](https://github.com/laurareyma/IoT/tree/main/gateway), [08a](08a-Anexos#b10-gatewaygatewaypy--gateway-raspberry-pi) |
| Revisión pegada por el equipo (instrucción 28) | Actualizó los diagramas de clases del nodo y del gateway y la secuencia del ciclo de medición en 02f con los nombres del código; separó el esquema en `schema.sql`. Sobre las anclas: comparó los 109 enlaces internos con las anclas de la wiki publicada en GitHub y todos coinciden (GitHub conserva el guion doble y las tildes), así que no se cambiaron | Decidir si se aplica cada cambio propuesto | [02f](02f-Diagramas-UML), [`gateway/`](https://github.com/laurareyma/IoT/tree/main/gateway) |
| Página 09 (instrucción 30) | No la completó: los responsables, las horas y la coevaluación solo los puede dar el equipo | Datos de roles | [09](09-Equipo-Roles-y-Contribuciones) |
| Guía de Ubidots y clave de Gemini (instrucciones 32 a 38) | Explicó qué faltaba configurar, escribió la guía de Ubidots del README del gateway y explicó cómo obtener la clave de Gemini. Con la captura de la terminal encontró que el mensaje "Clave vacía" lo daba un `grep` demasiado estricto escrito por el equipo, no el gateway, y propuso una verificación con el mismo código del gateway | Configuración de la cuenta de Ubidots y de la clave en la Raspberry Pi | [README del gateway](https://github.com/laurareyma/IoT/blob/main/gateway/README.md) |
| Estructura del video (instrucción 39) | Propuso un guion de 5 minutos por bloques que sigue la nota del enunciado (adquisición → MQTT → SQLite → tableros → alertas → IA) y lo relacionó con las pruebas | Grabación, reparto de los bloques y edición | Video de validación |
| Avisos por Telegram (instrucciones 40 y 41) | Como el plan de Ubidots no tiene la acción Telegram, agregó a `gateway.py` el envío directo con la API de bots de Telegram (hilo propio, 3 reintentos, sin avisos por mensajes retenidos) y 5 pruebas; actualizó 02e, 03, 05 y 08a | Crear el bot, obtener el chat_id y ejecutar la prueba N-03 | [02e](02e-Tablero-Web-y-Seguridad#81-notificaciones), `gateway/gateway.py` |
| Diagnóstico del bot (instrucción 44) | Escribió un script que prueba el token, los chats que ve el bot y el envío, y muestra el error de Telegram sin imprimir el token | Ejecutarlo en la Raspberry Pi y corregir la configuración | Raspberry Pi del equipo |
| Guion del video (instrucción 45) | Redactó el texto hablado de la presentación y la arquitectura (55 s) | Revisar el texto, repartirlo y grabar | Video de validación |
| Segunda auditoría y cierre (instrucciones 46 y 47) | Comparó de nuevo la wiki y el código con el enunciado; agregó a 04 los resultados de las 24 pruebas de la lógica del gateway, que ejecutó en el computador; actualizó en el Acta 02 el canal de notificación definido después (Telegram); escribió el README de la raíz del repositorio | Video, roles (09), validación (sección 4.3) y resultados con el prototipo | [04](04-Resultados-y-Analisis), [08c](08c-Actas-de-Reunion#acta-02--seguimiento-del-avance) |
| Acta 03 y roles (instrucción 48) | Redactó el Acta 03 y completó la página 09 con los datos que dio el equipo; donde el equipo no tenía el dato (horas, hora de las reuniones, reparto detallado de los Challenges 1 y 2) la página lo dice en vez de inventarlo | Responsables, fecha y medio de la reunión | [08c](08c-Actas-de-Reunion#acta-03--verificación-final-antes-de-la-entrega), [09](09-Equipo-Roles-y-Contribuciones) |

**Lo que la IA no hizo en el Challenge 3:** no configuró la Raspberry Pi ni Ubidots y no ejecutó pruebas con el hardware. El cliente MQTT del ESP32 lo escribió primero el equipo (Ana María Cordero); la IA lo revisó y lo reorganizó el 09/11 (instrucción 26). El programa del gateway (`gateway.py`) lo escribió la IA el 09/11 (instrucción 27), a partir del diseño de 02e y 02c. Tampoco se inventaron resultados: donde falta un dato medido o un precio, la página lo dice explícitamente ("no registrado en esta entrega", "no cotizado").

---

## 4. Validación

### 4.1 Verificaciones automáticas ejecutadas durante la sesión del Challenge 2

La herramienta ejecutó estas comprobaciones en el computador del equipo. Se reportan como información; el equipo debe repetirlas (sección 4.3):

| Verificación | Resultado reportado |
|---|---|
| Compilación del firmware con `arduino-cli` y el core esp32 3.3.12, con todos los avisos activados | Compiló; 80 % de la flash y 19 % de la RAM |
| Pruebas unitarias de `fusion.cpp` en el computador | La primera sesión reportó 26 de 26. Al volver a ejecutarlas el 28/09/2026 se contaron 25 de 25; el número se corrigió en toda la wiki |
| Tablero probado en Chromium sin interfaz contra un servidor simulado | Sin errores de JavaScript; el botón de silenciar funciona |
| Renderizado de los diagramas Mermaid | Todos se generan sin errores |
| Enlaces internos de la wiki | Sin anclas rotas |
| Código fuente de la librería ESPAsyncWebServer | Los middlewares de seguridad se aplican también a `/events`; el envío de eventos es seguro entre tareas |

### 4.2 Verificaciones durante la sesión del Challenge 3

| Verificación | Resultado |
|---|---|
| Búsqueda de frases que contradicen el Challenge 3 ("no MQTT", "sin nube", "no Raspberry Pi") en todas las páginas | Corregidas en 01, 02a, 02c, 02e, 02f, 02g, 02h y 06. El 09/11 se actualizaron también 04 y 05 |
| Enlaces internos hacia secciones renumeradas (02c y 02e) | Se actualizaron en 02a, 02b, 02c, 02e, 02g y 08a |
| Errores de la IA detectados y corregidos | Una referencia a la "sección 6.2" de 02e que debía ser la 6.3; anclas rotas al renumerar 02e |
| Renderizado de los diagramas Mermaid de 02c y 02f | **No verificado:** no había un visor de Mermaid en el computador. Se revisa en GitHub después de subir los cambios (sección 4.3) |
| Valores que la IA no conoce | Precios, modelo de la Raspberry Pi y datos de la maqueta y de la red: la página indica que no se registraron, sin inventar valores. El canal de notificación lo definió el equipo (Telegram) |
| Pruebas citadas en la wiki (09/11) | Todos los identificadores de prueba citados en otras páginas existen en el protocolo: 57 en total |
| Diagrama de actividad del módulo de IA, corregido el 09/11 | **No verificado** en un visor de Mermaid; se revisa en la wiki publicada |
| Cliente MQTT del ESP32 (09/11) | **No compilado para el ESP32:** el computador no tiene `arduino-cli`. Se verificaron la sintaxis y los tipos de `mqtt_cliente.cpp` con encabezados sustitutos y se repitieron las 25 pruebas unitarias (25 de 25). Falta compilarlo en Arduino IDE y probarlo con el broker |
| Programa del gateway (09/11) | 19 pruebas de la lógica: 19 de 19 (24 de 24 el 10/11, con las de Telegram; ver [04, sección 1.2](04-Resultados-y-Analisis)). Además, una simulación de los flujos MQTT con una versión falsa de la librería: lectura a SQLite, alerta inmediata a Ubidots, orden de silenciar al ESP32, cola `pendientes` sin internet y reenvío al reconectar, nodo nuevo y pronóstico con plantilla. **No probado** contra Mosquitto, Ubidots ni Gemini reales: falta hacerlo en la Raspberry Pi |

### 4.3 Validación por el equipo

| Qué se revisa | Cómo | Responsable | Resultado |
|---|---|---|---|
| Que el diseño de 02c, 02e y 02f coincida con lo implementado en el gateway y en el ESP32 (temas, QoS, tablas, variables de Ubidots, parámetros del módulo de IA) | Comparar cada tabla con el código | Ana María Cordero | ✅ Ana ejecutó el código con el prototipo y el gateway funcionó en la Raspberry Pi en la reunión de verificación del 09/11 ([Acta 03](08c-Actas-de-Reunion#acta-03--verificación-final-antes-de-la-entrega)). Las mediciones formales no se registraron |
| Que los diagramas Mermaid se vean en GitHub | Abrir 02c y 02f en la wiki publicada | Laura Vanesa Reyes | No registrado antes de la entrega |
| Que las referencias [24] a [28] existan y digan lo que se cita | Buscar cada documento | Laura Vanesa Reyes | No registrado antes de la entrega |
| Que las afirmaciones técnicas se puedan explicar en la sustentación (FreeRTOS, MQTT y QoS, TLS, SQLite, regresión lineal, Gemini) | Ensayo de preguntas (T-12) | Ambas | No registrado antes de la entrega |
| Que el pronóstico y la recomendación funcionen y que la falla de Gemini no afecte la alarma | Pruebas IA-01 a IA-03 | Ana María Cordero | ✅ El gateway, con el módulo de IA, funcionó en la Raspberry Pi el 09/11 (Acta 03). La lógica del pronóstico y el uso de la plantilla cuando Gemini falla están cubiertos por las 24 pruebas de [04, sección 1.2](04-Resultados-y-Analisis); IA-01 a IA-03 no se registraron formalmente con el prototipo |
| Que las pruebas del Challenge 2 sigan pasando (compilación y 25 pruebas unitarias) | Repetir los comandos de [08a](08a-Anexos) | Ana María Cordero | No registrado antes de la entrega |

---

## Navegación

- ⬅️ [Equipo: Roles y Contribuciones](09-Equipo-Roles-y-Contribuciones)
- 🏠 [Home](Home)
