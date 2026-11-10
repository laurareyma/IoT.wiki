# Actas de Reunión

> Anexo de la sección 8. Ver también: [Anexos](08a-Anexos), [Equipo: Roles y Contribuciones](09-Equipo-Roles-y-Contribuciones).

Cada acta registra los asistentes, los temas tratados, las decisiones, las tareas con responsable y fecha, y la evaluación de lo acordado en la reunión anterior.

| # | Fecha | Tema principal |
|---|---|---|
| 01 | 03/11/2026 | [Inicio del Challenge 3](#acta-01--inicio-del-challenge-3) |
| 02 | 06/11/2026 | [Seguimiento del avance](#acta-02--seguimiento-del-avance) |
| 03 | 09/11/2026 | [Verificación final antes de la entrega](#acta-03--verificación-final-antes-de-la-entrega) |

---

## Acta 01 — Inicio del Challenge 3

| Campo | Detalle |
|---|---|
| **Fecha** | 03/11/2026 |
| **Hora** | 13:00 |
| **Lugar / medio** | Universidad de La Sabana |
| **Asistentes** | Laura Vanesa Reyes Martínez, Ana María Cordero Escobar |
| **Redactó** | Laura Vanesa Reyes Martínez |

### 1. Objetivo de la reunión

Revisar el enunciado del Challenge 3 y la retroalimentación del Challenge 2, definir el alcance que tendrá la nueva entrega del challenge y repartir las tareas antes de la entrega de la documentación (09/11/2026) y la sustentación (10/11/2026).

### 2. Temas tratados

1. **Cambios del enunciado frente al Challenge 2.** Ahora es obligatorio lo que antes estaba prohibido:
   - Raspberry Pi como gateway IoT.
   - Comunicación MQTT del ESP32 al gateway (broker Mosquitto) y del gateway a la nube.
   - Base de datos local SQLite en el gateway, antes de transmitir a la nube.
   - Tablero global en una plataforma IoT en la nube (Ubidots), consultable desde cualquier parte de Colombia y solo por usuarios autorizados.
   - Módulo de inteligencia artificial para predicción, detección de anomalías o recomendación.
   
   Se mantienen la medición con ISR/FreeRTOS, la lógica de fusión, la alarma in situ y el tablero local embebido en el ESP32.
2. **Retroalimentación del Challenge 2 (nota 3.92).** Observaciones del docente:
   - faltó el esquemático de interconexión;
   - no hubo un elemento diferenciador; se sugiere una carcasa IP67;
   - quedaron etiquetas `[PENDIENTE]` en la wiki;
   - no se adjuntaron actas de reunión;
   - la tabla de roles y contribuciones quedó incompleta;
   - en el video no aparecieron todos los integrantes con cámara encendida;
   - en la sustentación faltó dominio técnico sobre FreeRTOS, mDNS, la exclusión de la presión en la evaporación, las pruebas unitarias y las cifras de memoria del firmware.
3. **Estado de la wiki.** Unas ocho páginas afirman que no se usan Raspberry Pi, MQTT ni nube; hay que corregirlas. Quedan 40 etiquetas `[PENDIENTE]`. El protocolo de 40 pruebas con hardware no se ejecutó en el Challenge 2.
4. **Recursos.** Ya se cuenta con la Raspberry Pi.

### 3. Decisiones

| # | Decisión |
|---|---|
| D-01 | Se conserva el nodo ESP32 del Challenge 2 y se le agrega un cliente MQTT. La alarma local y el tablero embebido siguen funcionando aunque falle la red |
| D-02 | La Raspberry Pi actúa como gateway: Mosquitto como broker local, SQLite como base de datos y reenvío por MQTT a Ubidots, como recomienda el enunciado |
| D-03 | La división de responsabilidades es: **Ana María Cordero** se encarga de la Raspberry Pi y su integración; **Laura Vanesa Reyes** se encarga de las correcciones y la actualización de la wiki |
| D-04 | Todas las observaciones del Challenge 2 se corrigen en esta entrega, incluida la eliminación de todas las etiquetas `[PENDIENTE]` |
| D-05 | Se lleva un acta por cada reunión del equipo en esta página |

### 4. Temas por definir

| Tema | Opciones | Fecha límite |
|---|---|---|
| Función del módulo de IA | Predicción del tiempo hasta desabastecimiento, detección de anomalías o recomendación de racionamiento | 05/11/2026 |
| Dónde corre la IA | En el gateway, llamando a una API de IA generativa (Gemini, ChatGPT u otra) con datos de SQLite | 05/11/2026|
| Silenciar la alarma desde Ubidots | Comando por MQTT de Ubidots al gateway y del gateway al ESP32 | 06/11/2026 |
| Validación de componentes con el docente | Confirmar la Raspberry Pi y los sensores, como pide la restricción 1 | 03/11/2026|

### 5. Tareas asignadas

| # | Tarea | Responsable | Fecha de entrega |
|---|---|---|---|
| T-01 | Configurar la Raspberry Pi: sistema operativo, red y broker Mosquitto | Ana María Cordero | 03/11/2026|
| T-02 | Agregar el cliente MQTT al firmware del ESP32 (publicar lecturas y recibir la orden de silenciar) | Ana María Cordero | Sin fecha fijada |
| T-03 | Programa del gateway: suscripción MQTT, almacenamiento en SQLite y reenvío a Ubidots | Ana María Cordero | Sin fecha fijada |
| T-04 | Tablero en Ubidots con acceso restringido a usuarios autorizados | Ana María Cordero | Sin fecha fijada |
| T-05 | Corregir las páginas que contradicen el Challenge 3 (Home, 01, 02a, 02e, 02f, 02g, 02h, 06) | Laura Vanesa Reyes | 03/11/2026 |
| T-06 | Actualizar arquitectura, diagrama de bloques y UML con el gateway, la nube y la IA (02c, 02f) | Laura Vanesa Reyes | 04/11/2026 |
| T-07 | Esquemático de interconexión completo (02d, 08b) | Laura Vanesa Reyes | 04/11/2026 |
| T-08 | Eliminar las etiquetas `[PENDIENTE]`, completar la tabla de roles (09) y la declaración de IA (10) | Laura Vanesa Reyes | 07/11/2026 |
| T-09 | Módulo de IA | Laura Vanesa Reyes | 05/11/2026 |
| T-10 | Ejecutar y registrar el protocolo de pruebas | Ana María Cordero | 07/11/2026 |
| T-11 | Grabar el video de validación (máx. 5 min, ambas con cámara encendida) | Ambas | 08/11/2026 |
| T-12 | Ensayar la sustentación (pitch de 3 min y preguntas sobre los temas observados) | Ambas | 09/11/2026 |
| T-13 | Entregar en Teams el enlace de la wiki, el video y el .zip | Laura Vanesa Reyes (D-11) | 09/11/2026 |

### 6. Evaluación de lo acordado en la reunión anterior

No hay acta previa registrada. Se toma como referencia lo pendiente al cierre del Challenge 2:

| Compromiso pendiente | Estado | Acción |
|---|---|---|
| Ejecutar el protocolo de pruebas con hardware | No cumplido | T-10 |
| Esquemático de interconexión | No cumplido | T-07 |
| Actas de reunión | No cumplido | D-05; esta acta |
| Tabla de roles y contribuciones | Incompleto | T-08 |
| Eliminar etiquetas `[PENDIENTE]` | Incompleto | T-08 |

### 7. Próxima reunión

| Fecha | Tema previsto |
|---|---|
| 05/11/2026 | Revisión del avance del gateway y de la wiki; definición del módulo de IA |

---

## Acta 02 — Seguimiento del avance

| Campo | Detalle |
|---|---|
| **Fecha** | 06/11/2026 |
| **Hora** | No registrada |
| **Lugar / medio** | Virtual |
| **Asistentes** | Laura Vanesa Reyes Martínez, Ana María Cordero Escobar |
| **Redactó** | Laura Vanesa Reyes Martínez |

### 1. Objetivo de la reunión

Revisar el avance de cada integrante frente a las tareas del [Acta 01](#acta-01--inicio-del-challenge-3) y ajustar el plan para la entrega del 09/11/2026. La reunión prevista para el 05/11 se hizo el 06/11.

### 2. Temas tratados

1. **Avance del gateway (Ana).** El código ya está escrito, pero todavía no se logra la conexión entre el prototipo (ESP32) y la Raspberry Pi. Sin esa conexión no se pueden probar la publicación MQTT, el almacenamiento en SQLite ni el envío a Ubidots.
2. **Avance de la wiki (Laura).** Ya se corrigieron las páginas que contradecían el Challenge 3: Home, Resumen General (01), Problema y Restricciones (02a), Tableros, MQTT y Seguridad (02e), Estándares y Criterios de Diseño (02g), Modelo de Negocio (02h) y Conclusiones (06). Quedan la arquitectura (02c), el UML (02f), el esquemático y el cierre de la documentación.
3. **Riesgo para la entrega.** Las pruebas (T-10) y el video (T-11) dependen de que el ESP32 se comunique con el gateway.

### 3. Decisiones

| # | Decisión |
|---|---|
| D-06 | Módulo de IA: pronóstico de las horas que faltan para llegar al nivel crítico, calculado con el histórico de SQLite, y recomendación de racionamiento redactada con Gemini. Corre en el gateway y no controla la alarma |
| D-07 | La alarma física se puede silenciar desde los dos tableros: el local (ESP32) y el global (Ubidots, a través del gateway) |
| D-08 | La prioridad del equipo es lograr la conexión ESP32 ↔ Raspberry Pi, porque bloquea las pruebas y el video |

### 4. Temas por definir

| Tema | Estado |
|---|---|
| Función del módulo de IA y dónde corre | Resuelto (D-06) |
| Silenciar la alarma desde Ubidots | Resuelto (D-07) |
| Validación de componentes con el docente | No se trató en esta reunión |
| Canal de notificación del tablero global (correo electrónico o Telegram) | Por definir en la reunión. **Definido el 09/11/2026: Telegram.** Como el plan de Ubidots no ofrece esa acción, el aviso lo envía el gateway ([02e, sección 8.1](02e-Tablero-Web-y-Seguridad#81-notificaciones)) |

### 5. Tareas asignadas

| # | Tarea | Responsable | Fecha de entrega |
|---|---|---|---|
| T-14 | Resolver la conexión entre el ESP32 y el broker Mosquitto de la Raspberry Pi | Ana María Cordero | 07/11/2026 |
| T-06 | Terminar arquitectura (02c) y UML (02f), incluido el diseño del módulo de IA | Laura Vanesa Reyes | 07/11/2026 (nueva fecha) |
| T-07 | Esquemático de interconexión (02d, 08b) | Laura Vanesa Reyes | Sin fecha nueva |
| T-10 | Ejecutar y registrar el protocolo de pruebas, una vez resuelta la T-14 | Ana María Cordero | Sin fecha nueva |

Las demás tareas del Acta 01 mantienen su responsable y su fecha.

### 6. Evaluación de lo acordado en la reunión anterior

| # | Tarea | Estado al 06/11 | Observación |
|---|---|---|---|
| T-01 | Configurar la Raspberry Pi y Mosquitto | En curso | Falta la conexión con el ESP32 (T-14) |
| T-02 | Cliente MQTT en el firmware | Código escrito, sin probar | Depende de la T-14 |
| T-03 | Programa del gateway | Código escrito, sin probar | Depende de la T-14 |
| T-04 | Tablero en Ubidots | Sin registro en esta reunión | |
| T-05 | Corregir las páginas que contradicen el Challenge 3 | Cumplida | 02f pasa a la T-06 |
| T-06 | Arquitectura y UML | Atrasada (fecha original 04/11) | Nueva fecha 07/11 |
| T-07 | Esquemático de interconexión | Atrasada (fecha original 04/11) | |
| T-09 | Módulo de IA | Función definida (D-06) | Falta documentarla en 02c |

### 7. Próxima reunión

| Fecha | Tema previsto |
|---|---|
| 09/11/2026 ([Acta 03](#acta-03--verificación-final-antes-de-la-entrega)) | Verificar la conexión ESP32 ↔ gateway, revisar los resultados de las pruebas y preparar el video |

---

## Acta 03 — Verificación final antes de la entrega

| Campo | Detalle |
|---|---|
| **Fecha** | 09/11/2026 |
| **Hora** | No registrada |
| **Lugar / medio** | Virtual |
| **Asistentes** | Laura Vanesa Reyes Martínez, Ana María Cordero Escobar |
| **Redactó** | Laura Vanesa Reyes Martínez |

### 1. Objetivo de la reunión

Última reunión de seguimiento: verificar que todo el sistema esté funcionando (nodo ESP32, gateway, Ubidots, módulo de IA y avisos) antes de la entrega de la documentación y de la sustentación.

### 2. Temas tratados

1. **Implementación con el prototipo (Ana).** Revisión del código del ESP32 y del gateway en la Raspberry Pi: cliente MQTT (`TareaMQTT`), `gateway.py` con SQLite, envío a Ubidots, módulo de IA y orden de silenciar.
2. **Documentación (Laura).** Estado de la wiki: diagramas UML alineados con el código, protocolo de pruebas del Challenge 3, guía de configuración de Ubidots y declaración de uso de IA.
3. **Notificaciones.** El plan de Ubidots del equipo no ofrece la acción Telegram en sus eventos.
4. **Entrega.** La entrega en Teams se aplazó hasta las 6:00 del 10/11/2026.

### 3. Decisiones

| # | Decisión |
|---|---|
| D-09 | Canal de notificación del tablero global: **Telegram** |
| D-10 | Como Ubidots no ofrece la acción Telegram en el plan del equipo, el aviso lo envía el gateway con un bot propio ([02e, sección 8.1](02e-Tablero-Web-y-Seguridad#81-notificaciones)) |
| D-11 | Laura Vanesa Reyes hace la entrega en Teams (wiki, video y .zip) |

### 4. Tareas asignadas

| # | Tarea | Responsable | Fecha de entrega |
|---|---|---|---|
| T-13 | Entregar en Teams el enlace de la wiki, el video y el .zip | Laura Vanesa Reyes | 10/11/2026, 6:00 |
| T-12 | Sustentación: pitch de 3 min y preguntas | Ambas | 10/11/2026 |

### 5. Evaluación de lo acordado en la reunión anterior

| # | Tarea | Estado al 09/11 | Observación |
|---|---|---|---|
| T-02 | Cliente MQTT en el firmware | Código en el repositorio | [`firmware/monitor_hidrico/mqtt_cliente.cpp`](https://github.com/laurareyma/IoT/blob/main/firmware/monitor_hidrico/mqtt_cliente.cpp) |
| T-03 | Programa del gateway | Código en el repositorio, con 24 pruebas de la lógica | [`gateway/`](https://github.com/laurareyma/IoT/tree/main/gateway) · [04, sección 1.2](04-Resultados-y-Analisis) |
| T-06 | Arquitectura y UML | Cumplida | [02c](02c-Arquitectura-y-Logica-de-Fusion), [02f](02f-Diagramas-UML) |
| T-08 | Etiquetas pendientes, roles y declaración de IA | Cumplida | [09](09-Equipo-Roles-y-Contribuciones), [10](10-Declaracion-Uso-de-IA) |
| T-10 / T-14 | Pruebas con el prototipo y conexión ESP32 ↔ Raspberry Pi | Verificado en esta reunión: el gateway funcionó en la Raspberry Pi con el prototipo | Las mediciones formales no alcanzaron a registrarse en la wiki ([04](04-Resultados-y-Analisis)) |

---

## Navegación

- ⬅️ [Esquemáticos Completos](08b-Esquematicos-Completos)
- ➡️ [Equipo: Roles y Contribuciones](09-Equipo-Roles-y-Contribuciones)
- 🏠 [Home](Home)
