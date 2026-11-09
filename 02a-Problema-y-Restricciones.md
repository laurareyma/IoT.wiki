# Problema y Restricciones

> Página 2a de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad).

---

## 1. El reto

En 2026 el Gobierno Nacional y el IDEAM confirmaron el inicio anticipado del Fenómeno de El Niño, con menos lluvias en las cuencas altas y más evaporación por radiación solar [1]. La CAR identificó 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento hídrico [2], y el desabastecimiento de agua potable es uno de los 16 escenarios de riesgo críticos para la región metropolitana [3]. El plan de contingencia departamental pide reforzar el monitoreo hidrometeorológico continuo [4].

**Reto:** desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de Sabana Centro (Cundinamarca), y alertar rápidamente a la comunidad y a las autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

**Pregunta guía:**

> ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local y global a las autoridades locales de manera efectiva?

### Evolución de las restricciones entre challenges

| Aspecto | Challenge 1 | Challenge 2 | Challenge 3 (esta entrega) |
|---|---|---|---|
| Red de comunicaciones | Prohibida | WLAN de la alcaldía | WLAN de la alcaldía + internet |
| Raspberry Pi | — | Prohibida | **Obligatoria como gateway IoT** |
| MQTT | — | Prohibido | **Obligatorio** (nodo → gateway → nube) |
| Base de datos | — | — | **SQLite en el gateway** antes de enviar a la nube |
| Tablero | — | Local, embebido en el ESP32 | Local (ESP32) **y global** (plataforma en la nube) |
| Inteligencia artificial | — | — | **Módulo de predicción o recomendación** |

Lo que se construyó en el Challenge 2 se conserva: medición con ISR y FreeRTOS, lógica de fusión, alarma in situ y tablero embebido. El Challenge 3 agrega encima el gateway, la nube y la IA. La alerta física sigue siendo autónoma: si fallan la WLAN, el gateway o internet, el LCD, los LEDs y el buzzer siguen funcionando.

---

## 2. Restricciones técnicas del enunciado

Estas restricciones vienen dadas por el enunciado y no son decisión del equipo:

1. **Plataformas:** un microcontrolador a elección como sistema embebido (ej. ESP32, Arduino o Intel Galileo) y una **Raspberry Pi como gateway IoT**. La disponibilidad de los sensores y actuadores se valida con el docente. La **medición y la transmisión** de los datos deben ejecutarse en **rutinas de servicio de interrupción (ISR) o hilos** independientes del hilo principal. Los datos deben **almacenarse primero en una base de datos local** antes de enviarse a la plataforma IoT; se recomienda **SQLite**.
2. **Comunicación MQTT:** entre el dispositivo IoT y el gateway, y entre el gateway y la plataforma en la nube. Se recomiendan **Mosquitto** como broker local y **Ubidots** como plataforma IoT.
3. **Notificación in situ:** como mínimo, una alarma física y la visualización en tiempo real de las variables en el dispositivo IoT.
4. **Tablero de control local y global:**
   - **Local:** alojado en un servidor web embebido en el ESP32, conectado a la WLAN de las autoridades, con las variables en tiempo real y el estado de las alertas.
   - **Global:** la misma información en una plataforma IoT en la nube, alimentada por MQTT y consultable desde cualquier lugar de Colombia por el personal autorizado.
   - **En ambos:** acceso solo para usuarios autorizados, valor actual, histórico reciente, alertas, notificaciones y opción de desactivar las alarmas físicas.
5. **Módulo de inteligencia artificial:** debe usar los datos del ecosistema IoT para generar predicciones, detectar anomalías o dar recomendaciones que apoyen las decisiones de las autoridades. Se sugiere explorar APIs de IA generativa (Gemini, ChatGPT u otras), justificando su pertinencia.

**Nota del enunciado:** la solución debe demostrar la integración de todos los componentes: adquisición, procesamiento, almacenamiento, comunicación MQTT, visualización local y global, alertas y módulo de IA.

---

## 3. Problema acotado (planteamiento del equipo)

Un ecosistema IoT instalable en un punto crítico de suministro o almacenamiento de agua (reservorio veredal, tanque comunitario o aljibe de Sabana Centro), formado por tres capas:

- **Nodo ESP32 en el punto de monitoreo.** Mide continuamente el **nivel de agua** y las variables meteorológicas asociadas a la **evaporación potencial**. Aplica la **lógica de fusión** para distinguir un descenso normal de uno peligroso y emite una **alerta física in situ** que no depende de la red. También sirve el **tablero local** y publica sus lecturas por **MQTT**.
- **Gateway Raspberry Pi.** Corre el broker **Mosquitto**, guarda cada lectura en **SQLite** y la reenvía por MQTT a la nube. Ejecuta el **módulo de IA**, que estima en cuántas horas el nivel llegaría al punto crítico y genera con Gemini una recomendación de racionamiento o de inspección.
- **Plataforma Ubidots.** Aloja el **tablero global**, donde las autoridades ven el estado, el histórico, las alertas y la recomendación de la IA desde cualquier lugar, y pueden silenciar la alarma física.

### Usuarios

| Usuario | Cómo usa el sistema |
|---|---|
| Comunidad, líderes y Juntas de Acción Comunal (JAC) | Ven la alerta física en el sitio (LCD, semáforo, buzzer) |
| Operadores de acueductos veredales | Consultan el tablero local desde la WLAN, revisan el histórico y silencian la alarma cuando ya atendieron el evento |
| Autoridades locales (alcaldía, oficina de gestión del riesgo) | Consultan el tablero global desde cualquier lugar; usan el pronóstico y la recomendación de la IA para decidir racionamientos; administran las credenciales |
| Autoridad ambiental (CAR) | Consulta el tablero global para vigilar varios puntos del municipio |

### Criterio de "alerta válida"

Un nivel bajo instantáneo no basta para alertar, porque puede ser normal en época seca. La alerta combina:

- **(a)** el nivel del agua respecto a su nivel crítico,
- **(b)** la **velocidad** con la que baja (tasa de descenso), y
- **(c)** las condiciones meteorológicas que aceleran el agotamiento (alta evaporación potencial: temperatura alta, humedad baja y radiación alta).

La decisión de alertar se toma en el ESP32, no en el gateway ni en la nube, para que la alarma física funcione aunque falle la red. El desarrollo completo, con pesos y umbrales, está en [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion#3-lógica-de-fusión).

El módulo de IA **no reemplaza** esta lógica: no enciende ni apaga la alarma. Su papel es dar contexto para decidir: cuánto tiempo queda y qué conviene hacer.

---

## 4. Restricciones de diseño identificadas

| Categoría | Restricción | Consecuencia en el diseño |
|---|---|---|
| **Técnica** | ESP32 como nodo y Raspberry Pi como gateway; medición y transmisión en ISR o hilos; MQTT en los dos enlaces; SQLite antes de la nube | ESP32 con FreeRTOS: timer de hardware + tarea de medición en el núcleo 0, fusión y alarma en el núcleo 1, y publicación MQTT en una tarea propia para que una red lenta no retrase la medición. En el gateway, Mosquitto como broker y un programa que guarda en SQLite y reenvía a Ubidots |
| **Disponibilidad** | La alerta física no puede depender de la red, del gateway ni de internet | Fusión y actuación en el ESP32. Si se cae internet, el gateway sigue guardando en SQLite y envía lo pendiente cuando vuelve la conexión |
| **Red y seguridad** | Solo usuarios autorizados en el tablero local, el tablero global y el broker | Tablero local: filtro de subred/IP y autenticación HTTP Digest. Broker Mosquitto sin acceso anónimo. Ubidots: cuentas de usuario y token del dispositivo. Detalle en [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad) |
| **Inteligencia artificial** | La IA debe ser pertinente y estar justificada; una API externa puede fallar o tardar | La IA corre en el gateway, que ya tiene internet y el histórico en SQLite. Si la API no responde, el sistema sigue funcionando sin la recomendación. La alarma nunca depende de la IA |
| **Energía** | El servidor web, el cliente MQTT y el gateway necesitan estar siempre encendidos | Sin deep-sleep. El ESP32 se alimenta con 5 V por USB y la Raspberry Pi con su fuente oficial, ubicada donde haya energía e internet (por ejemplo, la sede de la JAC o del acueducto) |
| **Económica** | Bajo costo, replicable en varias veredas | Sensores de prototipado rápido (HC-SR04, DHT22, BMP280, LDR). Un gateway puede atender varios nodos, así que su costo se reparte. Costos en [Selección de Sensores](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos) y en el [Modelo de Negocio](02h-Modelo-de-Negocio) |
| **Regulatoria** | Instalar sobre un cuerpo de agua natural puede requerir permiso de la CAR. Los datos salen del municipio hacia una plataforma en la nube | El prototipo se valida en un tanque controlado ([Configuración Experimental](03-Configuracion-Experimental)). Los datos enviados son ambientales, no personales; las credenciales de los usuarios las administra la alcaldía |
| **Espacio** | Nodo compacto y montable sin obra civil, expuesto a lluvia y humedad junto al agua | Carcasa impresa en el prototipo; objetivo **IP67** según IEC 60529 [11] para la versión de campo (protección total contra polvo e inmersión temporal) |
| **Escalabilidad** | Agregar puntos de monitoreo sin rediseñar el sistema | Cada nodo publica con su propio identificador en los temas MQTT, y el gateway y Ubidots los distinguen por ese identificador. Umbrales, pesos, altura del tanque y credenciales están agrupados en archivos de configuración |
| **Temporal** | Entrega de la documentación el 09/11/2026 y sustentación el 10/11/2026 | Se reutiliza el nodo del Challenge 2 y se priorizan los requisitos mínimos nuevos. Energía solar y HTTPS en el tablero local quedan como trabajo futuro |

---

## 5. Cómo se cumplen las restricciones del enunciado

| Restricción | Cómo se cumple | Dónde se documenta |
|---|---|---|
| Microcontrolador como sistema embebido | ESP32 DevKit | [Esquemático ESP32](02d-Esquematico-ESP32) |
| Raspberry Pi como gateway IoT | Raspberry Pi con Mosquitto, SQLite y el programa del gateway | [Arquitectura](02c-Arquitectura-y-Logica-de-Fusion) |
| Medición y transmisión en ISR o hilos | ISR de timer que notifica a `TareaMedicion`; publicación MQTT en una tarea FreeRTOS aparte | [Diagramas UML](02f-Diagramas-UML) |
| Base de datos local antes de la nube | Cada lectura se guarda en SQLite en el gateway antes de reenviarse a Ubidots | [Arquitectura](02c-Arquitectura-y-Logica-de-Fusion) |
| MQTT nodo → gateway y gateway → nube | Cliente MQTT en el ESP32 hacia Mosquitto; el gateway publica por MQTT en Ubidots | [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad) |
| Alarma física y visualización in situ | LCD 16×2 I²C, 3 LEDs (semáforo) y buzzer | [Arquitectura, sección 4](02c-Arquitectura-y-Logica-de-Fusion#5-notificación-in-situ-y-remota) |
| Tablero local embebido | `ESPAsyncWebServer` en el ESP32, conectado a la WLAN | [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad) |
| Tablero global en la nube | Tablero en Ubidots alimentado por MQTT desde el gateway | [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad) |
| Valor actual, histórico, alertas y notificaciones | En ambos tableros | [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad) |
| Desactivar la alarma física | Local: `POST /api/alarma/silenciar`. Global: orden desde Ubidots por MQTT al gateway y del gateway al ESP32 | [Diagramas UML](02f-Diagramas-UML) |
| Acceso restringido | Local: WLAN + filtro de IP + Digest. Broker sin acceso anónimo. Global: usuarios de Ubidots | [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad) |
| Módulo de IA | Pronóstico de horas hasta el nivel crítico a partir de SQLite + recomendación generada con Gemini | [Arquitectura](02c-Arquitectura-y-Logica-de-Fusion) |

Las pruebas que verifican cada restricción están en el [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas).

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Resumen General](01-Resumen-General)
- ➡️ [Selección de Sensores](02b-Seleccion-de-Sensores)
- 🏠 [Home](Home)
