# Configuración Experimental

> Sección 3 de la documentación. Ver también: [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas), [Resultados y Análisis](04-Resultados-y-Analisis).

---

## 1. Objetivo

Reproducir en laboratorio las condiciones de un punto de almacenamiento de agua en Sabana Centro para validar cada requisito del enunciado: medición, fusión, alerta en el sitio, tableros local y global, comunicación MQTT, almacenamiento en el gateway, módulo de IA y acceso restringido. La instalación sobre un cuerpo de agua real requeriría permiso de la CAR ([02a](02a-Problema-y-Restricciones#4-restricciones-de-diseño-identificadas)), así que el punto se simula con una maqueta.

---

## 2. Maqueta del punto de monitoreo

| Elemento | Descripción |
|---|---|
| Tanque | Recipiente de la maqueta. Tipo, material y dimensiones: no registrados en esta entrega |
| Altura sensor–fondo (`TANQUE_ALTURA_CM`) | 100 cm en `config.h` (valor por defecto del firmware). Se ajusta a la altura medida con la regla antes de ejecutar el protocolo (paso 2 de la sección 8) |
| Montaje del HC-SR04 | En la tapa, apuntando perpendicular a la superficie del agua, a 2 cm o más del nivel máximo (distancia mínima de medición del sensor) |
| Ubicación del DHT22, BMP280 y LDR | Fuera del tanque, junto a la maqueta; el LDR orientado hacia la fuente de luz |
| Carcasa del circuito | Carcasa de laboratorio diseñada para impresión 3D, con aberturas para los sensores, el LCD y los LEDs ([08b, sección 3](08b-Esquematicos-Completos#3-carcasa-del-prototipo)) |
| Alimentación | 5 V por USB (computador o fuente), sin batería ([02e, sección 10](02e-Tablero-Web-y-Seguridad#10-trade-offs-de-diseño)) |

Esta entrega no incluye fotos del montaje real; los renders de la carcasa están en [Esquemáticos completos](08b-Esquematicos-Completos#3-carcasa-del-prototipo).

---

## 3. Cómo se simula cada condición

| Condición real | Cómo se simula en la maqueta | Variable afectada | Pruebas |
|---|---|---|---|
| Consumo normal | Retirar agua lentamente (vaso o jeringa, pocos cm por minuto) | Nivel, tasa baja | C-03a, C-03b |
| Fuga o sobreconsumo | Vaciar rápido con una llave, un sifón o una manguera | Tasa alta con clima normal | C-03d |
| Calor seco con radiación alta (El Niño) | Lámpara incandescente o secador de pelo sobre el DHT22 y el LDR | Temperatura ↑, humedad ↓, LDR ↑ | C-03c, C-03e |
| Noche o día nublado | Cubrir el LDR | LDR ↓ | P-04 |
| Ola en la superficie | Agitar el agua durante una muestra | Lectura aislada del nivel | C-05 |
| Falla de sensor | Desconectar el DHT22 o tapar el HC-SR04 | Validez de las lecturas | R-03 |
| Caída de la red de la alcaldía | Apagar el router o el hotspot | Conectividad | R-01, R-02 |
| Caída de internet (la WLAN sigue activa) | Desconectar el cable de internet del router o apagar los datos del hotspot | Envío a Ubidots y llamadas a Gemini | M-04, IA-03 |
| Caída del gateway | Apagar la Raspberry Pi | MQTT, SQLite, tablero global | R-06 |
| Falla de la API de IA | Clave de API inválida o dirección de la API bloqueada en la Raspberry Pi | Recomendación del tablero global | IA-03 |

---

## 4. Red y dispositivos cliente

| Elemento | Configuración |
|---|---|
| WLAN (simula la red de la alcaldía) | Router o hotspot de 2.4 GHz con WPA2 y salida a internet. Modelo y SSID: no registrados en esta entrega |
| IP del ESP32 | Asignada por DHCP; se lee en el LCD y en el Monitor Serie. Valor: no registrado en esta entrega |
| Subred | La del router de pruebas; se configura en el filtro de IP del firmware. Valor: no registrado en esta entrega |
| Cliente autorizado 1 | PC en la WLAN, con navegador web |
| Cliente autorizado 2 | Celular en la WLAN, con navegador web |
| Cliente no autorizado (S-04) | Celular en la WLAN cuya IP se excluye de `IPS_AUTORIZADAS` para la prueba |
| Cliente fuera de la red (S-05, N-01) | Celular con datos móviles |

---

## 5. Gateway, nube e IA

| Elemento | Configuración |
|---|---|
| Gateway | Raspberry Pi en la misma WLAN que el ESP32 ([02c, sección 1.2](02c-Arquitectura-y-Logica-de-Fusion#12-gateway)), con hora sincronizada por NTP |
| Broker MQTT | Mosquitto en la Raspberry Pi, con usuario y contraseña por cliente y lista de control de acceso ([02e, sección 9](02e-Tablero-Web-y-Seguridad#9-seguridad)) |
| Base de datos | SQLite en la microSD de la Raspberry Pi: tablas `lecturas`, `eventos`, `predicciones` y `pendientes` ([02e, sección 5.2](02e-Tablero-Web-y-Seguridad#52-tablas-de-sqlite)) |
| Programa del gateway | Python: suscripción MQTT, SQLite, promedio por minuto, envío a Ubidots y módulo de IA |
| Plataforma IoT | Ubidots, por MQTT sobre TLS (puerto 8883), con tablero global de acceso restringido |
| Notificaciones | Bot de Telegram (creado con @BotFather): el gateway envía los avisos al chat o grupo del personal autorizado. El plan de Ubidots no incluye la acción Telegram |
| IA | API de Gemini, llamada desde el gateway cada 5 min ([02c, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial)) |
| Herramientas de prueba | `mosquitto_sub` y `mosquitto_pub`, `sqlite3`, cronómetro o video para medir tiempos |

Modelo de la Raspberry Pi, versión del sistema operativo y versiones de Mosquitto y Python: no registrados en esta entrega.

---

## 6. Instrumentos de referencia

| Variable | Instrumento de referencia | Resolución |
|---|---|---|
| Nivel del agua | Regla o cinta métrica fijada al tanque | 1 mm |
| Temperatura y humedad | Termohigrómetro de referencia (equipo concreto no registrado en esta entrega) | La del instrumento usado |
| Presión | Estación IDEAM más cercana o barómetro, ajustando por altitud (P-03) | La de la fuente usada |
| Tiempo | Marcas de tiempo del firmware (`t_ms`) y consola del navegador | 1 ms |

---

## 7. Software y registro de datos

| Herramienta | Versión | Uso |
|---|---|---|
| `arduino-cli` / Arduino IDE | Versión no registrada | Compilar y cargar el firmware |
| Core esp32 (Espressif) | 3.3.12 | Plataforma del ESP32 |
| Firmware | `firmware/monitor_hidrico` | Ver [Anexos](08a-Anexos#a-código-fuente) |
| Monitor Serie (115200 baudios) | — | Registro CSV de cada medición |
| `firmware/pruebas/analizar_csv.py` | — | Estadísticas y gráficas a partir del CSV |
| Navegador web (PC y celular) | — | Tablero local y global; consola de desarrollador para medir latencia (T-03) |
| `curl` | — | Pruebas de seguridad sin navegador (S-03) |

**Parámetros del firmware durante las pruebas:** periodo de medición de 5 s, ventana de 6 muestras, pesos 0.5 / 0.3 / 0.2, umbrales 0.40 / 0.65, histéresis 0.05, persistencia de 3 muestras. Si algún parámetro se cambió para una prueba, se indica en su resultado.

---

## 8. Procedimiento general

1. Armar el circuito y revisar el [checklist de armado](02d-Esquematico-ESP32#5-checklist-de-armado-antes-de-energizar).
2. Medir con la regla la altura sensor–fondo y configurarla en `TANQUE_ALTURA_CM`.
3. Cargar el firmware, abrir el Monitor Serie y anotar la IP que aparece en el LCD.
4. Esperar 30 s para que se llene la ventana móvil (`ventana_llena = true` en el tablero).
5. Encender la Raspberry Pi, verificar con `mosquitto_sub -v -t 'sabana/#'` que llegan las lecturas y abrir el tablero de Ubidots.
6. Ejecutar cada prueba del [protocolo](05-Autoevaluacion-Protocolo-de-Pruebas) en el orden P → C → A → T → S → R → M → N → IA → X, guardando el CSV de cada una con el nombre de la prueba (ej. `C-03c.csv`).
7. Procesar cada CSV con `analizar_csv.py`, pegar las tablas en [Resultados](04-Resultados-y-Analisis) y subir las gráficas y los CSV a los anexos.

---

## Navegación

- ⬅️ [Modelo de Negocio](02h-Modelo-de-Negocio)
- ➡️ [Resultados y Análisis](04-Resultados-y-Analisis)
- 🏠 [Home](Home)
