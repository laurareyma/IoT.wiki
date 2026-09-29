# Problema y Restricciones

> Página 2a de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad).

---

## 1. El reto

En 2026 el Gobierno Nacional y el IDEAM confirmaron el inicio anticipado del Fenómeno de El Niño, con menos lluvias en las cuencas altas y más evaporación por radiación solar [1]. La CAR identificó 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento hídrico [2], y el desabastecimiento de agua potable es uno de los 16 escenarios de riesgo críticos para la región metropolitana [3]. El plan de contingencia departamental pide reforzar el monitoreo hidrometeorológico continuo [4].

**Reto:** desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de Sabana Centro (Cundinamarca), y alertar rápidamente a la comunidad y a las autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

**Pregunta guía:**

> ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local a las autoridades locales de manera efectiva?

### Cambio frente al Challenge 1

En el Challenge 1 la alerta debía funcionar **sin ninguna red de comunicaciones**. En el Challenge 2 el nodo se conecta a la **WLAN de la alcaldía** para servir un tablero de control web. La alerta física se mantiene y sigue siendo autónoma: si la red falla, el LCD, los LEDs y el buzzer siguen funcionando (ver prueba R-01 en el [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)).

---

## 2. Restricciones técnicas del enunciado

Estas restricciones vienen dadas por el enunciado y no son decisión del equipo:

1. **Microcontrolador** a elección (ej. ESP32, Arduino Uno R4). **Prohibido: Raspberry Pi.** La medición debe ejecutarse desde una **rutina de servicio de interrupción (ISR) o un hilo distinto al hilo principal**.
2. **Notificación in situ:** alarma física y visualización de variables en tiempo real en el dispositivo IoT.
3. **Tablero de control local:** alojado en un **servidor web embebido** en el microcontrolador, conectado a la WLAN de las autoridades de la zona. Acceso **restringido a dispositivos autorizados** conectados a esa WLAN. El tablero debe mostrar el valor actual y un histórico reciente de las variables, notificar eventualidades y permitir **desactivar las alarmas físicas**. **No se permite MQTT.**

---

## 3. Problema acotado (planteamiento del equipo)

Nodo embebido instalable en un punto crítico de suministro o almacenamiento de agua (reservorio veredal, tanque comunitario o aljibe de Sabana Centro) que:

- Mide continuamente el **nivel de agua** y las variables meteorológicas asociadas a la **evaporación potencial**.
- Aplica **lógica de fusión** para distinguir un descenso normal de uno peligroso.
- Emite una **alerta física in situ** (visual y sonora) que no depende de la red.
- Publica el estado en un **tablero web local** para las autoridades conectadas a la WLAN, que pueden ver el histórico y silenciar la alarma.

### Usuarios

| Usuario | Cómo usa el sistema |
|---|---|
| Comunidad, líderes y Juntas de Acción Comunal (JAC) | Ven la alerta física en el sitio (LCD, semáforo, buzzer) |
| Operadores de acueductos veredales | Consultan el tablero, revisan el histórico y silencian la alarma cuando ya atendieron el evento |
| Autoridades locales (alcaldía, CAR) | Administran la WLAN y las credenciales del tablero; usan el histórico para decidir racionamientos |

### Criterio de "alerta válida"

Un nivel bajo instantáneo no basta para alertar, porque puede ser normal en época seca. La alerta combina:

- **(a)** el nivel del agua respecto a su nivel crítico,
- **(b)** la **velocidad** con la que baja (tasa de descenso), y
- **(c)** las condiciones meteorológicas que aceleran el agotamiento (alta evaporación potencial: temperatura alta, humedad baja y radiación alta).

El desarrollo completo, con pesos y umbrales, está en [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion#3-lógica-de-fusión).

---

## 4. Restricciones de diseño identificadas

| Categoría | Restricción | Consecuencia en el diseño |
|---|---|---|
| **Técnica** | ESP32 (no Raspberry Pi); medición en ISR o hilo aparte; tablero embebido; sin MQTT | ESP32 de doble núcleo con FreeRTOS: timer de hardware + tarea de medición en el core 0; fusión y alarma en el core 1; servidor web asíncrono en su propia tarea (AsyncTCP) |
| **Red y seguridad** | Solo dispositivos autorizados de la WLAN de la alcaldía | Sin exposición a internet, filtro de subred/IP y autenticación HTTP Digest ([Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad#7-seguridad-acceso-solo-a-dispositivos-autorizados)) |
| **Disponibilidad** | La alerta física no puede depender de la red | La lógica de fusión y la actuación corren en el ESP32; el servidor web solo lee el estado |
| **Energía** | El servidor web necesita el Wi-Fi siempre encendido | Se descarta el deep-sleep propuesto en el Challenge 1; alimentación de 5 V por USB en el prototipo |
| **Económica** | Bajo costo, replicable en varias veredas | Sensores de prototipado rápido (HC-SR04, DHT22, BMP280, LDR); costo por nodo en [Selección de Sensores](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos) |
| **Regulatoria** | Instalar sobre un cuerpo de agua natural puede requerir permiso de la CAR | El prototipo se valida en un tanque controlado ([Configuración Experimental](03-Configuracion-Experimental)) |
| **Espacio** | Nodo compacto, resistente a la intemperie, montable sin obra civil | Carcasa impresa; objetivo IP54 según IEC 60529 [11] para una versión de campo |
| **Escalabilidad** | Replicar el nodo en varios puntos sin reescribir el código | Umbrales, pesos, altura del tanque y credenciales agrupados como constantes de configuración en el firmware |
| **Temporal** | Entrega de la documentación el 28/09/2026 y sustentación el 29/09/2026 | Se priorizan los requisitos mínimos; energía solar y HTTPS quedan como trabajo futuro |

---

## 5. Cómo se cumplen las restricciones del enunciado

| Restricción | Cómo se cumple | Evidencia |
|---|---|---|
| Microcontrolador distinto a Raspberry Pi | ESP32 DevKit | [Esquemático ESP32](02d-Esquematico-ESP32), prueba X-01 |
| Medición en ISR o hilo aparte | ISR de timer que notifica a `TareaMedicion` (FreeRTOS) | [Diagramas UML](02f-Diagramas-UML#3-secuencia-ciclo-de-medición), pruebas C-01 y C-02 |
| Alarma física y visualización in situ | LCD 16×2 I²C, 3 LEDs (semáforo) y buzzer | Pruebas A-01 a A-03 |
| Tablero en servidor web embebido | `ESPAsyncWebServer` en el ESP32, conectado a la WLAN | [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad), prueba T-01 |
| Valor actual, histórico, notificaciones y desactivar alarma | `/api/estado`, `/api/historico`, eventos SSE y `/api/alarma/silenciar` | Pruebas T-02 a T-07 |
| Acceso restringido | WLAN + filtro de IP + HTTP Digest | Pruebas S-01 a S-06 |
| Sin MQTT | Solo HTTP/1.1 y SSE | Prueba X-04 |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Resumen General](01-Resumen-General)
- ➡️ [Selección de Sensores](02b-Seleccion-de-Sensores)
- 🏠 [Home](Home)
