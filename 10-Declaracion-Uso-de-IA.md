# Declaración de Uso de Inteligencia Artificial

> Sección obligatoria según el enunciado del Challenge 2: (1) qué IA se consultó, (2) el enlace a la conversación o las instrucciones exactas enviadas, y (3) cómo el equipo validó las respuestas y cómo se aplicaron a la solución.

---

## 1. Herramientas de IA consultadas

| Herramienta | Proveedor | Modelo | Forma de uso | Fecha |
|---|---|---|---|---|
| Claude Code (asistente en terminal) | Anthropic | Claude Opus 5.5 | Leyó los archivos del proyecto (wiki, firmware del Challenge 1, rúbrica, enunciado, artículo de referencia), propuso cambios, redactó páginas, escribió el firmware y ejecutó verificaciones en el computador del equipo | 22/09/2026 |
| Claude Code (segunda sesión) | Anthropic | Claude Opus 5.5 | Revisó la coherencia entre la wiki y el firmware, ejecutó las pruebas unitarias, preparó la guía y la lista de chequeo del protocolo de pruebas, subió el firmware al repositorio, hizo la presentación y el guion del video, y corrigió la wiki | 28/09/2026 |
| [PENDIENTE: otras IA usadas en el Challenge 1 o en el 2, por ejemplo para la redacción inicial de la wiki o las pautas de diseño] | | | | |

---

## 2. Conversación e instrucciones enviadas

La sesión se realizó en Claude Code, una herramienta de línea de comandos que no genera un enlace público. La transcripción completa se exportó con el comando `/export` y está en [PENDIENTE: ruta del archivo exportado en el repositorio o en los anexos].

Instrucciones enviadas a la IA, transcritas textualmente y en orden:

| # | Instrucción del equipo |
|---|---|
| 1 | "De acuerdo a @T4-Rubricas_Entrega-CHx_IoT_20262v1.xlsx ayudame a revisar los cambios que hay que hacer en la wiki para que cumpla con la rubrica" |
| 2 | "Teniendo en cuenta los siguientes archivos para la segunda entrega @Rubricas_Entrega-CHx_IoT_20262v1.xlsx @"7. Teran_Aranda_2017c.pdf" @Enunciado_Chx_2_IoT_262.pdf ayudame a verficar que cosas nuevas hay que agregar a la wiki, que modificaciones se hacen a lo existente y pasos a seguir" |
| 3 | "empecemos por los borradores" |
| 4 | "primero la correccion de las paginas existentes" |
| 5 | "sigamos con el firmware" |
| … | [PENDIENTE: instrucciones de la primera sesión posteriores a la 5, si las hay] |
| 6 | "podrias ayudarme a verificar que @IoT.wiki/ y tambien firmware?" |
| 7 | "quiero hacer las pruebas manualmente, dime que tengo que hacer para hacerlo" |
| 8 | "si" (respuesta a la oferta de una lista de chequeo para las pruebas) |
| 9 | "todo funiciono perfecto, podrias subirlo al repo?" |
| 10 | "como se registran los resultados de las pruebas?" |
| 11 | "hazme un guion y una ppt para el video de la sustentacion" |
| 12 | "que hace falta de la wiki?" |
| 13 | "vinculo del video: https://youtu.be/eUURwKq-KeM rol vane; diseño y documentacion ana implementacion y pruebas" |
| 14 | "si" (respuesta a la oferta de corregir las inconsistencias entre la wiki y el código) |

---

## 3. Qué produjo la IA y cómo se usó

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

---

## 4. Validación

### 4.1 Verificaciones automáticas ejecutadas durante la sesión

La herramienta ejecutó estas comprobaciones en el computador del equipo. Se reportan como información; el equipo debe repetirlas (sección 4.2):

| Verificación | Resultado reportado |
|---|---|
| Compilación del firmware con `arduino-cli` y el core esp32 3.3.12, con todos los avisos activados | Compiló; 80 % de la flash y 19 % de la RAM |
| 26 pruebas unitarias de `fusion.cpp` en el computador | 26 de 26 superadas |
| Tablero probado en Chromium sin interfaz contra un servidor simulado | Sin errores de JavaScript; el botón de silenciar funciona |
| Renderizado de los diagramas Mermaid | Todos se generan sin errores |
| Enlaces internos de la wiki | Sin anclas rotas |
| Código fuente de la librería ESPAsyncWebServer | Los middlewares de seguridad se aplican también a `/events`; el envío de eventos es seguro entre tareas |

Estas verificaciones **no** reemplazan las pruebas con el hardware real.

### 4.2 Validación realizada por el equipo

[PENDIENTE: completar con lo que el equipo verificó realmente. Sugerencias:]

| Qué se validó | Cómo | Resultado |
|---|---|---|
| Fórmulas de riesgo y evaporación | Cálculo a mano de los escenarios C-03a a C-03e y del ejemplo de 02c | |
| Datos de hojas de datos (rangos y precisión de los sensores, ADC2 con Wi-Fi) | Consulta directa de las hojas de datos [6]–[9], [14] | |
| Existencia y datos de cada referencia IEEE | Búsqueda de cada referencia en su fuente original | |
| Firmware | Compilación propia, carga en el ESP32 y ejecución del protocolo de pruebas | |
| Coherencia entre wiki y código | Revisión de constantes y nombres | |
| Comprensión del diseño | Cada integrante puede explicar la ISR, la fusión, la máquina de estados y la seguridad sin apoyo de la IA | |
| Afirmaciones no verificadas | [Listar lo que se corrigió o descartó de las respuestas de la IA] | |

---

## Navegación

- ⬅️ [Equipo: Roles y Contribuciones](09-Equipo-Roles-y-Contribuciones)
- 🏠 [Home](Home)
