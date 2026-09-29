# Tablero de Control Web y Seguridad de Acceso

> Página 2e de la sección **Solución Propuesta**. Ver también: [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Diagramas UML](02f-Diagramas-UML), [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas). Código: [`firmware/monitor_hidrico`](https://github.com/laurareyma/IoT/tree/main/firmware/monitor_hidrico).

---

## 1. Requisitos del enunciado y decisión de diseño

| # | Requisito (Challenge 2) | Decisión de diseño |
|---|---|---|
| R1 | Tablero accesible desde navegador web en PC o celular | Página HTML/CSS/JS *responsive* (una columna en celular), con modo claro y oscuro |
| R2 | Tablero alojado en un servidor web **embebido** en el ESP32 | Librería `ESPAsyncWebServer` + `AsyncTCP` (ESP32Async). La página está guardada en la flash del ESP32 (`tablero_html.h`) y no depende de CDN ni de internet |
| R3 | ESP32 conectado a la WLAN de la alcaldía | Wi-Fi en modo estación (STA); IP fija por reserva DHCP en el router; nombre `monitor-hidrico.local` por mDNS |
| R4 | Acceso solo a dispositivos **autorizados** y conectados a la WLAN | Tres capas: red local sin exposición a internet + filtro de subred/IP + autenticación HTTP Digest (sección 7) |
| R5 | Valor actual de las variables | Endpoint `/api/estado` + actualización en vivo por Server-Sent Events (SSE) |
| R6 | Histórico reciente | Buffer circular en RAM con las últimas 360 mediciones; endpoint `/api/historico`; gráfica SVG por variable |
| R7 | Notificaciones ante eventualidades | Evento SSE `alerta` → banner rojo, pitido en el navegador y parpadeo del título; registro de eventos |
| R8 | Desactivar alarmas físicas | `POST /api/alarma/silenciar` apaga el buzzer; rearme automático o manual (sección 6) |
| R9 | **No MQTT** | Solo HTTP/1.1 y SSE sobre la WLAN; no hay broker ni nube |
| R10 | Medición en ISR o hilo distinto al principal | Timer de hardware + tarea FreeRTOS dedicada (sección 2) |

---

## 2. Arquitectura de software (tareas concurrentes)

La medición corre en una tarea propia, activada por la interrupción de un timer de hardware:

| Tarea / rutina | Núcleo | Prioridad | Función |
|---|---|---|---|
| `onTimerMedicion()` (ISR) | — | — | Se dispara cada `PERIODO_MEDICION_MS` (5 s) y solo notifica a `TareaMedicion` con `vTaskNotifyGiveFromISR()` |
| `TareaMedicion` | 0 | 3 | Lee HC-SR04, DHT22, BMP280 y LDR; envía una estructura `Lectura` a la cola `qLecturas`; mide el periodo real para el diagnóstico |
| `TareaFusionAlerta` | 1 | 2 | Espera lecturas con un tiempo máximo de 250 ms. Con cada lectura calcula el riesgo, actualiza la alarma, guarda en el histórico y publica el evento SSE. En cada ciclo de 250 ms actualiza LCD, LEDs y buzzer |
| Servidor web (`AsyncTCP`) | la define la librería | la define la librería | Atiende HTTP y SSE sin bloquear las otras tareas |
| `loop()` | 1 | 1 | Solo vigila la conexión Wi-Fi y reconecta cada 10 s si se cayó |

**¿Por qué la ISR no lee los sensores directamente?** El DHT22 tarda unos 5 ms en entregar un dato con tiempos precisos, y el BMP280 y el LCD usan el bus I²C. Ninguna de esas operaciones puede ejecutarse dentro de una ISR en el ESP32: bloquearía las demás interrupciones y el watchdog reiniciaría el chip. La ISR solo marca el instante de medición y la tarea hace el trabajo lento.

**Datos compartidos:**

| Recurso | Protección | Quién lo usa |
|---|---|---|
| Estado actual, histórico y eventos | Mutex `mtxEstado` | Escribe `TareaFusionAlerta`; leen el servidor web y la tarea de Wi-Fi |
| Bus I²C (BMP280 + LCD) | Mutex `mtxI2C` | El BMP280 se lee desde el núcleo 0 y el LCD se escribe desde el núcleo 1 |
| Lecturas entre tareas | Cola `qLecturas` (4 posiciones) | Si se llena, se descarta la más antigua y se cuenta en el diagnóstico |

---

## 3. Conexión a la red

- **Modo:** estación (STA), conectado al SSID de la alcaldía con WPA2. Las credenciales están en `secrets.h`, que no se sube al repositorio.
- **Dirección:** reserva DHCP en el router para que el ESP32 siempre tenga la misma IP. También responde en `http://monitor-hidrico.local` (mDNS; funciona en la mayoría de PCs y en iPhone, pero no siempre en Android).
- **Dónde ver la IP:** en el LCD (pantalla de estado) y en el Monitor Serie.
- **Reconexión:** si la red se cae, `loop()` reintenta cada 10 s y el registro de eventos anota la desconexión y la reconexión. **La alerta física no depende de la red**: el LCD, los LEDs y el buzzer siguen funcionando sin Wi-Fi.
- **Prototipo:** para las pruebas, la WLAN de la alcaldía se simula con [PENDIENTE: router o hotspot usado y su configuración].

---

## 4. API del servidor embebido

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/` | Tablero (HTML guardado en la flash) |
| GET | `/api/estado` | JSON con la última lectura, el riesgo, el estado de la alarma, la causa probable y el estado de cada sensor |
| GET | `/api/historico?n=120` | Últimas *n* mediciones (máx. 360) |
| GET | `/api/eventos` | Últimos 20 eventos, del más reciente al más antiguo |
| GET | `/api/diag` | Periodo real de medición (mínimo, máximo, último), memoria libre, señal Wi-Fi y clientes SSE conectados |
| GET | `/events` | Flujo SSE con eventos `lectura` (cada medición) y `alerta` (al entrar en ALERTA) |
| POST | `/api/alarma/silenciar` | Apaga el buzzer; responde el nuevo estado. **409** si la alarma no está en ALERTA |
| POST | `/api/alarma/rearmar` | Vuelve a ALERTA. **409** si no está SILENCIADA |

Todas las rutas pasan primero por el filtro de IP (**403**) y luego por la autenticación Digest (**401**).

### Formato de `/api/estado` y del evento `lectura`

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
| `uptime_ms`, `t` | ms desde el arranque | Tiempo del ESP32 al responder y al medir. El navegador los convierte a hora local restando `uptime_ms` de su propio reloj, así que no se necesita NTP ni internet |
| `nivel_cm`, `nivel_pct` | cm, % | Nivel medido y normalizado respecto a `TANQUE_ALTURA_CM` |
| `tasa_cm_muestra` | cm/muestra | Descenso promedio en la ventana móvil (positivo = bajando) |
| `temp_c`, `hum_pct`, `presion_hpa` | °C, %HR, hPa | DHT22 y BMP280; `null` si el sensor nunca dio un dato válido |
| `ldr` | cuentas ADC (0–4095) | Proxy de radiación solar |
| `evaporacion`, `riesgo` | índice 0–1 | Ver [Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion#3-lógica-de-fusión) |
| `estado` | texto | `NORMAL`, `PRECAUCION`, `ALERTA` o `SILENCIADA` |
| `causa` | texto | `NINGUNA`, `FUGA` o `EVAPORACION` ([causa probable](02c-Arquitectura-y-Logica-de-Fusion#5-elementos-de-diferenciación)) |
| `ventana_llena` | booleano | `false` hasta completar las primeras 6 muestras (≈ 30 s): la tasa todavía no es confiable y no se alerta |
| `sensores` | booleanos | `false` si la última lectura de ese sensor falló (se muestra el último valor válido) |

### Formato de `/api/historico`

Para ahorrar memoria, los nombres de los campos van una sola vez:

```json
{"campos":["t","nivel_cm","temp_c","hum_pct","presion_hpa","evaporacion","riesgo","estado"],
 "datos":[[605000,14.9,29.3,34.2,752.0,0.716,0.699,"ALERTA"], ...]}
```

---

## 5. Tiempo real e histórico

**¿Por qué Server-Sent Events y no WebSocket o polling?**

| Opción | Ventaja | Desventaja | Decisión |
|---|---|---|---|
| Polling (`fetch` cada *x* s) | Lo más simple | Tráfico y carga en el ESP32 aunque no haya datos nuevos | Descartada |
| WebSocket | Bidireccional | El tablero casi solo recibe datos; las órdenes (silenciar, rearmar) son pocas y van por `POST` | Descartada |
| **SSE** | Del servidor al navegador, con reconexión automática en el navegador; soportado por `ESPAsyncWebServer` | No es bidireccional | **Elegida** |

**Histórico:** buffer circular de 360 registros de 32 bytes (~11.5 KB de RAM). Con una medición cada 5 s cubre los últimos 30 min; con el periodo de campo de 10 min cubriría 60 h. Al abrir la página, el tablero pide el histórico una vez y después lo completa con cada evento SSE. La gráfica se dibuja en SVG, sin librerías externas, y permite elegir la variable. En la gráfica de riesgo se marcan los umbrales de 0.40 y 0.65.

---

## 6. Notificaciones y control remoto de la alarma

**Notificación:** cuando el estado pasa a `ALERTA`, el ESP32 envía el evento SSE `alerta`. El tablero:

- pone el banner en rojo y muestra el botón *Silenciar alarma física*;
- hace parpadear el título de la pestaña, visible aunque el usuario esté en otra pestaña;
- emite un pitido **si el usuario activó el sonido** con el botón 🔇 Sonido. Los navegadores bloquean el audio hasta que el usuario interactúa con la página;
- agrega el evento al registro, con hora.

> **Limitación:** la API de notificaciones del sistema operativo (`Notification`) exige HTTPS y el tablero se sirve por HTTP. Por eso el aviso solo se ve con el tablero abierto. Queda como trabajo futuro (sección 7.2).

**Silenciar y rearmar:**

- `POST /api/alarma/silenciar` apaga **solo el buzzer**, en menos de 250 ms (un ciclo de `TareaFusionAlerta`). El LED rojo y el LCD siguen avisando ("ALERTA SILENC."), para que quien esté en el sitio vea que el riesgo continúa.
- El registro de eventos anota **desde qué IP** se silenció o rearmó.
- **Rearme automático** cuando el riesgo baja de `UMBRAL_ALERTA − HISTERESIS` (0.60). Si el riesgo vuelve a subir después, el buzzer suena otra vez. También se puede rearmar a mano desde el tablero.

Ver el diagrama de estados en [Diagramas UML](02f-Diagramas-UML#4-diagrama-de-estados-de-la-alarma).

---

## 7. Seguridad: acceso solo a dispositivos autorizados

### 7.1 Capas de control

| Capa | Mecanismo | Qué bloquea | Respuesta |
|---|---|---|---|
| 1. Red | El ESP32 solo está en la WLAN de la alcaldía (WPA2). No hay *port forwarding* ni nube | Cualquier dispositivo fuera de esa red Wi-Fi | Sin conexión |
| 2. Subred / IP | Un middleware compara la IP del cliente con la subred del ESP32. Con `FILTRAR_POR_LISTA = true` exige además que la IP esté en `IPS_AUTORIZADAS` | Dispositivos de otras subredes, o de la misma subred pero no autorizados | HTTP 403 |
| 3. Usuario | Autenticación HTTP **Digest** en todas las rutas, incluidas `/events` y las acciones sobre la alarma | Dispositivos conectados a la WLAN pero sin credenciales | HTTP 401 |

Se prefiere Digest sobre Basic porque Basic envía usuario y contraseña en Base64, que se decodifica de inmediato; Digest envía un hash calculado con un valor aleatorio del servidor (*nonce*). Se verificó en el código de la librería que los middlewares del servidor se aplican a todos los manejadores, incluido el de SSE.

### 7.2 Limitaciones conocidas

- **Sin HTTPS:** el contenido viaja sin cifrar dentro de la WLAN. El ESP32 puede servir HTTPS, pero consume bastante RAM y exige gestionar certificados; queda como trabajo futuro.
- **Filtro por MAC:** el ESP32 en modo estación no ve de forma confiable la MAC de los clientes. Si la alcaldía quiere filtrar por MAC, debe hacerlo en el router. La lista de IPs autorizadas, junto con reservas DHCP, cumple una función parecida.
- **Un solo usuario:** hay una sola credencial para el tablero; el registro identifica al cliente por su IP.

---

## 8. Interfaz del tablero

La interfaz tiene, de arriba abajo:

1. Encabezado con indicador de conexión (verde "En línea" / rojo "Sin conexión").
2. Banner de estado con color de semáforo, riesgo, hora de la última medición y botón *Silenciar* / *Rearmar*.
3. Ocho tarjetas: nivel, temperatura, humedad, presión, LDR, evaporación, tasa de descenso y riesgo. La tarjeta de un sensor que falla se marca en rojo.
4. Causa probable del descenso, cuando aplica.
5. Histórico con selector de variable.
6. Registro de eventos y botón de sonido.

[PENDIENTE: capturas reales del tablero en PC y celular, con el prototipo funcionando]

---

## 9. Trade-offs de diseño

| Trade-off | Decisión y justificación |
|---|---|
| Tablero siempre disponible vs. deep-sleep | Un servidor web necesita el Wi-Fi activo. Se descarta el deep-sleep propuesto en el Challenge 1 y se alimenta con 5 V. [PENDIENTE: medir el consumo real con Wi-Fi activo] |
| Página en flash vs. sistema de archivos (LittleFS) | En flash: se carga junto con el firmware en un solo paso y no requiere herramientas extra. A cambio, cualquier cambio del tablero implica recompilar |
| Gráfica propia en SVG vs. Chart.js | SVG propio: la WLAN de la alcaldía puede no tener internet para descargar la librería de un CDN, y guardarla en la flash ocuparía ~200 KB |
| Tamaño del histórico vs. RAM | 360 registros (~11.5 KB). El firmware compilado usa el 19 % de la RAM, así que queda margen para la pila de `AsyncTCP` |
| Seguridad vs. complejidad | Digest + filtro de subred, sin HTTPS. Suficiente para una red cerrada de la alcaldía; HTTPS queda como trabajo futuro |

---

## Navegación

- ⬅️ [Esquemático ESP32](02d-Esquematico-ESP32)
- ➡️ [Diagramas UML](02f-Diagramas-UML)
- 🏠 [Home](Home)
