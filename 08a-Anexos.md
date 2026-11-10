# Anexos

> Sección 8 de la documentación. Ver también: [Esquemáticos Completos](08b-Esquematicos-Completos), [Diagramas UML](02f-Diagramas-UML).

---

## A. Código fuente

Repositorio: [`laurareyma/IoT`](https://github.com/laurareyma/IoT)

| Ruta | Contenido |
|---|---|
| [`firmware/monitor_hidrico/`](https://github.com/laurareyma/IoT/tree/main/firmware/monitor_hidrico) | Firmware del nodo ESP32 (Challenge 2 + cliente MQTT del Challenge 3) |
| [`firmware/monitor_hidrico/README.md`](https://github.com/laurareyma/IoT/blob/main/firmware/monitor_hidrico/README.md) | Cómo compilar y cargar, librerías, API |
| [`gateway/`](https://github.com/laurareyma/IoT/tree/main/gateway) | Programa del gateway en Python (`gateway.py`), esquema de SQLite (`schema.sql`), sus 24 pruebas, configuración de Mosquitto (usuarios y lista de control de acceso) y servicio de systemd. Instalación en su [README](https://github.com/laurareyma/IoT/blob/main/gateway/README.md) |
| [`firmware/pruebas/`](https://github.com/laurareyma/IoT/tree/main/firmware/pruebas) | Pruebas unitarias de la lógica de fusión y de la alarma; `analizar_csv.py` para obtener estadísticas y gráficas del log serie |
| [`Anexos/reto1.ino`](https://github.com/laurareyma/IoT/blob/main/Anexos/reto1.ino) | Firmware del Challenge 1 (histórico) |

### Cómo compilar

1. Arduino IDE 2 con el core **esp32 by Espressif** 3.x; placa *ESP32 Dev Module*.
2. Librerías: `ESP Async WebServer` y `Async TCP` (autor ESP32Async), `DHT sensor library`, `Adafruit Unified Sensor`, `Adafruit BMP280 Library`, `LiquidCrystal I2C`, `PubSubClient` (Nick O'Leary).
3. Copiar `secrets.h.example` como `secrets.h` y completar la red, las credenciales del tablero y los datos del broker MQTT (IP de la Raspberry Pi, usuario y contraseña del nodo).
4. Ajustar `TANQUE_ALTURA_CM` en `config.h`.

La versión del Challenge 2 compilada con el core esp32 3.3.12 usa 1 053 171 bytes de flash (80 %) y 63 376 bytes de RAM estática (19 %); los reporta el compilador al final de la compilación. La versión con el cliente MQTT no se ha compilado en el computador de documentación (no tiene `arduino-cli`); se verificó la sintaxis de `mqtt_cliente.cpp` y se repitieron las 25 pruebas unitarias.

---

## B. Documentación del código por módulo

### B.1 `monitor_hidrico.ino` — Principal

| Función | Qué hace |
|---|---|
| `setup()` | Crea los mutex `mtxI2C` y `mtxEstado` y la cola `qLecturas`; inicia I²C, actuación, sensores y servidor; crea las dos tareas; arranca el timer y pide la primera medición |
| `onTimerMedicion()` | ISR del timer de hardware (en IRAM). Solo notifica a `TareaMedicion` con `vTaskNotifyGiveFromISR()` |
| `iniciarTimer()` | Configura el timer a 1 MHz con alarma periódica de `PERIODO_MEDICION_MS`; compatible con los cores 2.x y 3.x |
| `TareaMedicion()` | Núcleo 0, prioridad 3. Espera la ISR, registra el periodo real, lee los sensores y envía la lectura a la cola (si está llena, descarta la más antigua) |
| `TareaFusionAlerta()` | Núcleo 1, prioridad 2. Espera lecturas hasta 250 ms; procesa las que llegan y en cada ciclo actualiza LCD, LEDs y buzzer |
| `procesarLectura()` | Fusión, máquina de alarma, histórico y eventos (con `mtxEstado`); imprime la línea CSV y publica los eventos SSE |
| `alarmaSilenciar()` / `alarmaRearmar()` | Llamadas por el servidor web; cambian el estado de la alarma y registran la IP del cliente |
| `alarmaSilenciarRemoto()` / `alarmaRearmarRemoto()` | Llamadas por `TareaMQTT` al recibir una orden del tablero global; registran "Ubidots" como origen |
| `loop()` | Llama a `servidorMantener()` cada segundo; no publica nada (la transmisión está en `TareaMQTT`) |

### B.2 `sensores.cpp` — Adquisición

| Función | Qué hace |
|---|---|
| `sensoresIniciar()` | Configura pines, ADC de 12 bits, DHT22 y BMP280 (modo normal, sobremuestreo ×2 / ×16, filtro ×16). Devuelve `false` si no encuentra el BMP280 |
| `leerDistanciaCM()` | Pulso de 10 µs en TRIG; mide el eco con `pulseIn` (tiempo máximo 30 ms); distancia = duración × 0.0343 / 2. Devuelve `NAN` si no hay eco o si queda fuera de 2–400 cm |
| `sensoresLeer()` | Nivel = altura del tanque − distancia. Si no hay eco reusa el último nivel, y tras `FALLOS_NIVEL_MAX` (3) fallos seguidos asume 0 cm (falla segura). Para el DHT22 y el BMP280 reusa el último valor válido. Lee el BMP280 tomando `mtxI2C` |

### B.3 `fusion.cpp` — Fusión y alarma

| Función / clase | Qué hace |
|---|---|
| `VentanaNivel` | Buffer circular de 6 niveles. `tasaDescenso()` = (más antiguo − más reciente) / 5 intervalos; devuelve 0 hasta que la ventana se llena |
| `calcularIndiceEvaporacion()` | `e = (fT + fH + fR) / 3`, cada factor limitado a [0, 1]; si el DHT22 no tiene dato, sus factores valen 0 |
| `calcularRiesgo()` | `0.5·(1 − n) + 0.3·t + 0.2·e`, limitado a [0, 1] |
| `estimarCausa()` | `FUGA` si t ≥ 0.5 y e < 0.4; `EVAPORACION` si t ≥ 0.1 y e ≥ 0.6 |
| `fusionar()` | Aplica todo lo anterior a una lectura y devuelve un `ResultadoFusion` |
| `MaquinaAlarma::actualizar()` | NORMAL/PRECAUCION → ALERTA tras 3 muestras > 0.65 con la ventana llena; ALERTA/SILENCIADA → PRECAUCION o NORMAL cuando el riesgo baja de 0.60 |
| `silenciar()` / `rearmar()` | ALERTA → SILENCIADA y SILENCIADA → ALERTA; devuelven `false` si la transición no aplica |

Este módulo no accede al hardware, así que se prueba en el computador (sección C).

### B.4 `actuacion.cpp` — Alerta in situ

| Función | Qué hace |
|---|---|
| `actuacionIniciar()` | Configura LEDs y buzzer; inicia el LCD y muestra el mensaje de arranque |
| `actuacionActualizar()` | Semáforo según el estado; buzzer intermitente (500 ms) solo en ALERTA; LCD rotativo de 4 pantallas cada 2.5 s |
| `escribirLinea()` | Escribe una línea del LCD solo si cambió, sin `lcd.clear()`, para evitar parpadeo; toma `mtxI2C` |

### B.5 `historico.cpp` — Histórico y eventos

| Función | Qué hace |
|---|---|
| `historicoAgregar()` | Guarda un `Registro` de 32 bytes en un buffer circular de 360 posiciones |
| `historicoEscribirJSON()` | Escribe las últimas *n* muestras en formato de columnas; `null` para valores NaN |
| `eventoAgregar()` | Guarda un evento con hora (buffer de 20) y lo imprime por serie |
| `eventosEscribirJSON()` | Lista los eventos del más reciente al más antiguo |

Quien llama estas funciones debe tener tomado `mtxEstado`.

### B.6 `servidor.cpp` — Servidor web

| Función | Qué hace |
|---|---|
| `servidorIniciar()` | Wi-Fi en modo estación sin ahorro de energía, reconexión automática, mDNS y rutas |
| `configurarRutas()` | Middleware de filtro de IP (403), middleware Digest (401) y rutas de la API; ver [02e](02e-Tablero-Web-y-Seguridad#62-api-del-servidor-embebido) |
| `ipPermitida()` | Misma subred del ESP32 y, si `FILTRAR_POR_LISTA`, IP en `IPS_AUTORIZADAS` |
| `escribirEstadoJSON()` | Serializa el estado actual; con el identificador del nodo, también arma el mensaje MQTT `lectura` |
| `servidorPublicarLectura()` / `servidorPublicarAlerta()` | Envía los eventos SSE `lectura` y `alerta` si hay clientes conectados |
| `servidorMantener()` | Si no hay Wi-Fi, reintenta cada 10 s |

### B.7 `mqtt_cliente.cpp` — Transmisión MQTT

Primera versión: Ana María Cordero (cliente PubSubClient, reintento de conexión y JSON de la medición). Temas y QoS en [02e, sección 4](02e-Tablero-Web-y-Seguridad#4-comunicación-mqtt-nodo--gateway).

| Función | Qué hace |
|---|---|
| `mqttIniciar()` | Arma los temas `sabana/<nodo>/...`, configura el broker, el *keep-alive* (15 s) y el tiempo máximo de espera (5 s), crea la cola `qMQTT` y `TareaMQTT` (núcleo 0, prioridad 1) |
| `TareaMQTT()` | Espera el aviso de una lectura nueva o 100 ms; reconecta cada 5 s si hace falta; atiende las órdenes; publica los cambios de `qMQTT` en orden y luego la lectura |
| `conectarBroker()` | Se conecta con usuario y contraseña (si están en `secrets.h`) y *Last Will* `desconectado`; publica `en_linea` y se suscribe a `cmd/alarma`. Si falla, imprime el código de error de PubSubClient |
| `alRecibirOrden()` | `silenciar` o `rearmar` → `alarmaSilenciarRemoto()` / `alarmaRearmarRemoto()`; una orden que no aplica se rechaza |
| `mqttAvisarLectura()` | Lo llama `TareaFusionAlerta` después de cada medición |
| `mqttAvisarCambioAlarma()` | Deja un cambio de estado en `qMQTT`; no bloquea |
| `mqttConectado()` | Estado de la conexión para `/api/diag` |

### B.8 `tablero_html.h` — Tablero

Página HTML/CSS/JS de ~11 KB guardada en la flash. Carga el estado, el histórico y los eventos; se suscribe a `/events`; dibuja la gráfica en SVG; maneja los botones de silenciar y rearmar y el sonido de alerta (Web Audio). Modo claro y oscuro según el sistema.

### B.9 `config.h`, `tipos.h`, `recursos.h`, `sistema.h`

Configuración del punto de monitoreo, estructuras de datos compartidas, mutex y estado global. Toda constante ajustable está en `config.h`, con su justificación en [02c, sección 3.2](02c-Arquitectura-y-Logica-de-Fusion#32-parámetros-y-umbrales-de-todas-las-variables).

### B.10 `gateway/gateway.py` — Gateway (Raspberry Pi)

| Componente | Qué hace |
|---|---|
| `BaseDatos` | SQLite en modo WAL con las tablas `lecturas`, `eventos`, `predicciones` y `pendientes`; índice por nodo y hora; promedio por minuto con una consulta |
| `Gateway._local_mensaje()` | Recibe `sabana/#` de Mosquitto: guarda cada lectura antes de cualquier otra cosa (CD-06); las alertas y la conexión van a Ubidots de inmediato |
| `Gateway.enviar_promedios()` | Al cerrar cada minuto, envía a Ubidots el promedio de cada variable con la hora de ese minuto |
| `Gateway.publicar_ubidots()` / `reenviar_pendientes()` | Publica por MQTT sobre TLS; sin conexión guarda en `pendientes` y reenvía en orden al volver (CD-07) |
| `Gateway._ubi_mensaje()` | Interruptor `silenciar` de Ubidots → `sabana/<nodo>/cmd/alarma`; registra el origen y devuelve el interruptor a 0 |
| `pronosticar()` / `regresion_lineal()` | Casos de [02c, sección 4.2](02c-Arquitectura-y-Logica-de-Fusion#42-pronóstico-de-horas-hasta-el-nivel-crítico), en orden; excluye las lecturas sin eco del HC-SR04 |
| `recomendar()` / `consultar_gemini()` / `recomendacion_plantilla()` | API de Gemini con respuesta en JSON y 10 s como máximo; si falla, plantilla de [02c, sección 4.4](02c-Arquitectura-y-Logica-de-Fusion#44-si-la-api-de-gemini-falla) |
| `AvisosTelegram` / `texto_alerta()` | Avisos de Telegram de cada cambio de estado de la alarma y de la desconexión de un nodo, en un hilo propio y con 3 reintentos ([02e, sección 8.1](02e-Tablero-Web-y-Seguridad#81-notificaciones)) |

Pruebas: `python3 test_gateway.py` (24 pruebas; no necesitan red ni hardware).

---

## C. Pruebas unitarias de la lógica

`firmware/pruebas/test_fusion.cpp` verifica en el computador, sin ESP32:

- los 5 escenarios de riesgo C-03a a C-03e del protocolo;
- el ejemplo de evaporación de la página 02c (T = 30 °C, HR = 30 %, LDR = 3500 → 0.785) y el caso sin dato del DHT22;
- la causa probable en los tres casos;
- la tasa de descenso de la ventana móvil;
- las transiciones de la máquina de alarma: persistencia, histéresis, silenciar, rearmar, rearme automático y el bloqueo mientras la ventana no está llena.

```
c++ -std=c++17 -I stub -I ../monitor_hidrico test_fusion.cpp ../monitor_hidrico/fusion.cpp -o test_fusion && ./test_fusion
```

Resultado: **25 de 25 pruebas superadas**.

---

## D. Actas de reunión

Las actas están en [Actas de Reunión](08c-Actas-de-Reunion).

| Fecha | Tema principal | Enlace |
|---|---|---|
| 03/11/2026 | Inicio del Challenge 3 | [Acta 01](08c-Actas-de-Reunion#acta-01--inicio-del-challenge-3) |
| 06/11/2026 | Seguimiento del avance | [Acta 02](08c-Actas-de-Reunion#acta-02--seguimiento-del-avance) |

---

## E. Material complementario

- [Esquemáticos completos](08b-Esquematicos-Completos)
- Archivos STL de la carcasa: [`archivos/carcasa/`](08b-Esquematicos-Completos#2-archivos-fuente)
- Fotos del montaje y archivos CSV de las pruebas: no se incluyen en esta entrega, porque el protocolo con el hardware no se ejecutó formalmente ([05](05-Autoevaluacion-Protocolo-de-Pruebas))

---

## Navegación

- ⬅️ [Referencias](07-Referencias)
- ➡️ [Esquemáticos Completos](08b-Esquematicos-Completos)
- 🏠 [Home](Home)
