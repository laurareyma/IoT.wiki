# Equipo: Roles y Contribuciones

> Sección 9 de la documentación. El enunciado pide presentar de forma clara el rol, las actividades y las contribuciones de cada integrante. Ver también: [Actas de reunión](08c-Actas-de-Reunion), [Declaración de Uso de IA](10-Declaracion-Uso-de-IA).

---

## 1. Integrantes y roles

| Integrante | Rol | Responsabilidades en el Challenge 3 |
|---|---|---|
| Laura Vanesa Reyes Martínez | Diseño y documentación | Diseñar la arquitectura de tres capas, el módulo de IA, el esquemático y los diagramas UML; corregir y actualizar la wiki; redactar las actas |
| Ana María Cordero Escobar | Implementación, gateway y pruebas | Configurar la Raspberry Pi y Mosquitto; programar el cliente MQTT del ESP32 y el programa del gateway (SQLite y envío a Ubidots); armar el tablero global; ejecutar y registrar el protocolo de pruebas |

La división se acordó en la decisión D-03 del [Acta 01](08c-Actas-de-Reunion#acta-01--inicio-del-challenge-3).

---

## 2. Contribuciones por entregable — Challenge 3

**R** = responsable principal; **A** = apoyo. La columna *Evidencia* indica la tarea del acta donde se asignó y dónde se puede verificar el resultado.

| Entregable | Laura Vanesa Reyes | Ana María Cordero | Evidencia |
|---|---|---|---|
| Configuración de la Raspberry Pi y del broker Mosquitto | | R | T-01 · [02e, sección 5](02e-Tablero-Web-y-Seguridad#5-gateway-sqlite-procesamiento-y-envío-a-la-nube) |
| Cliente MQTT en el firmware del ESP32 (`TareaMQTT`) | | R | T-02 · repositorio del firmware |
| Programa del gateway: SQLite, procesamiento y envío a Ubidots | | R | T-03 · repositorio del gateway |
| Tablero global en Ubidots con acceso restringido | | R | T-04 · [02e, sección 7](02e-Tablero-Web-y-Seguridad#7-tablero-global-ubidots) |
| Corrección de las páginas que contradecían el Challenge 3 (Home, 01, 02a, 02e, 02g, 02h, 06) | R | | T-05 · historial de la wiki |
| Arquitectura, diagrama de bloques y diagramas UML (02c, 02f) | R | | T-06 · [02c](02c-Arquitectura-y-Logica-de-Fusion), [02f](02f-Diagramas-UML) |
| Esquemático de interconexión (02d, 08b) | R | | T-07 · [02d](02d-Esquematico-ESP32), [08b](08b-Esquematicos-Completos) |
| Diseño del módulo de IA | R | | T-09 · [02c, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial) |
| Implementación del módulo de IA en el gateway | _completar_ | _completar_ | _completar_ |
| Ejecución y registro del protocolo de pruebas | | R | T-10 · [04](04-Resultados-y-Analisis), [05](05-Autoevaluacion-Protocolo-de-Pruebas) |
| Cierre de la documentación: etiquetas pendientes, roles y declaración de IA | R | | T-08 · esta página, [10](10-Declaracion-Uso-de-IA) |
| Actas de reunión | R | | D-05 · [08c](08c-Actas-de-Reunion) |
| Video de validación | R | R | T-11 · [Home](Home) |
| Preparación de la sustentación | R | R | T-12 |
| Entrega en Teams | _completar_ | _completar_ | T-13 |

> Las casillas vacías se marcan con **A** donde una integrante apoyó a la otra.

---

## 3. Contribuciones por entregable — Challenges 1 y 2

| Entregable | Laura Vanesa Reyes | Ana María Cordero |
|---|---|---|
| Análisis del problema y restricciones | _completar_ | _completar_ |
| Selección de sensores y lista de materiales | _completar_ | _completar_ |
| Lógica de fusión: umbrales, pesos y justificación | _completar_ | _completar_ |
| Montaje del hardware | _completar_ | _completar_ |
| Firmware: medición con ISR/FreeRTOS | _completar_ | _completar_ |
| Firmware: servidor web y seguridad | _completar_ | _completar_ |
| Tablero de control local | _completar_ | _completar_ |
| Modelo de negocio | _completar_ | _completar_ |
| Referencias IEEE | _completar_ | _completar_ |
| Video de validación del Challenge 2 | _completar_ | _completar_ |

El historial de la wiki muestra ediciones de las dos integrantes en las páginas 02a, 02b, 02c y 02d durante el Challenge 1 (24/08/2026).

---

## 4. Registro de actividades — Challenge 3

| Fecha | Integrante | Actividad | Horas | Evidencia |
|---|---|---|---|---|
| 03/11/2026 | Ambas | Reunión de inicio del Challenge 3: revisión del enunciado y de la retroalimentación, reparto de tareas | _completar_ | [Acta 01](08c-Actas-de-Reunion#acta-01--inicio-del-challenge-3) |
| 03/11/2026 | Laura | Auditoría de la wiki frente al enunciado; nuevo resumen y abstract (01), Home, modelo de negocio (02h), referencias (07) y actas (08c) | _completar_ | Historial de la wiki |
| 03/11 – 06/11/2026 | Ana | Configuración de la Raspberry Pi; código del cliente MQTT y del gateway | _completar_ | [Acta 02](08c-Actas-de-Reunion#acta-02--seguimiento-del-avance) |
| 06/11/2026 | Laura | Conclusiones, retos y trabajo futuro (06) | _completar_ | Historial de la wiki |
| 06/11/2026 | Ambas | Reunión virtual de seguimiento | _completar_ | [Acta 02](08c-Actas-de-Reunion#acta-02--seguimiento-del-avance) |
| 07/11/2026 | Laura | Problema y restricciones (02a), tableros, MQTT y seguridad (02e), estándares (02g), arquitectura y módulo de IA (02c), diagramas UML (02f), roles (09) | _completar_ | Historial de la wiki |
| 07/11/2026 | Ana | Conexión entre el ESP32 y la Raspberry Pi (T-14) | _completar_ | _completar_ |

La redacción de varias páginas de la wiki se hizo con apoyo de una herramienta de IA; el detalle de qué se hizo con ella y cómo se validó está en la [Declaración de Uso de IA](10-Declaracion-Uso-de-IA).

---

## 5. Autoevaluación y coevaluación

Escala de 1 (muy bajo) a 5 (excelente).

| Evaluado | Evaluado por | Cumplimiento de tareas (1–5) | Calidad (1–5) | Comunicación (1–5) | Comentario |
|---|---|---|---|---|---|
| Laura Vanesa Reyes | Ana María Cordero | | | | |
| Ana María Cordero | Laura Vanesa Reyes | | | | |
| Laura Vanesa Reyes | Ella misma | | | | |
| Ana María Cordero | Ella misma | | | | |

---

## Navegación

- ⬅️ [Actas de Reunión](08c-Actas-de-Reunion)
- ➡️ [Declaración de Uso de IA](10-Declaracion-Uso-de-IA)
- 🏠 [Home](Home)
