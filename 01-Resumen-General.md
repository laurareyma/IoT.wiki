# Resumen General

> Sección 1 de la documentación. Ver también: [Home](Home), [Problema y Restricciones](02a-Problema-y-Restricciones).

---

## Resumen

El Fenómeno de El Niño 2026 redujo las lluvias en las cuencas altas de Cundinamarca y aumentó la evaporación, y la CAR identificó 20 municipios en riesgo extremo de desabastecimiento [1], [2]. En los tanques de acueductos veredales y en los reservorios comunitarios de Sabana Centro, el nivel del agua se revisa a mano. Por eso un descenso acelerado puede pasar inadvertido hasta que el agua se acaba.

Este proyecto presenta un ecosistema IoT de tres capas: un nodo de medición, un gateway local y una plataforma en la nube.

**Nodo (ESP32).** Mide el nivel del agua (HC-SR04), la temperatura y la humedad (DHT22), la presión (BMP280) y la radiación relativa (LDR). La medición se ejecuta en una tarea FreeRTOS activada por la interrupción de un timer. Una lógica de fusión combina tres señales en un índice de riesgo:

- el nivel normalizado,
- la tasa de descenso en una ventana móvil,
- un índice de evaporación potencial inspirado en Hargreaves y FAO-56.

La alerta requiere que el riesgo supere el umbral durante tres muestras seguidas, y se desactiva con histéresis. Así, un día caluroso con el tanque lleno o una lectura aislada no generan falsas alarmas. En el sitio, un LCD, un semáforo de LEDs y un buzzer avisan aunque no haya red, y un tablero web alojado en el propio ESP32 atiende a las autoridades conectadas a la WLAN de la alcaldía.

**Gateway (Raspberry Pi).** Recibe las lecturas del nodo por MQTT a través de un broker Mosquitto local, las guarda en una base de datos SQLite y las reenvía por MQTT a la plataforma Ubidots. Como los datos quedan primero en el gateway, no se pierden si se cae la conexión a internet. En el gateway corre también el módulo de inteligencia artificial: a partir del histórico estima en cuántas horas el nivel llegaría al punto crítico, y con ese pronóstico un modelo de IA generativa (Gemini) redacta una recomendación de racionamiento o de inspección para la autoridad.

**Nube (Ubidots).** Ofrece un tablero global, con acceso solo para usuarios autorizados, que se puede consultar desde cualquier parte de Colombia. Muestra los valores actuales, el histórico, las alertas y la recomendación de la IA, envía notificaciones y permite silenciar la alarma física: la orden viaja por MQTT de Ubidots al gateway y del gateway al ESP32.

**Palabras clave:** Internet de las Cosas, ESP32, Raspberry Pi, MQTT, SQLite, Ubidots, FreeRTOS, lógica de fusión, inteligencia artificial, monitoreo hídrico, alerta temprana.

## Abstract

The 2026 El Niño event reduced rainfall in the upper basins of Cundinamarca, Colombia, and increased evaporation. The regional environmental authority (CAR) identified 20 municipalities at extreme risk of water shortage [1], [2]. In the community water tanks and reservoirs of Sabana Centro, water levels are checked by hand, so an accelerated drop can go unnoticed until the supply runs out.

This project presents a three-layer IoT ecosystem: a sensing node, a local gateway and a cloud platform.

**Node (ESP32).** It measures water level (HC-SR04), temperature and humidity (DHT22), pressure (BMP280) and relative solar radiation (LDR). Sampling runs in a FreeRTOS task triggered by a hardware-timer interrupt. A fusion logic combines three signals into a risk index:

- the normalized water level,
- the level drop rate over a moving window,
- a potential evaporation index inspired by Hargreaves and FAO-56.

The alarm fires only when the risk stays above the threshold for three consecutive samples, and it clears with hysteresis. As a result, a hot day with a full tank or a single noisy reading does not trigger false alarms. On site, an LCD, a traffic-light LED indicator and a buzzer keep working even without a network, and a web dashboard hosted on the ESP32 serves authorities connected to the municipal WLAN.

**Gateway (Raspberry Pi).** It receives the node's readings over MQTT through a local Mosquitto broker, stores them in an SQLite database and forwards them over MQTT to the Ubidots platform. Because data is stored at the gateway first, it is not lost if the internet connection drops. The gateway also runs the artificial intelligence module: from the stored history it estimates how many hours remain before the level reaches the critical point, and a generative AI model (Gemini) uses that forecast to write a rationing or inspection recommendation for the authorities.

**Cloud (Ubidots).** It provides a global dashboard, restricted to authorized users, that can be accessed from anywhere in Colombia. It shows current values, history, alerts and the AI recommendation, sends notifications, and lets authorities silence the physical alarm: the command travels over MQTT from Ubidots to the gateway and from the gateway to the ESP32.

**Keywords:** Internet of Things, ESP32, Raspberry Pi, MQTT, SQLite, Ubidots, FreeRTOS, sensor fusion, artificial intelligence, water monitoring, early warning.

---

## 1. Motivación

El desabastecimiento de agua potable es uno de los escenarios de riesgo de mayor impacto para la región metropolitana de Bogotá [3]. Las redes institucionales de monitoreo miden cuencas y embalses, pero no llegan a cada tanque comunitario, que es donde la comunidad siente primero la escasez. Hace falta una herramienta local que cruce variables atmosféricas y niveles de agua al mismo tiempo, que avise a quien está en el sitio y que permita a la autoridad decidir racionamientos aunque no esté en el municipio.

## 2. Justificación

- **Anticipación:** una tasa de descenso anómala, sobre todo bajo calor extremo, da horas o días de ventaja frente a la revisión manual. El módulo de IA convierte esa tendencia en un dato concreto: cuántas horas quedan antes del nivel crítico.
- **Menos falsas alarmas:** combinar nivel, tasa y evaporación evita alertar por condiciones que en época seca son normales. Una comunidad que recibe falsas alarmas deja de creer en ellas.
- **Independencia de la red:** la alerta física funciona sin conectividad, y el gateway guarda los datos en SQLite si se cae internet. Los tableros son un complemento, no un punto único de falla.
- **Acceso desde cualquier lugar:** el tablero en la nube permite que la alcaldía o la CAR vigilen el punto sin estar conectadas a la WLAN local.
- **Bajo costo y replicable:** 101.100 COP en sensores y actuadores por nodo, con toda la configuración del punto en un solo archivo. Un mismo gateway puede recibir datos de varios nodos.

## 3. Objetivos

**General:** desarrollar un prototipo funcional de un sistema IoT de bajo costo que monitoree la disponibilidad de agua en puntos críticos de Sabana Centro y alerte a la comunidad y a las autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

**Específicos:**

1. Medir el nivel del agua y las variables meteorológicas asociadas a la evaporación potencial, con la medición ejecutada en una ISR o un hilo independiente.
2. Diseñar una lógica de fusión, con umbrales y pesos justificados, que distinga un descenso normal de uno peligroso.
3. Emitir alertas in situ que no dependan de la red.
4. Transmitir los datos por MQTT a un gateway Raspberry Pi que los almacene en SQLite y los reenvíe por MQTT a una plataforma IoT en la nube.
5. Implementar un tablero de control local en un servidor web embebido y un tablero global en Ubidots, ambos con acceso restringido a usuarios autorizados y con la opción de silenciar la alarma física.
6. Integrar un módulo de IA que prediga el tiempo restante hasta el nivel crítico y genere recomendaciones para la toma de decisiones.
7. Validar el prototipo con un protocolo de pruebas trazable a cada requisito.

## 4. Alcance

- **Incluye:** prototipo de un nodo en un tanque de prueba, firmware del ESP32, gateway con broker MQTT, base de datos y módulo de IA, tableros local y global, protocolo de pruebas y modelo de negocio.
- **No incluye:** instalación en campo, alimentación solar, HTTPS en el tablero local, varios nodos funcionando a la vez ni calibración contra una estación meteorológica (ver [Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro)).

## 5. Estructura de la documentación

| Sección | Contenido |
|---|---|
| [2. Solución propuesta](02a-Problema-y-Restricciones) | Restricciones, sensores, arquitectura y lógica de fusión, esquemático, tableros y seguridad, UML, estándares, modelo de negocio |
| [3. Configuración experimental](03-Configuracion-Experimental) | Montaje y condiciones de las pruebas |
| [4. Resultados y análisis](04-Resultados-y-Analisis) | Mediciones, estadísticas y discusión |
| [5. Autoevaluación del protocolo de pruebas](05-Autoevaluacion-Protocolo-de-Pruebas) | Pruebas por requisito y su resultado |
| [6. Conclusiones, retos y trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro) | Lo logrado, lo aprendido y lo pendiente |
| [7. Referencias](07-Referencias) | Formato IEEE |
| [8. Anexos](08a-Anexos) | Código fuente documentado, esquemáticos, [actas de reunión](08c-Actas-de-Reunion) |
| [9. Equipo](09-Equipo-Roles-y-Contribuciones) | Roles y contribuciones |
| [10. Uso de IA](10-Declaracion-Uso-de-IA) | Herramientas, prompts y validación |

---

## Navegación

- 🏠 [Home](Home)
- ➡️ [Problema y Restricciones](02a-Problema-y-Restricciones)
