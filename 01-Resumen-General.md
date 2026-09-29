# Resumen General

> Sección 1 de la documentación. Ver también: [Home](Home), [Problema y Restricciones](02a-Problema-y-Restricciones).

---

## Resumen

El Fenómeno de El Niño 2026 redujo las lluvias en las cuencas altas de Cundinamarca y aumentó la evaporación, y la CAR identificó 20 municipios en riesgo extremo de desabastecimiento [1], [2]. En los tanques de acueductos veredales y en los reservorios comunitarios de Sabana Centro, el nivel del agua se revisa a mano. Por eso un descenso acelerado puede pasar inadvertido hasta que el agua se acaba.

Este proyecto presenta un nodo IoT basado en ESP32 que mide el nivel del agua (HC-SR04), la temperatura y la humedad (DHT22), la presión (BMP280) y la radiación relativa (LDR). La medición se ejecuta en una tarea FreeRTOS activada por la interrupción de un timer. Una lógica de fusión combina tres señales en un índice de riesgo:

- el nivel normalizado,
- la tasa de descenso en una ventana móvil,
- un índice de evaporación potencial inspirado en Hargreaves y FAO-56.

La alerta requiere que el riesgo supere el umbral durante tres muestras seguidas, y se desactiva con histéresis. Así, un día caluroso con el tanque lleno o una lectura aislada no generan falsas alarmas.

El nodo avisa por dos vías. En el sitio usa un LCD, un semáforo de LEDs y un buzzer, que funcionan aunque no haya red. A distancia ofrece un tablero web alojado en el propio ESP32 y accesible solo desde la WLAN de la alcaldía, con autenticación Digest y filtro de IP. En el tablero las autoridades ven los valores actuales y el histórico, reciben notificaciones, conocen la causa probable del descenso (fuga o evaporación) y pueden silenciar la alarma física.

El prototipo quedó armado y en funcionamiento. La lógica de fusión y la máquina de estados de la alarma se verificaron con 25 pruebas unitarias, todas superadas. El protocolo de 40 pruebas con el hardware quedó diseñado, con criterios de aceptación definidos, pero no se alcanzó a ejecutar antes de la entrega; es el primer paso del trabajo futuro.

**Palabras clave:** Internet de las Cosas, ESP32, FreeRTOS, lógica de fusión, monitoreo hídrico, servidor web embebido, alerta temprana.

## Abstract

The 2026 El Niño event reduced rainfall in the upper basins of Cundinamarca, Colombia, and increased evaporation. The regional environmental authority (CAR) identified 20 municipalities at extreme risk of water shortage [1], [2]. In the community water tanks and reservoirs of Sabana Centro, water levels are checked by hand, so an accelerated drop can go unnoticed until the supply runs out.

This project presents an ESP32-based IoT node that measures water level (HC-SR04), temperature and humidity (DHT22), pressure (BMP280) and relative solar radiation (LDR). Sampling runs in a FreeRTOS task triggered by a hardware-timer interrupt. A fusion logic combines three signals into a risk index:

- the normalized water level,
- the level drop rate over a moving window,
- a potential evaporation index inspired by Hargreaves and FAO-56.

The alarm fires only when the risk stays above the threshold for three consecutive samples, and it clears with hysteresis. As a result, a hot day with a full tank or a single noisy reading does not trigger false alarms.

The node alerts in two ways. On site, an LCD, a traffic-light LED indicator and a buzzer keep working even without a network. Remotely, a web dashboard hosted on the ESP32 itself is reachable only from the municipal WLAN, with Digest authentication and IP filtering. The dashboard shows current values and recent history, sends notifications, identifies the likely cause of the drop (leak or evaporation), and lets authorities silence the physical alarm.

The prototype is assembled and running. The fusion logic and the alarm state machine were verified with 25 unit tests, all passed. A 40-test hardware protocol with predefined acceptance criteria was designed but could not be executed before the deadline; running it is the first item of future work.

**Keywords:** Internet of Things, ESP32, FreeRTOS, sensor fusion, water monitoring, embedded web server, early warning.

---

## 1. Motivación

El desabastecimiento de agua potable es uno de los escenarios de riesgo de mayor impacto para la región metropolitana de Bogotá [3]. Las redes institucionales de monitoreo miden cuencas y embalses, pero no llegan a cada tanque comunitario, que es donde la comunidad siente primero la escasez. Hace falta una herramienta local que cruce variables atmosféricas y niveles de agua al mismo tiempo, y que avise tanto a quien está en el sitio como a la autoridad que debe decidir racionamientos.

## 2. Justificación

- **Anticipación:** una tasa de descenso anómala, sobre todo bajo calor extremo, da horas o días de ventaja frente a la revisión manual.
- **Menos falsas alarmas:** combinar nivel, tasa y evaporación evita alertar por condiciones que en época seca son normales. Una comunidad que recibe falsas alarmas deja de creer en ellas.
- **Independencia de la red:** la alerta física funciona sin conectividad; el tablero es un complemento, no un punto único de falla.
- **Bajo costo y replicable:** 101.100 COP en sensores y actuadores, con toda la configuración del punto en un solo archivo.

## 3. Objetivos

**General:** desarrollar un prototipo funcional de un sistema IoT de bajo costo que monitoree la disponibilidad de agua en puntos críticos de Sabana Centro y alerte a la comunidad y a las autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

**Específicos:**

1. Medir el nivel del agua y las variables meteorológicas asociadas a la evaporación potencial, con la medición ejecutada en una ISR o un hilo independiente.
2. Diseñar una lógica de fusión, con umbrales y pesos justificados, que distinga un descenso normal de uno peligroso.
3. Emitir alertas in situ que no dependan de la red.
4. Implementar un tablero de control en un servidor web embebido, con acceso restringido a dispositivos autorizados de la WLAN local.
5. Validar el prototipo con un protocolo de pruebas trazable a cada requisito.

## 4. Alcance

- **Incluye:** prototipo de un nodo en un tanque de prueba, firmware, tablero web, protocolo de pruebas y modelo de negocio.
- **No incluye:** instalación en campo, alimentación solar, HTTPS, varios nodos en red ni calibración contra una estación meteorológica (ver [Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro)).

## 5. Estructura de la documentación

| Sección | Contenido |
|---|---|
| [2. Solución propuesta](02a-Problema-y-Restricciones) | Restricciones, sensores, arquitectura y lógica de fusión, esquemático, tablero y seguridad, UML, estándares, modelo de negocio |
| [3. Configuración experimental](03-Configuracion-Experimental) | Montaje y condiciones de las pruebas |
| [4. Resultados y análisis](04-Resultados-y-Analisis) | Mediciones, estadísticas y discusión |
| [5. Autoevaluación del protocolo de pruebas](05-Autoevaluacion-Protocolo-de-Pruebas) | Pruebas por requisito y su resultado |
| [6. Conclusiones, retos y trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro) | Lo logrado, lo aprendido y lo pendiente |
| [7. Referencias](07-Referencias) | Formato IEEE |
| [8. Anexos](08a-Anexos) | Código fuente documentado, esquemáticos, actas |
| [9. Equipo](09-Equipo-Roles-y-Contribuciones) | Roles y contribuciones |
| [10. Uso de IA](10-Declaracion-Uso-de-IA) | Herramientas, prompts y validación |

---

## Navegación

- 🏠 [Home](Home)
- ➡️ [Problema y Restricciones](02a-Problema-y-Restricciones)
