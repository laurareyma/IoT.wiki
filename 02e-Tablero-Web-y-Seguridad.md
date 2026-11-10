# Tableros de Control, Comunicación MQTT y Seguridad

> Página 2e de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Diagramas UML](02f-Diagramas-UML), [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas). Código: [`firmware/monitor_hidrico`](https://github.com/laurareyma/IoT/tree/main/firmware/monitor_hidrico).

Esta página describe cómo viajan los datos desde el nodo hasta las autoridades y quién puede verlos o actuar sobre la alarma:

| Sección | Contenido |
|---|---|
| 1 | Requisitos del enunciado y decisión de diseño |
| 2 | Recorrido de los datos |
| 3 | Tareas concurrentes en el ESP32 |
| 4 | Comunicación MQTT nodo ↔ gateway |
| 5 | Gateway: SQLite, procesamiento y envío a la nube |
| 6 | Tablero local (servidor embebido en el ESP32) |
| 7 | Tablero global (Ubidots) |
| 8 | Notificaciones y control remoto de la alarma |
| 9 | Seguridad |
| 10 | Trade-offs de diseño |

---

## 1. Requisitos del enunciado y decisión de diseño

| # | Requisito (Challenge 3) | Decisión de diseño |
|---|---|---|
| R1 | Medición y transmisión en ISR o hilos independientes del principal | Timer de hardware + `TareaMedicion`; publicación MQTT en `TareaMQTT`, una tarea FreeRTOS aparte (sección 3) |
| R2 | Datos del nodo al gateway por MQTT | Cliente MQTT en el ESP32 hacia el broker **Mosquitto** en la Raspberry Pi (sección 4) |
| R3 | Datos almacenados en una base de datos local antes de la nube | Cada mensaje se guarda en **SQLite** en el gateway antes de reenviarse (sección 5) |
| R4 | Datos procesados localmente antes de enviarse a la plataforma IoT | El gateway promedia las lecturas de cada minuto y envía de inmediato los cambios de estado de la alarma (sección 5.3) |
| R5 | Gateway a la nube por MQTT | El gateway publica en el broker MQTT de **Ubidots** con TLS (sección 5.4) |
| R6 | Tablero local en un servidor web embebido en la WLAN | `ESPAsyncWebServer` en el ESP32, sin cambios frente al Challenge 2 (sección 6) |
| R7 | Tablero global consultable desde cualquier lugar de Colombia | Tablero en Ubidots (sección 7) |
| R8 | Valor actual, histórico, alertas y notificaciones en ambos tableros | Local: API + SSE. Global: widgets de Ubidots y eventos con notificación (secciones 6–8) |
| R9 | Desactivar las alarmas físicas | Local: `POST /api/alarma/silenciar`. Global: interruptor en Ubidots que llega al ESP32 por MQTT a través del gateway (sección 8) |
| R10 | Acceso solo para usuarios autorizados | Una protección por cada punto de acceso: tablero local, broker, enlace a la nube y tablero global (sección 9) |
| R11 | Resultado del módulo de IA visible para las autoridades | El pronóstico y la recomendación se publican en el tablero global (sección 7) |

---

## 2. Recorrido de los datos

```mermaid
flowchart LR
    subgraph NODO["ESP32 (punto de monitoreo)"]
        M["TareaMedicion<br/>+ fusión"] --> A["Alarma in situ<br/>LCD · LEDs · buzzer"]
        M --> WS["Tablero local<br/>HTTP + SSE"]
        M --> TQ["TareaMQTT"]
    end
    subgraph GW["Raspberry Pi (gateway)"]
        MOS["Broker Mosquitto"] --> PG["Programa del gateway"]
        PG --> DB[("SQLite")]
        PG --> IA["Módulo de IA<br/>pronóstico + Gemini"]
    end
    subgraph NUBE["Ubidots"]
        UB["Broker MQTT<br/>Ubidots"] --> TG["Tablero global"]
    end
    TQ -- "MQTT · WLAN" --> MOS
    MOS -- "orden silenciar" --> TQ
    PG -- "MQTT + TLS · internet" --> UB
    UB -- "interruptor silenciar" --> PG
    WS <-- "WLAN alcaldía" --> CL["PC / celular<br/>en la WLAN"]
    TG <-- "internet" --> CR["PC / celular<br/>en cualquier lugar"]
```

1. El ESP32 mide, calcula el riesgo y actualiza la alarma **antes** de enviar cualquier dato. Así la alarma no depende de la red.
2. El ESP32 publica la lectura por MQTT en el broker del gateway.
3. El gateway guarda la lectura en SQLite.
4. Cada minuto, el gateway promedia las lecturas, agrega el resultado del módulo de IA y lo envía a Ubidots. Los cambios de estado de la alarma se envían de inmediato.
5. Una orden de silenciar hace el camino inverso: Ubidots → gateway → ESP32.

---

## 3. Tareas concurrentes en el ESP32

La medición corre en una tarea propia, activada por la interrupción de un timer de hardware. La publicación MQTT corre en otra tarea, para que un broker lento o caído no retrase la medición ni la alarma.

| Tarea / rutina | Núcleo | Prioridad | Función |
|---|---|---|---|
| `onTimerMedicion()` (ISR) | — | — | Se dispara cada `PERIODO_MEDICION_MS` (5 s) y solo notifica a `TareaMedicion` con `vTaskNotifyGiveFromISR()` |
| `TareaMedicion` | 0 | 3 | Lee HC-SR04, DHT22, BMP280 y LDR; envía una estructura `Lectura` a la cola `qLecturas`; mide el periodo real para el diagnóstico |
| `TareaFusionAlerta` | 1 | 2 | Espera lecturas con un tiempo máximo de 250 ms. Con cada lectura calcula el riesgo, actualiza la alarma, guarda en el histórico, publica el evento SSE, deja los cambios de estado de la alarma en la cola `qMQTT` y avisa a `TareaMQTT` que hay una lectura nueva. En cada ciclo de 250 ms actualiza LCD, LEDs y buzzer |
| `TareaMQTT` | 0 | 1 | Mantiene la conexión con el broker, publica la última lectura y los cambios de `qMQTT`, y recibe las órdenes del gateway. Si el broker no responde, reintenta cada 5 s sin bloquear las demás tareas (`mqtt_cliente.cpp`) |
| Servidor web (`AsyncTCP`) | la define la librería | la define la librería | Atiende HTTP y SSE sin bloquear las otras tareas |
| `loop()` | 1 | 1 | Solo vigila la conexión Wi-Fi y reconecta cada 10 s si se cayó |

`TareaMQTT` tiene la prioridad más baja del núcleo 0: si coincide con una medición, la medición siempre va primero.

**¿Por qué la ISR no lee los sensores directamente?** El DHT22 tarda unos 5 ms en entregar un dato con tiempos precisos, y el BMP280 y el LCD usan el bus I²C. Ninguna de esas operaciones puede ejecutarse dentro de una ISR en el ESP32: bloquearía las demás interrupciones y el watchdog reiniciaría el chip. La ISR solo marca el instante de medición y la tarea hace el trabajo lento. Por la misma razón, la ISR tampoco publica por MQTT.

**Datos compartidos:**

| Recurso | Protección | Quién lo usa |
|---|---|---|
| Estado actual, histórico y eventos | Mutex `mtxEstado` | Escribe `TareaFusionAlerta`; leen el servidor web, `TareaMQTT` y la tarea de Wi-Fi |
| Bus I²C (BMP280 + LCD) | Mutex `mtxI2C` | El BMP280 se lee desde el núcleo 0 y el LCD se escribe desde el núcleo 1 |
| Lecturas entre tareas | Cola `qLecturas` (4 posiciones) | Si se llena, se descarta la más antigua y se cuenta en el diagnóstico |
| Cambios de estado de la alarma por publicar | Cola `qMQTT` (16 posiciones) | Esperan hasta que el broker responda; solo si la cola se llena se descarta el cambio más antiguo. Las lecturas no se encolan: con el broker caído se pierden y la siguiente las reemplaza |

---

## 4. Comunicación MQTT nodo ↔ gateway

### 4.1 Temas

Cada nodo usa su identificador (`<nodo>`, por ejemplo `tanque01`) en el tema. Así, un mismo gateway puede atender varios puntos de monitoreo sin cambiar el programa.

| Tema | Dirección | QoS | Retenido | Contenido |
|---|---|---|---|---|
| `sabana/<nodo>/lectura` | ESP32 → gateway | 0 | No | JSON de cada medición (cada 5 s) |
| `sabana/<nodo>/alerta` | ESP32 → gateway | 0, con cola en el ESP32 | Sí | JSON al cambiar el estado de la alarma (entrar en ALERTA, silenciar, rearmar, volver a NORMAL): `nodo`, `t`, `estado`, `riesgo`, `causa` y `origen` (`automatico`, `tablero_local` o `ubidots`) |
| `sabana/<nodo>/conexion` | ESP32 → gateway | 1 | Sí | `en_linea` al conectarse; `desconectado` como *Last Will* si el nodo se cae |
| `sabana/<nodo>/cmd/alarma` | gateway → ESP32 | 1 (el ESP32 se suscribe con QoS 1) | No | `silenciar` o `rearmar` |

**Por qué estos niveles de QoS:**

- **Lecturas con QoS 0:** llega una cada 5 s. Si se pierde una, la siguiente la reemplaza, y el ESP32 la conserva en su histórico local.
- **Órdenes con QoS 1:** perder una orden de silenciar sí tiene consecuencias. QoS 1 garantiza que llega al menos una vez. Un duplicado no causa problemas: silenciar una alarma que ya está silenciada se rechaza (sección 8).
- **Alertas con cola y mensaje retenido:** la librería del ESP32 (PubSubClient) solo publica con QoS 0. Para no perder una alerta, cada cambio de estado espera en la cola `qMQTT` hasta publicarse con la conexión activa, y se publica retenido: si el gateway se reinicia, recibe el último estado apenas se suscribe. Lo que QoS 0 no cubre es la pérdida de un mensaje justo cuando se cae la conexión; publicar alertas con QoS 1 requiere cambiar de librería ([trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro#3-trabajo-futuro)).
- **Last Will:** si el ESP32 pierde la conexión sin avisar, el broker publica `desconectado` por él, y el tablero global muestra que el nodo dejó de reportar.

### 4.2 Formato del mensaje `lectura`

Es el mismo JSON de `/api/estado` (sección 6.2), con el identificador del nodo:

```json
{
  "nodo": "tanque01", "t": 610000,
  "nivel_cm": 14.2, "nivel_pct": 14.2, "tasa_cm_muestra": 1.60,
  "temp_c": 29.4, "hum_pct": 34.0, "presion_hpa": 752.1, "ldr": 3320,
  "evaporacion": 0.720, "riesgo": 0.669,
  "estado": "ALERTA", "causa": "EVAPORACION",
  "sensores": { "nivel": true, "dht22": true, "bmp280": true }
}
```

Usar el mismo formato en la API local y en MQTT evita mantener dos versiones de la misma información.

---

## 5. Gateway: SQLite, procesamiento y envío a la nube

### 5.1 Componentes en la Raspberry Pi

| Componente | Función |
|---|---|
| Mosquitto | Broker MQTT local; recibe los mensajes de los nodos |
| Programa del gateway (Python) | Se suscribe a `sabana/#`, guarda en SQLite, procesa y reenvía a Ubidots; recibe las órdenes de Ubidots |
| SQLite | Base de datos en un archivo del gateway |
| Módulo de IA | Calcula el pronóstico y pide la recomendación a Gemini (ver [Arquitectura, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial)) |

### 5.2 Tablas de SQLite

| Tabla | Campos principales | Para qué |
|---|---|---|
| `lecturas` | nodo, hora de llegada (UTC), `t` del nodo, nivel, temperatura, humedad, presión, LDR, evaporación, riesgo, estado, causa y validez de cada sensor (`nivel_ok`, `dht_ok`, `bmp_ok`) | Histórico completo (una fila por medición, cada 5 s). Los promedios por minuto que usan Ubidots y el módulo de IA se calculan a partir de esta tabla agrupando por minuto |
| `eventos` | nodo, hora, tipo (alerta, silenciar, rearmar, conexión), origen (tablero local, Ubidots, automático) | Trazabilidad de quién actuó sobre la alarma |
| `predicciones` | nodo, hora, horas hasta el nivel crítico, recomendación, modelo usado | Registro de lo que dijo la IA y cuándo |
| `pendientes` | tema y mensaje para Ubidots (con la marca de tiempo original), hora | Cola de envío cuando no hay internet |

La base de datos usa el modo WAL de SQLite, que reduce el riesgo de corrupción de la microSD ante un corte de energía, y un índice por nodo y hora. Las lecturas en que el HC-SR04 no dio eco quedan guardadas, pero el módulo de IA no las usa: el firmware asume tanque vacío en ese caso y eso falsearía el pronóstico. Código: [`gateway/gateway.py`](https://github.com/laurareyma/IoT/blob/main/gateway/gateway.py).

El gateway tiene hora real (NTP), así que cada registro queda con fecha y hora. Así se resuelve una limitación del Challenge 2: el histórico del ESP32 está en RAM, cubre solo 30 min y se pierde al reiniciar.

### 5.3 Procesamiento local antes de enviar

| Dato | Qué hace el gateway | Por qué |
|---|---|---|
| Lecturas | Promedia las lecturas de cada minuto (12 muestras) y envía un solo valor por variable | Reduce el tráfico hacia la nube y se ajusta a los límites de envío del plan de Ubidots; para el tablero global, un dato por minuto es suficiente |
| Estado de la alarma | Lo envía de inmediato al cambiar | Una alerta no puede esperar al promedio del minuto |
| Conexión del nodo | Envía `0` o `1` al cambiar | El tablero global muestra si el nodo está reportando |
| Pronóstico de la IA | Se recalcula cada 5 min y se envía con su recomendación | Ver [Arquitectura, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial) |

### 5.4 Envío a Ubidots

- **Protocolo:** MQTT sobre TLS (puerto 8883) al broker de Ubidots.
- **Autenticación:** token del dispositivo, guardado en un archivo de configuración del gateway que no se sube al repositorio.
- **Publicación:** tema `/v1.6/devices/<nodo>` con un JSON por variable (`nivel_pct`, `temp_c`, `hum_pct`, `presion_hpa`, `evaporacion`, `riesgo`, `estado_alarma`, `horas_restantes`, `nodo_en_linea`).
- **Sin internet:** los mensajes se guardan en `pendientes` y se envían en orden cuando vuelve la conexión, con su marca de tiempo original. Así el histórico en Ubidots no queda con huecos.

---

## 6. Tablero local (servidor embebido en el ESP32)

El tablero local se mantiene igual que en el Challenge 2. Es el que usa el operador en el sitio y funciona aunque no haya internet ni gateway.

### 6.1 Conexión a la red

- **Modo:** estación (STA), conectado al SSID de la alcaldía con WPA2. Las credenciales están en `secrets.h`, que no se sube al repositorio.
- **Dirección:** reserva DHCP en el router para que el ESP32 siempre tenga la misma IP. También responde en `http://monitor-hidrico.local` por mDNS (RFC 6762 [22]): el ESP32 anuncia ese nombre en la red local, sin necesidad de un servidor DNS. Funciona en la mayoría de PCs y en iPhone, pero no siempre en Android.
- **Dónde ver la IP:** en el LCD (pantalla de estado) y en el Monitor Serie.
- **Reconexión:** si la red se cae, `loop()` reintenta cada 10 s y el registro de eventos anota la desconexión y la reconexión. **La alerta física no depende de la red.**

### 6.2 API del servidor embebido

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/` | Tablero (HTML guardado en la flash) |
| GET | `/api/estado` | JSON con la última lectura, el riesgo, el estado de la alarma, la causa probable y el estado de cada sensor |
| GET | `/api/historico?n=120` | Últimas *n* mediciones (máx. 360) |
| GET | `/api/eventos` | Últimos 20 eventos, del más reciente al más antiguo |
| GET | `/api/diag` | Periodo real de medición (mínimo, máximo, último), memoria libre, señal Wi-Fi, clientes SSE conectados y estado de la conexión MQTT |
| GET | `/events` | Flujo SSE con eventos `lectura` (cada medición) y `alerta` (al entrar en ALERTA) |
| POST | `/api/alarma/silenciar` | Apaga el buzzer; responde el nuevo estado. **409** si la alarma no está en ALERTA |
| POST | `/api/alarma/rearmar` | Vuelve a ALERTA. **409** si no está SILENCIADA |

Todas las rutas pasan primero por el filtro de IP (**403**) y luego por la autenticación Digest (**401**).

### 6.3 Formato de `/api/estado` y del evento `lectura`

```json
{
  "uptime_ms": 612300, "t": 610000, "muestras": 122,
  "nivel_cm": 14.2, "nivel_pct": 14.2, "tasa_cm_muestra": 1.60,
  "temp_c": 29.4, "hum_pct": 34.0, "presion_hpa": 752.1, "ldr": 3320,
  "evaporacion": 0.720, "riesgo": 0.669,
  "estado": "ALERTA", "alarma_silenciada": false, "causa": "EVAPORACION",
  "ventana_llena": true,
  "sensores": { "nivel": true, "dht22": true, "bmp280": true }
}
```

| Campo | Unidad | Descripción |
|---|---|---|
| `uptime_ms`, `t` | ms desde el arranque | Tiempo del ESP32 al responder y al medir. El navegador los convierte a hora local restando `uptime_ms` de su propio reloj, así que el tablero local no necesita NTP ni internet |
| `nivel_cm`, `nivel_pct` | cm, % | Nivel medido y normalizado respecto a `TANQUE_ALTURA_CM` |
| `tasa_cm_muestra` | cm/muestra | Descenso promedio en la ventana móvil (positivo = bajando) |
| `temp_c`, `hum_pct`, `presion_hpa` | °C, %HR, hPa | DHT22 y BMP280; `null` si el sensor nunca dio un dato válido |
| `ldr` | cuentas ADC (0–4095) | Proxy de radiación solar |
| `evaporacion`, `riesgo` | índice 0–1 | Ver [Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion#3-lógica-de-fusión) |
| `estado` | texto | `NORMAL`, `PRECAUCION`, `ALERTA` o `SILENCIADA` |
| `causa` | texto | `NINGUNA`, `FUGA` o `EVAPORACION` ([causa probable](02c-Arquitectura-y-Logica-de-Fusion#6-elementos-de-diferenciación)) |
| `ventana_llena` | booleano | `false` hasta completar las primeras 6 muestras (≈ 30 s): la tasa todavía no es confiable y no se alerta |
| `sensores` | booleanos | `false` si la última lectura de ese sensor falló (se muestra el último valor válido) |

**Formato de `/api/historico`:** para ahorrar memoria, los nombres de los campos van una sola vez:

```json
{"campos":["t","nivel_cm","temp_c","hum_pct","presion_hpa","evaporacion","riesgo","estado"],
 "datos":[[605000,14.9,29.3,34.2,752.0,0.716,0.699,"ALERTA"], ...]}
```

### 6.4 Tiempo real e histórico

**¿Por qué Server-Sent Events y no WebSocket o polling?**

| Opción | Ventaja | Desventaja | Decisión |
|---|---|---|---|
| Polling (`fetch` cada *x* s) | Lo más simple | Tráfico y carga en el ESP32 aunque no haya datos nuevos | Descartada |
| WebSocket | Bidireccional | El tablero casi solo recibe datos; las órdenes (silenciar, rearmar) son pocas y van por `POST` | Descartada |
| **SSE** | Del servidor al navegador, con reconexión automática en el navegador; soportado por `ESPAsyncWebServer` | No es bidireccional | **Elegida** |

**Histórico local:** buffer circular de 360 registros de 32 bytes (~11.5 KB de RAM). Con una medición cada 5 s cubre los últimos 30 min. El histórico completo y persistente queda en SQLite, en el gateway. Al abrir la página, el tablero pide el histórico una vez y después lo completa con cada evento SSE. La gráfica se dibuja en SVG, sin librerías externas, y permite elegir la variable. En la gráfica de riesgo se marcan los umbrales de 0.40 y 0.65.

### 6.5 Interfaz

De arriba abajo:

1. Encabezado con indicador de conexión (verde "En línea" / rojo "Sin conexión").
2. Banner de estado con color de semáforo, riesgo, hora de la última medición y botón *Silenciar* / *Rearmar*.
3. Ocho tarjetas: nivel, temperatura, humedad, presión, LDR, evaporación, tasa de descenso y riesgo. La tarjeta de un sensor que falla se marca en rojo.
4. Causa probable del descenso, cuando aplica.
5. Histórico con selector de variable.
6. Registro de eventos y botón de sonido.

---

## 7. Tablero global (Ubidots)

| Elemento del tablero | Widget de Ubidots | Variable |
|---|---|---|
| Estado de la alarma | Indicador con colores de semáforo | `estado_alarma`: 0 = NORMAL, 1 = PRECAUCION, 2 = ALERTA, 3 = SILENCIADA |
| Valores actuales | Indicadores de último valor | `nivel_pct`, `temp_c`, `hum_pct`, `presion_hpa`, `evaporacion`, `riesgo` |
| Histórico | Gráfica de línea por variable | Las mismas, con datos promediados por minuto |
| Conexión del nodo | Indicador | `nodo_en_linea` |
| Pronóstico de la IA | Indicador de último valor | `horas_restantes` (horas hasta el nivel crítico) |
| Recomendación de la IA | Texto | Se envía como contexto (`context`) del valor de `horas_restantes` |
| Silenciar la alarma física | Interruptor | `silenciar` (variable de control) |

**Diferencia con el tablero local:** el tablero global muestra datos promediados por minuto y la recomendación de la IA, y se consulta desde cualquier lugar. El local muestra cada medición (cada 5 s) y funciona sin internet. Los dos se complementan: el local sirve para atender el evento en el sitio y el global para decidir desde la alcaldía.

---

## 8. Notificaciones y control remoto de la alarma

### 8.1 Notificaciones

| Tablero | Cómo notifica |
|---|---|
| Local | Al pasar a `ALERTA`, el ESP32 envía el evento SSE `alerta`. El tablero pone el banner en rojo, hace parpadear el título de la pestaña, emite un pitido si el usuario activó el sonido y agrega el evento al registro |
| Global | El gateway envía un mensaje de **Telegram** al chat o grupo del personal autorizado con cada cambio de estado de la alarma (ALERTA, PRECAUCIÓN, SILENCIADA y vuelta a NORMAL, con el riesgo, la causa y desde dónde se silenció) y cuando un nodo se desconecta. Llega al celular aunque el tablero esté cerrado |

> **Por qué el aviso sale del gateway y no de Ubidots:** el plan de Ubidots del equipo no ofrece la acción Telegram en sus eventos. El gateway usa la API de bots de Telegram (HTTPS) en un hilo propio, para que una red lenta no retrase los mensajes MQTT, y reintenta 3 veces si falla. Los mensajes retenidos (último estado al reiniciar el gateway) no generan aviso, para no repetir alertas viejas. Código: `AvisosTelegram` en [`gateway.py`](https://github.com/laurareyma/IoT/blob/main/gateway/gateway.py).

> En el tablero local, la API de notificaciones del sistema operativo (`Notification`) exige HTTPS y el tablero se sirve por HTTP; por eso el aviso solo se ve con la página abierta. El tablero global cubre ese caso.

### 8.2 Silenciar y rearmar

| Desde | Cómo llega la orden al ESP32 |
|---|---|
| Tablero local | `POST /api/alarma/silenciar` o `/api/alarma/rearmar` directamente al ESP32 |
| Tablero global | El usuario activa el interruptor `silenciar` → Ubidots lo publica por MQTT → el gateway lo recibe, lo registra en `eventos` y publica `silenciar` en `sabana/<nodo>/cmd/alarma` → `TareaMQTT` lo entrega a la máquina de alarma → el gateway devuelve el interruptor a `0` |

En los dos casos:

- Silenciar apaga **solo el buzzer**. El LED rojo y el LCD siguen avisando ("ALERTA SILENC."), para que quien esté en el sitio vea que el riesgo continúa.
- El registro de eventos anota el **origen** de la orden: la IP del cliente local o "Ubidots".
- Una orden que no aplica se rechaza. Por ejemplo, silenciar cuando la alarma no está en ALERTA no tiene efecto; por eso un mensaje QoS 1 duplicado no causa problemas.
- **Rearme automático** cuando el riesgo baja de `UMBRAL_ALERTA − HISTERESIS` (0.60). Si el riesgo vuelve a subir después, el buzzer suena otra vez. El rearme manual se hace desde el tablero local.

Ver los diagramas de estados y de secuencia en [Diagramas UML](02f-Diagramas-UML).

---

## 9. Seguridad

### 9.1 Punto de acceso por punto de acceso

| Punto de acceso | Mecanismo | Qué bloquea |
|---|---|---|
| **Tablero local** | (1) El ESP32 solo está en la WLAN de la alcaldía (WPA2), sin *port forwarding*. (2) Filtro de subred e IP: **403** a dispositivos fuera de la subred o de `IPS_AUTORIZADAS`. (3) Autenticación HTTP **Digest** en todas las rutas, incluidas `/events` y las acciones sobre la alarma: **401** sin credenciales | Dispositivos fuera de la WLAN, no autorizados o sin contraseña |
| **Broker Mosquitto** | Sin acceso anónimo: cada cliente (nodo y gateway) tiene usuario y contraseña. Una lista de control de acceso (ACL) limita cada nodo a publicar en sus propios temas y a recibir solo sus órdenes. El broker escucha solo en la WLAN | Un dispositivo de la WLAN que intente publicar lecturas falsas o enviar órdenes |
| **Enlace gateway → Ubidots** | MQTT sobre TLS con el token del dispositivo | Que alguien lea o altere los datos en internet |
| **Tablero global** | Acceso con cuenta de Ubidots; el tablero **no** se comparte por enlace público | Personas sin cuenta autorizada |
| **API de Gemini** | Clave de API guardada en el gateway, fuera del repositorio. Solo se envían datos ambientales del tanque, ningún dato personal | Uso indebido de la clave |

Se prefiere Digest sobre Basic porque Basic envía usuario y contraseña en Base64, que se decodifica de inmediato; Digest envía un hash calculado con un valor aleatorio del servidor (*nonce*).

### 9.2 Limitaciones conocidas

- **Sin cifrado dentro de la WLAN:** el tablero local (HTTP) y el MQTT entre el ESP32 y el gateway no usan TLS. Las contraseñas Digest viajan como hash, pero los datos no van cifrados. El enlace que sale a internet (gateway → Ubidots) sí está cifrado.
- **Filtro por MAC:** el ESP32 en modo estación no ve de forma confiable la MAC de los clientes. Si la alcaldía quiere filtrar por MAC, debe hacerlo en el router.
- **Usuarios:** el tablero local tiene una sola credencial; la cantidad de usuarios del tablero global depende del plan de Ubidots.

---

## 10. Trade-offs de diseño

| Trade-off | Decisión y justificación |
|---|---|
| Alarma en el ESP32 vs. en el gateway o la nube | En el ESP32: la alarma no puede depender de la WLAN, del gateway ni de internet |
| Enviar cada lectura vs. promediar en el gateway | Promediar por minuto, salvo los cambios de estado, que van de inmediato. Reduce el tráfico y el consumo del plan de Ubidots sin retrasar las alertas |
| QoS 0 vs. QoS 1 | QoS 0 para lecturas frecuentes y reemplazables; QoS 1 para las órdenes y el *Last Will*. Las alertas van con QoS 0 porque PubSubClient no publica con QoS 1, compensado con la cola `qMQTT` y el mensaje retenido |
| Ubidots vs. plataforma propia | Ubidots (recomendado por el enunciado): tablero, eventos y notificaciones listos sin mantener un servidor propio con dirección pública. A cambio, depende de un proveedor externo y de los límites de su plan |
| IA en el gateway vs. en el ESP32 | En el gateway: tiene internet, el histórico completo en SQLite y más capacidad de cómputo. El ESP32 se dedica a medir y alertar |
| Tablero siempre disponible vs. deep-sleep | El servidor web y el cliente MQTT necesitan el Wi-Fi activo; se alimenta con 5 V. El consumo con Wi-Fi activo no se midió en esta entrega; según la hoja de datos del ESP32 [6], la radio consume unos 95–100 mA al recibir y hasta unos 240 mA al transmitir |
| Página en flash vs. sistema de archivos (LittleFS) | En flash: se carga junto con el firmware en un solo paso. A cambio, cualquier cambio del tablero implica recompilar |
| Gráfica propia en SVG vs. Chart.js | SVG propio: el tablero local debe funcionar aunque la WLAN no tenga internet para descargar la librería de un CDN |
| Seguridad vs. complejidad en la WLAN | Digest + filtro de subred + broker con contraseña, sin TLS local. TLS en el enlace que sale a internet. TLS local queda como trabajo futuro |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Esquemático ESP32](02d-Esquematico-ESP32)
- ➡️ [Diagramas UML](02f-Diagramas-UML)
- 🏠 [Home](Home)
