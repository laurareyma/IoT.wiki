# Estándares de Ingeniería y Criterios de Diseño

> Página 2g de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad).

---

## 1. Criterios de diseño

Los criterios se derivan de las restricciones del enunciado y de las restricciones identificadas por el equipo ([02a](02a-Problema-y-Restricciones#4-restricciones-de-diseño-identificadas)). Cada uno es verificable con una prueba del [protocolo](05-Autoevaluacion-Protocolo-de-Pruebas). Se redactaron siguiendo las características de un buen requisito de ISO/IEC/IEEE 29148 [23]: necesario, sin ambigüedad, verificable y trazable.

| ID | Criterio | Origen | Cómo se cumple | Verificación |
|---|---|---|---|---|
| CD-01 | La alerta física debe funcionar aunque no haya red | Seguridad de la comunidad; 02a | Fusión y actuación corren en el ESP32; el servidor web solo lee el estado | R-01 |
| CD-02 | Una alerta requiere nivel bajo **y** al menos un agravante (descenso o evaporación) | Criterio de alerta válida; 02a | Pesos 0.5 / 0.3 / 0.2 y umbral 0.65: el clima solo llega a 0.50 | C-03a a C-03e |
| CD-03 | Una lectura aislada no debe disparar ni apagar la alarma | Ruido del ultrasónico | Persistencia de 3 muestras e histéresis de 0.05 | C-05 |
| CD-04 | La medición debe mantener su periodo aunque el tablero esté en uso | Restricción 1 del enunciado | ISR de timer + tarea de medición dedicada en el núcleo 0; servidor asíncrono en su propia tarea (AsyncTCP) | C-01, C-02 |
| CD-05 | Una falla de sensor no debe bloquear el sistema ni ocultar un tanque vacío | Robustez | Se reusa el último valor válido; tras 3 fallas del ultrasónico se asume vacío | R-03 |
| CD-06 | Solo dispositivos autorizados de la WLAN pueden ver datos o actuar | Restricción 3 del enunciado | Filtro de subred/IP + Digest en todas las rutas | S-01 a S-06 |
| CD-07 | El tablero debe funcionar sin acceso a internet | La WLAN de la alcaldía puede estar aislada | Página y gráfica en la flash, sin CDN; hora calculada en el navegador sin NTP | T-01 |
| CD-08 | Un cambio en la alarma debe verse en el sitio y en el tablero en menos de 1 s | Respuesta a emergencias | Actuación cada 250 ms; evento SSE inmediato | T-03, T-06 |
| CD-09 | Costo de sensores y actuadores por nodo menor a 150.000 COP | Restricción económica; replicabilidad | Sensores de prototipado rápido: 101.100 COP | [02b](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos) |
| CD-10 | Replicar el nodo en otro punto solo debe requerir cambiar configuración | Escalabilidad | Pines, umbrales, pesos, altura del tanque y credenciales en `config.h` y `secrets.h` | Revisión de código |
| CD-11 | No se usa MQTT ni servicios en la nube | Restricción 3 del enunciado | Solo HTTP y SSE en la red local | X-04 |

---

## 2. Estándares aplicados

| Estándar | Qué regula | Cómo se aplicó en el diseño | Dónde se ve |
|---|---|---|---|
| **ISO/IEC 30141:2024** — Arquitectura de referencia IoT [20] | Dominios y entidades de un sistema IoT | La arquitectura se organizó según sus dominios: entidades físicas (tanque), sensado y actuación (sensores, LCD, buzzer), procesamiento en el borde (ESP32), acceso a recursos (servidor web) y usuario (autoridad en el tablero). Toda la computación ocurre en el borde, no en la nube | [02c, sección 2](02c-Arquitectura-y-Logica-de-Fusion#2-arquitectura-modular) |
| **IEEE 802.11** [15] | Red de área local inalámbrica | El ESP32 se conecta en modo estación (802.11 b/g/n, 2.4 GHz) con WPA2 a la WLAN de la alcaldía | [02e, sección 3](02e-Tablero-Web-y-Seguridad#3-conexión-a-la-red) |
| **IETF RFC 9110** — Semántica HTTP [16] | Métodos y códigos de estado | `GET` para consultar (sin efectos), `POST` para acciones que cambian el estado de la alarma; 401, 403, 404 y 409 con su significado estándar | [02e, sección 4](02e-Tablero-Web-y-Seguridad#4-api-del-servidor-embebido) |
| **IETF RFC 7616** — Autenticación HTTP Digest [17] | Autenticación con desafío y respuesta | Todas las rutas exigen Digest, por lo que la contraseña nunca viaja en texto claro | [02e, sección 7](02e-Tablero-Web-y-Seguridad#7-seguridad-acceso-solo-a-dispositivos-autorizados) |
| **WHATWG HTML** — Server-Sent Events [18] | Flujo de eventos del servidor al navegador | Eventos `lectura` y `alerta` por `/events`, con reconexión automática del navegador | [02e, sección 5](02e-Tablero-Web-y-Seguridad#5-tiempo-real-e-histórico) |
| **IETF RFC 8259** — JSON [19] | Formato de intercambio de datos | Respuestas de la API en JSON válido; `null` en lugar de `NaN` cuando un sensor no tiene dato, porque JSON no admite `NaN` | [02e, sección 4](02e-Tablero-Web-y-Seguridad#formato-de-apiestado-y-del-evento-lectura) |
| **IETF RFC 6762** — Multicast DNS [22] | Resolución de nombres en red local sin servidor DNS | El nodo responde como `monitor-hidrico.local` | [02e, sección 3](02e-Tablero-Web-y-Seguridad#3-conexión-a-la-red) |
| **NXP UM10204** — Bus I²C [13] | Direccionamiento y modo de operación del bus | BMP280 (0x76) y LCD (0x27) con direcciones distintas en modo estándar de 100 kHz; niveles lógicos de 3.3 V | [02d, sección 3.3](02d-Esquematico-ESP32) |
| **IEC 60529** — Grados de protección IP [11] | Protección de envolventes contra polvo y agua | Objetivo IP54 para la versión de campo (protección contra polvo y salpicaduras) | [02a, sección 4](02a-Problema-y-Restricciones#4-restricciones-de-diseño-identificadas) |
| **OMG UML 2.5.1** [21] | Notación de modelado | Diagramas de despliegue, módulos, secuencia, estados y actividad | [02f](02f-Diagramas-UML) |
| **ISO/IEC/IEEE 29148:2018** [23] | Ingeniería de requisitos | Redacción y trazabilidad de los criterios de diseño (sección 1) hacia las pruebas | Esta página |
| **FAO-56** [12] | Método de referencia para la evapotranspiración | Base conceptual del índice de evaporación y de la decisión de excluir la presión | [02c, sección 3.3](02c-Arquitectura-y-Logica-de-Fusion#33-índice-de-evaporación-potencial) |

---

## 3. Buenas prácticas de diseño electrónico

| Práctica | Aplicación |
|---|---|
| Adaptación de niveles lógicos | Divisor 1 kΩ / 2 kΩ en el ECHO del HC-SR04 (5 V → 3.3 V) |
| Protección de salidas del microcontrolador | Buzzer conmutado con 2N2222A; resistencia de 220 Ω en serie con cada LED |
| Pull-up en líneas de datos | 10 kΩ en el DATA del DHT22 |
| Selección de periféricos compatibles con la radio | LDR en ADC1, porque el ADC2 no funciona con Wi-Fi activo [14] |
| Falla segura | Sin eco persistente del ultrasónico → se asume tanque vacío y se alerta |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Diagramas UML](02f-Diagramas-UML)
- ➡️ [Modelo de Negocio](02h-Modelo-de-Negocio)
- 🏠 [Home](Home)
