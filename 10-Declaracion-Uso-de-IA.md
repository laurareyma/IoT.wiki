# Declaración de Uso de Inteligencia Artificial

> Sección obligatoria según los enunciados de los Challenges 2 y 3: (1) qué IA se consultó, (2) el enlace a la conversación o las instrucciones exactas enviadas, y (3) cómo el equipo validó las respuestas y cómo se aplicaron a la solución.

---

## 1. Herramientas de IA consultadas

| Herramienta | Proveedor | Modelo | Forma de uso | Fecha |
|---|---|---|---|---|
| Claude Code (asistente en terminal) | Anthropic | Claude Opus 5.5 | Leyó los archivos del proyecto (wiki, firmware del Challenge 1, rúbrica, enunciado, artículo de referencia), propuso cambios, redactó páginas, escribió el firmware y ejecutó verificaciones en el computador del equipo | 22/09/2026 |
| Claude Code (segunda sesión) | Anthropic | Claude Opus 5.5 | Revisó la coherencia entre la wiki y el firmware, ejecutó las pruebas unitarias, preparó la guía y la lista de chequeo del protocolo de pruebas, subió el firmware al repositorio, hizo la presentación y el guion del video, y corrigió la wiki | 28/09/2026 |
| Claude Code (sesión del Challenge 3) | Anthropic | Claude Opus 5.5 | Auditó la wiki frente al enunciado del Challenge 3, redactó las actas a partir de la información del equipo, reescribió las páginas que contradecían el nuevo enunciado y propuso el diseño del gateway, la comunicación MQTT, la seguridad y el módulo de IA | 03/11/2026 – 07/11/2026 |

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
| … | _completar: instrucciones de la primera sesión posteriores a la 5, si las hay_ |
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

**Lo que la IA no hizo en el Challenge 3:** no escribió el código del gateway ni el cliente MQTT del ESP32, no configuró la Raspberry Pi y no ejecutó pruebas con el hardware. Tampoco se inventaron resultados: donde falta un dato medido o un precio, la página lo marca para que el equipo lo complete.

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
| Búsqueda de frases que contradicen el Challenge 3 ("no MQTT", "sin nube", "no Raspberry Pi") en todas las páginas | Corregidas en 01, 02a, 02c, 02e, 02f, 02g, 02h y 06. Quedan en 04 y 05, que se actualizan con los resultados de las pruebas |
| Enlaces internos hacia secciones renumeradas (02c y 02e) | Se actualizaron en 02a, 02b, 02c, 02e, 02g y 08a |
| Errores de la IA detectados y corregidos | Una referencia a la "sección 6.2" de 02e que debía ser la 6.3; anclas rotas al renumerar 02e |
| Renderizado de los diagramas Mermaid de 02c y 02f | **No verificado:** no había un visor de Mermaid en el computador. Se revisa en GitHub después de subir los cambios (sección 4.3) |
| Valores que la IA no conoce | Se dejaron marcados para el equipo: precios, modelo de la Raspberry Pi, canal de notificación del tablero global, resultados de pruebas |

### 4.3 Validación por el equipo

| Qué se revisa | Cómo | Responsable | Resultado |
|---|---|---|---|
| Que el diseño de 02c, 02e y 02f coincida con lo implementado en el gateway y en el ESP32 (temas, QoS, tablas, variables de Ubidots, parámetros del módulo de IA) | Comparar cada tabla con el código | Ana María Cordero | _completar_ |
| Que los diagramas Mermaid se vean en GitHub | Abrir 02c y 02f en la wiki publicada | Laura Vanesa Reyes | _completar_ |
| Que las referencias [24] a [28] existan y digan lo que se cita | Buscar cada documento | Laura Vanesa Reyes | _completar_ |
| Que las afirmaciones técnicas se puedan explicar en la sustentación (FreeRTOS, MQTT y QoS, TLS, SQLite, regresión lineal, Gemini) | Ensayo de preguntas (T-12) | Ambas | _completar_ |
| Que el pronóstico y la recomendación funcionen y que la falla de Gemini no afecte la alarma | Pruebas IA-01 a IA-03 | Ana María Cordero | _completar_ |
| Que las pruebas del Challenge 2 sigan pasando (compilación y 25 pruebas unitarias) | Repetir los comandos de [08a](08a-Anexos) | Ana María Cordero | _completar_ |

---

## Navegación

- ⬅️ [Equipo: Roles y Contribuciones](09-Equipo-Roles-y-Contribuciones)
- 🏠 [Home](Home)
