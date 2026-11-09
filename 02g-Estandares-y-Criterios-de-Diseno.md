# Estándares de Ingeniería y Criterios de Diseño

> Página 2g de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad).

---

## 1. Criterios de diseño

Los criterios se derivan de las restricciones del enunciado y de las restricciones identificadas por el equipo ([02a](02a-Problema-y-Restricciones#4-restricciones-de-diseño-identificadas)). Cada uno es verificable con una prueba del [protocolo](05-Autoevaluacion-Protocolo-de-Pruebas). Se redactaron siguiendo las características de un buen requisito de ISO/IEC/IEEE 29148 [23]: necesario, sin ambigüedad, verificable y trazable.

### 1.1 Nodo y alerta in situ

| ID | Criterio | Origen | Cómo se cumple | Verificación |
|---|---|---|---|---|
| CD-01 | La alerta física debe funcionar aunque fallen la WLAN, el gateway o internet | Seguridad de la comunidad; 02a | Fusión y actuación corren en el ESP32; el servidor web y el cliente MQTT solo leen el estado | R-01 |
| CD-02 | Una alerta requiere nivel bajo **y** al menos un agravante (descenso o evaporación) | Criterio de alerta válida; 02a | Pesos 0.5 / 0.3 / 0.2 y umbral 0.65: el clima solo llega a 0.50 | C-03a a C-03e |
| CD-03 | Una lectura aislada no debe disparar ni apagar la alarma | Ruido del ultrasónico | Persistencia de 3 muestras e histéresis de 0.05 | C-05 |
| CD-04 | La medición debe mantener su periodo aunque el tablero esté en uso o el broker no responda | Restricción 1 del enunciado | ISR de timer + tarea de medición en el núcleo 0 con la prioridad más alta; servidor asíncrono (AsyncTCP) y `TareaMQTT` en tareas propias | C-01, C-02 |
| CD-05 | Una falla de sensor no debe bloquear el sistema ni ocultar un tanque vacío | Robustez | Se reusa el último valor válido; tras 3 fallas del ultrasónico se asume vacío | R-03 |

### 1.2 Comunicación, gateway y nube

| ID | Criterio | Origen | Cómo se cumple | Verificación |
|---|---|---|---|---|
| CD-06 | Toda lectura debe quedar guardada en SQLite en el gateway antes de enviarse a la nube | Restricción 1 del enunciado | El gateway escribe en SQLite al recibir cada mensaje y solo después prepara el envío a Ubidots | M-02 |
| CD-07 | Una caída de internet no debe dejar huecos en el histórico de la nube | Disponibilidad | Tabla `pendientes` en SQLite; envío en orden, con la marca de tiempo original, cuando vuelve la conexión | M-04 |
| CD-08 | Una alerta debe aparecer en el tablero global en menos de 10 s | Respuesta a emergencias | Los cambios de estado no esperan al promedio por minuto; en el ESP32 esperan en la cola `qMQTT` hasta publicarse y se publican retenidos | N-02 |
| CD-09 | Una orden de silenciar desde el tablero global debe apagar el buzzer en menos de 5 s | Restricción 4 del enunciado | Interruptor de Ubidots → gateway → `sabana/<nodo>/cmd/alarma` con QoS 1 | N-04 |
| CD-10 | El gateway debe enviar a la nube datos procesados, no cada lectura cruda | Enunciado: "procesados localmente antes de su transferencia" | Promedio por minuto de cada variable; cambios de estado inmediatos | M-03 |
| CD-11 | Agregar un nodo no debe requerir cambiar el programa del gateway | Escalabilidad | Identificador del nodo en los temas MQTT y en el dispositivo de Ubidots | Revisión de código |

### 1.3 Tableros y seguridad

| ID | Criterio | Origen | Cómo se cumple | Verificación |
|---|---|---|---|---|
| CD-12 | Solo usuarios autorizados pueden ver datos o actuar sobre la alarma, en cada punto de acceso | Restricción 4 del enunciado | Tablero local: filtro de IP + Digest. Broker: sin acceso anónimo y con ACL. Nube: TLS + token. Tablero global: cuenta de Ubidots, sin enlace público | S-01 a S-06, M-05, N-05 |
| CD-13 | El tablero local debe funcionar sin acceso a internet | La WLAN de la alcaldía puede estar aislada | Página y gráfica en la flash, sin CDN; hora calculada en el navegador | T-01 |
| CD-14 | Un cambio en la alarma debe verse en el sitio y en el tablero local en menos de 1 s | Respuesta a emergencias | Actuación cada 250 ms; evento SSE inmediato | T-03, T-06 |

### 1.4 Inteligencia artificial

| ID | Criterio | Origen | Cómo se cumple | Verificación |
|---|---|---|---|---|
| CD-15 | La IA no puede encender, apagar ni retrasar la alarma | Seguridad de la comunidad | La IA corre en el gateway y solo publica en el tablero global; la decisión de alertar está en el ESP32 | IA-03 |
| CD-16 | Si la API de IA falla, el resto del sistema debe seguir funcionando | Disponibilidad | Tiempo máximo de espera para la API (10 s); si no responde o la respuesta no es válida, se publica una recomendación de plantilla y se registra `plantilla` como modelo usado ([02c, sección 4.4](02c-Arquitectura-y-Logica-de-Fusion#44-si-la-api-de-gemini-falla)) | IA-03 |
| CD-17 | Cada recomendación debe basarse en datos medidos y quedar registrada | Trazabilidad | El pronóstico se calcula con el histórico de SQLite y se envía a Gemini junto con la recomendación pedida; ambos se guardan en la tabla `predicciones` | IA-01, IA-02 |

### 1.5 Costo y replicabilidad

| ID | Criterio | Origen | Cómo se cumple | Verificación |
|---|---|---|---|---|
| CD-18 | Costo de sensores y actuadores por nodo menor a 150.000 COP | Restricción económica | Sensores de prototipado rápido: 101.100 COP | [02b](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos) |
| CD-19 | Replicar el nodo en otro punto solo debe requerir cambiar configuración | Escalabilidad | Pines, umbrales, pesos, altura del tanque, identificador del nodo y credenciales en `config.h` y `secrets.h` | Revisión de código |

Los grupos de pruebas M (MQTT y gateway), N (tablero global) e IA (módulo de IA) se describen en el [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas).

---

## 2. Estándares aplicados

### 2.1 Arquitectura y modelado

| Estándar | Qué regula | Cómo se aplicó en el diseño | Dónde se ve |
|---|---|---|---|
| **ISO/IEC 30141:2024** — Arquitectura de referencia IoT [20] | Dominios y entidades de un sistema IoT | El sistema se organizó según los dominios del estándar: **entidad física** (tanque); **sensado y control** (sensores, actuadores, ESP32 y gateway); **aplicación y servicio** (lógica de fusión, programa del gateway, módulo de IA y Ubidots); **acceso a recursos e intercambio** (API local y MQTT hacia Ubidots); **operación y gestión** (credenciales, ACL del broker y estado de conexión del nodo); **usuario** (comunidad y autoridades en los tableros). Las decisiones críticas se toman en el borde (ESP32); el gateway y la nube agregan almacenamiento, análisis y acceso remoto | [02c, sección 2](02c-Arquitectura-y-Logica-de-Fusion#2-arquitectura-modular) |
| **OMG UML 2.5.1** [21] | Notación de modelado | Diagramas de despliegue, módulos, secuencia, estados y actividad | [02f](02f-Diagramas-UML) |
| **ISO/IEC/IEEE 29148:2018** [23] | Ingeniería de requisitos | Redacción y trazabilidad de los criterios de diseño (sección 1) hacia las pruebas | Esta página |

### 2.2 Comunicaciones

| Estándar | Qué regula | Cómo se aplicó en el diseño | Dónde se ve |
|---|---|---|---|
| **ISO/IEC 20922:2016** — MQTT v3.1.1 [24] | Protocolo de mensajería publicar/suscribir | Temas jerárquicos por nodo (`sabana/<nodo>/…`); QoS 0 para lecturas, QoS 1 para órdenes y *Last Will*; alertas y estado de conexión retenidos; autenticación con usuario y contraseña en el broker | [02e, sección 4](02e-Tablero-Web-y-Seguridad#4-comunicación-mqtt-nodo--gateway) |
| **IETF RFC 8446** — TLS 1.3 [25] | Cifrado y autenticación del canal | El enlace gateway → Ubidots usa MQTT sobre TLS (puerto 8883); se negocia la versión más reciente que admita el servidor | [02e, sección 5.4](02e-Tablero-Web-y-Seguridad#54-envío-a-ubidots) |
| **IEEE 802.11** [15] | Red de área local inalámbrica | El ESP32 se conecta en modo estación (802.11 b/g/n, 2.4 GHz) con WPA2 a la WLAN de la alcaldía | [02e, sección 6.1](02e-Tablero-Web-y-Seguridad#61-conexión-a-la-red) |
| **IETF RFC 9110** — Semántica HTTP [16] | Métodos y códigos de estado | `GET` para consultar (sin efectos), `POST` para acciones que cambian el estado de la alarma; 401, 403, 404 y 409 con su significado estándar | [02e, sección 6.2](02e-Tablero-Web-y-Seguridad#62-api-del-servidor-embebido) |
| **IETF RFC 7616** — Autenticación HTTP Digest [17] | Autenticación con desafío y respuesta | Todas las rutas del tablero local exigen Digest, por lo que la contraseña nunca viaja en texto claro | [02e, sección 9](02e-Tablero-Web-y-Seguridad#9-seguridad) |
| **WHATWG HTML** — Server-Sent Events [18] | Flujo de eventos del servidor al navegador | Eventos `lectura` y `alerta` por `/events`, con reconexión automática del navegador | [02e, sección 6.4](02e-Tablero-Web-y-Seguridad#64-tiempo-real-e-histórico) |
| **IETF RFC 8259** — JSON [19] | Formato de intercambio de datos | El mismo JSON en la API local y en los mensajes MQTT; `null` en lugar de `NaN` cuando un sensor no tiene dato, porque JSON no admite `NaN` | [02e, sección 6.3](02e-Tablero-Web-y-Seguridad#63-formato-de-apiestado-y-del-evento-lectura) |
| **IETF RFC 6762** — Multicast DNS [22] | Resolución de nombres en red local sin servidor DNS | El ESP32 anuncia el nombre `monitor-hidrico.local` en la WLAN; cualquier equipo de la red lo encuentra sin configurar un servidor DNS | [02e, sección 6.1](02e-Tablero-Web-y-Seguridad#61-conexión-a-la-red) |
| **IETF RFC 5905** — NTP v4 [26] | Sincronización de relojes por red | El gateway sincroniza su hora por NTP, de modo que cada registro de SQLite y cada dato enviado a Ubidots lleva fecha y hora reales | [02e, sección 5.2](02e-Tablero-Web-y-Seguridad#52-tablas-de-sqlite) |

### 2.3 Hardware, ambiente e inteligencia artificial

| Estándar | Qué regula | Cómo se aplicó en el diseño | Dónde se ve |
|---|---|---|---|
| **NXP UM10204** — Bus I²C [13] | Direccionamiento y modo de operación del bus | BMP280 (0x76) y LCD (0x27) con direcciones distintas en modo estándar de 100 kHz; niveles lógicos de 3.3 V | [02d, sección 3.3](02d-Esquematico-ESP32) |
| **IEC 60529** — Grados de protección IP [11] | Protección de envolventes contra polvo y agua | Objetivo **IP67** para la versión de campo del nodo: protección total contra polvo y contra inmersión temporal, adecuada para un equipo instalado sobre un tanque o reservorio | [02a, sección 4](02a-Problema-y-Restricciones#4-restricciones-de-diseño-identificadas) |
| **FAO-56** [12] | Método de referencia para la evapotranspiración | Base conceptual del índice de evaporación y de la decisión de excluir la presión | [02c, sección 3.3](02c-Arquitectura-y-Logica-de-Fusion#33-índice-de-evaporación-potencial) |
| **ISO/IEC 23894:2023** — Gestión del riesgo en IA [27] | Identificación y tratamiento de riesgos de sistemas de IA | Riesgos identificados y su tratamiento: recomendación equivocada → la decisión final es de la autoridad y la IA no controla la alarma (CD-15); falla del servicio → el sistema sigue sin la IA (CD-16); falta de trazabilidad → cada pronóstico y recomendación queda en SQLite (CD-17); exposición de datos → solo se envían datos ambientales, sin datos personales | [02c, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial) |

---

## 3. Buenas prácticas de diseño electrónico

| Práctica | Aplicación | Qué evita |
|---|---|---|
| Adaptación de niveles lógicos | Divisor 1 kΩ / 2 kΩ en el ECHO del HC-SR04 (5 V → 3.3 V) | Dañar la entrada del ESP32, que no tolera 5 V |
| Protección de salidas del microcontrolador | Buzzer conmutado con 2N2222A; resistencia de 220 Ω en serie con cada LED | Pedirle a un GPIO más corriente de la que puede entregar |
| Pull-up en líneas de datos | 10 kΩ en el DATA del DHT22 | Lecturas erráticas por una línea flotante |
| Selección de periféricos compatibles con la radio | LDR en ADC1, porque el ADC2 no funciona con Wi-Fi activo [14] | Perder la lectura del LDR al encender el Wi-Fi |
| Falla segura | Sin eco persistente del ultrasónico → se asume tanque vacío y se alerta | Que un sensor dañado oculte un tanque vacío |

## 4. Buenas prácticas de software y comunicaciones

| Práctica | Aplicación | Qué evita |
|---|---|---|
| ISR mínima | La ISR solo notifica a una tarea; la lectura y la publicación se hacen fuera de la interrupción | Bloquear otras interrupciones y que el watchdog reinicie el ESP32 |
| Recursos compartidos protegidos | Mutex `mtxEstado` y `mtxI2C`; colas entre tareas | Datos corruptos cuando dos tareas usan el mismo recurso |
| QoS según la importancia del mensaje | QoS 0 para lecturas frecuentes; QoS 1 para órdenes; alertas con cola en el ESP32 y mensaje retenido | Perder una alerta sin recargar la red con confirmaciones de cada lectura |
| Almacenar y reenviar | SQLite antes de la nube; cola `pendientes` sin internet | Perder datos cuando se cae la conexión |
| Credenciales fuera del código | `secrets.h` y el archivo de configuración del gateway no se suben al repositorio | Publicar contraseñas, tokens o claves de API |
| Configuración separada del código | Parámetros del punto en `config.h` | Tener que modificar la lógica para instalar otro nodo |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Diagramas UML](02f-Diagramas-UML)
- ➡️ [Modelo de Negocio](02h-Modelo-de-Negocio)
- 🏠 [Home](Home)
