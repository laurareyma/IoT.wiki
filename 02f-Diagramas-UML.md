# Diagramas UML

> Página 2f de la sección **Solución Propuesta**. Ver también: [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad), [Anexos: código fuente](08a-Anexos).

Los diagramas siguen la notación UML 2.5 y están escritos en Mermaid, que GitHub renderiza directamente en la wiki. Los nombres de tareas, funciones, temas MQTT, tablas y constantes coinciden con el firmware, el programa del gateway y la página [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad).

| # | Diagrama | Qué responde |
|---|---|---|
| 1 | Despliegue | ¿Dónde corre cada parte del sistema y por qué red se comunica? |
| 2 | Módulos del firmware | ¿Qué módulos tiene el firmware del ESP32 y cómo se relacionan? |
| 3 | Componentes del gateway | ¿Qué partes tiene el programa de la Raspberry Pi? |
| 4 | Secuencia: ciclo de medición en el nodo | ¿Cómo viaja una medición desde la ISR hasta la alarma, el tablero local y MQTT? |
| 5 | Secuencia: del nodo a Ubidots | ¿Qué hace el gateway con cada lectura y qué pasa si no hay internet? |
| 6 | Estados de la alarma | ¿Cuándo suena, cuándo se silencia y cuándo se rearma? |
| 7 | Secuencia: silenciar desde el tablero local | ¿Cómo desactiva la autoridad la alarma desde la WLAN? |
| 8 | Secuencia: silenciar desde Ubidots | ¿Cómo llega la orden desde la nube hasta el buzzer? |
| 9 | Actividad: módulo de IA | ¿Cómo se calcula el pronóstico y qué pasa si Gemini falla? |
| 10 | Actividad: tarea de medición | ¿Qué hace la tarea en cada ciclo, incluidos los errores? |

---

## 1. Diagrama de despliegue

```mermaid
flowchart LR
    subgraph CAMPO["Punto de monitoreo (tanque / reservorio)"]
        subgraph ESP["«device» ESP32 DevKit"]
            FW["«artifact» monitor_hidrico.ino<br/>FreeRTOS + fusión + alarma"]
            WEB["«artifact» Servidor web<br/>ESPAsyncWebServer + tablero_html.h"]
            MQC["«artifact» Cliente MQTT<br/>TareaMQTT"]
        end
        SEN["«device» Sensores<br/>HC-SR04 · DHT22 · BMP280 · LDR"]
        ACT["«device» Actuadores<br/>LCD 16x2 · LEDs · Buzzer"]
        SEN -- "GPIO / I²C / ADC" --> ESP
        ESP -- "I²C / GPIO" --> ACT
    end
    AP["«device» Router Wi-Fi<br/>WLAN de la alcaldía (WPA2)"]
    subgraph SEDE["Sede de la alcaldía"]
        subgraph RPI["«device» Raspberry Pi (gateway)"]
            MOS["«artifact» Mosquitto<br/>puerto 1883, usuario + ACL"]
            GWP["«artifact» Programa del gateway<br/>Python"]
            DB[("«artifact» SQLite<br/>archivo en la microSD")]
        end
        PC["«device» PC / celular en la WLAN<br/>navegador"]
    end
    subgraph INTERNET["Internet"]
        UB["«execution environment» Ubidots<br/>broker MQTT + tablero global"]
        GEM["«execution environment» API de Gemini"]
        REM["«device» PC / celular<br/>en cualquier lugar"]
    end
    ESP -- "IEEE 802.11" --> AP
    AP -- "HTTP / SSE (tablero local)" --> PC
    AP -- "MQTT (ISO/IEC 20922)" --> MOS
    MOS --- GWP
    GWP --- DB
    GWP -- "MQTT + TLS · puerto 8883" --> UB
    GWP -- "HTTPS" --> GEM
    UB -- "HTTPS" --> REM
```

| Enlace | Protocolo | Cifrado | Autenticación |
|---|---|---|---|
| Navegador ↔ ESP32 | HTTP + SSE | No (WLAN con WPA2) | Digest + filtro de IP |
| ESP32 ↔ Mosquitto | MQTT | No (WLAN con WPA2) | Usuario y contraseña + ACL por tema |
| Gateway ↔ Ubidots | MQTT | TLS | Token del dispositivo |
| Gateway ↔ Gemini | HTTPS | TLS | Clave de API |
| Navegador ↔ Ubidots | HTTPS | TLS | Cuenta de Ubidots, sin enlace público |

El ESP32 nunca sale a internet: solo habla con los navegadores de la WLAN y con el broker del gateway. El único equipo con salida a internet es la Raspberry Pi. Detalle en [Tableros, MQTT y Seguridad, sección 9](02e-Tablero-Web-y-Seguridad#9-seguridad).

---

## 2. Diagrama de módulos del firmware

Cada clase del diagrama corresponde a un archivo del firmware ([`firmware/monitor_hidrico`](https://github.com/laurareyma/IoT/tree/main/firmware/monitor_hidrico)). El módulo `mqtt_cliente.cpp` es el que se agrega en el Challenge 3; los nombres de sus funciones son los del código.

```mermaid
classDiagram
    class Principal["monitor_hidrico.ino"] {
        +onTimerMedicion() ISR
        +TareaMedicion()
        +TareaFusionAlerta()
        -procesarLectura(Lectura)
        +alarmaSilenciar(origen) bool
        +alarmaRearmar(origen) bool
    }
    class Sensores["sensores.cpp"] {
        +sensoresIniciar() bool
        +sensoresLeer(Lectura)
        -leerDistanciaCM() float
    }
    class Lectura {
        +uint32 t
        +float nivel_cm
        +float temp_c
        +float hum_pct
        +float presion_hpa
        +uint16 ldr
        +bool nivel_ok
        +bool dht_ok
        +bool bmp_ok
    }
    class Fusion["fusion.cpp"] {
        +fusionar(Lectura, VentanaNivel) ResultadoFusion
        +calcularIndiceEvaporacion(T, HR, LDR) float
        +calcularRiesgo(n, t, e) float
        +estimarCausa(t, e) CausaDescenso
    }
    class VentanaNivel {
        -float buf[6]
        +agregar(nivel_cm)
        +llena() bool
        +tasaDescenso() float
    }
    class MaquinaAlarma {
        -EstadoAlarma estado
        -int muestrasAltas
        +actualizar(riesgo, ventanaLlena) bool
        +silenciar() bool
        +rearmar() bool
    }
    class Actuacion["actuacion.cpp"] {
        +actuacionIniciar()
        +actuacionActualizar(EstadoSistema, wifi, ip)
    }
    class Historico["historico.cpp"] {
        -Registro regs[360]
        -Evento evs[20]
        +historicoAgregar(Registro)
        +historicoEscribirJSON(out, n)
        +eventoAgregar(t, texto)
    }
    class Servidor["servidor.cpp"] {
        +servidorIniciar()
        +servidorMantener()
        +servidorPublicarLectura()
        +servidorPublicarAlerta()
        -ipPermitida(IPAddress) bool
    }
    class Mqtt["mqtt_cliente.cpp"] {
        -QueueHandle qMQTT
        -PubSubClient clienteMQTT
        +mqttIniciar()
        +mqttAvisarLectura()
        +mqttAvisarCambioAlarma(t, estado, riesgo, causa, origen)
        +mqttConectado() bool
        -TareaMQTT()
        -conectarBroker() bool
        -publicarLectura()
        -publicarCambio(CambioAlarma) bool
        -alRecibirOrden(tema, datos, largo)
    }
    Principal --> Sensores : TareaMedicion
    Sensores ..> Lectura : produce
    Principal --> Fusion : TareaFusionAlerta
    Fusion --> VentanaNivel
    Principal --> MaquinaAlarma
    Principal --> Actuacion : cada 250 ms
    Principal --> Historico : mtxEstado
    Principal --> Servidor : eventos SSE
    Principal --> Mqtt : mqttAvisarLectura / cola qMQTT
    Mqtt --> Servidor : escribirEstadoJSON (mensaje lectura)
    Servidor --> Historico : lee (mtxEstado)
    Servidor --> Principal : silenciar / rearmar (IP)
    Mqtt --> Principal : alarmaSilenciarRemoto / alarmaRearmarRemoto
```

`alarmaSilenciar()` y `alarmaRearmar()` reciben el **origen** de la orden (la IP del cliente local o "Ubidots") para anotarlo en el registro de eventos.

---

## 3. Componentes del programa del gateway

```mermaid
classDiagram
    class Gateway["Gateway (gateway.py)"] {
        +ejecutar()
        +publicar_ubidots(nodo, mensaje, ts)
        +reenviar_pendientes()
        +enviar_promedios(inicio_minuto)
        +ejecutar_ia()
        -local_mensaje(msg)
        -procesar_alerta(nodo, json)
        -procesar_conexion(nodo, texto)
        -ubi_mensaje(msg)
    }
    class BaseDatos["BaseDatos (SQLite)"] {
        +guardar_lectura(nodo, json, ts)
        +guardar_evento(nodo, tipo, origen, detalle, ts)
        +guardar_prediccion(nodo, Pronostico, prioridad, texto, modelo, ts)
        +encolar_pendiente(tema, mensaje, ts)
        +pendientes() lista
        +promedio_minuto(nodo, inicio) dict
        +niveles_por_minuto(nodo, desde) lista
        +ultima_lectura(nodo)
    }
    class ModuloIA["Módulo de IA (funciones)"] {
        +pronosticar(puntos, nivel_actual) Pronostico
        +regresion_lineal(puntos) a, b, R2
        +recomendar(Pronostico, ultima) prioridad, texto, modelo
        +consultar_gemini(prompt) texto
        +validar_respuesta(texto)
        +recomendacion_plantilla(Pronostico, causa)
    }
    class AvisosTelegram["AvisosTelegram (hilo propio)"] {
        +avisar(texto)
        +detener()
        -trabajar()
    }
    class Telegram["Funciones de Telegram"] {
        +texto_alerta(nodo, json) texto
        +enviar_telegram(texto) bool
    }
    class Pronostico {
        +int caso
        +float horas_restantes
        +float pendiente
        +float r2
        +str confianza
        +bool consultar_gemini
    }
    Gateway --> BaseDatos : cada mensaje, antes de enviar
    Gateway --> ModuloIA : cada 5 min
    ModuloIA ..> Pronostico : produce
    Gateway --> BaseDatos : pendientes si no hay internet
    Gateway --> AvisosTelegram : cambio de alarma o nodo desconectado
    AvisosTelegram ..> Telegram : usa
```

Los métodos que empiezan con `-` son internos (en Python llevan un guion bajo, por ejemplo `_local_mensaje`). Las tablas de SQLite y las variables de Ubidots están en [Tableros, MQTT y Seguridad, sección 5](02e-Tablero-Web-y-Seguridad#52-tablas-de-sqlite); el módulo de IA, en [Arquitectura, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial).

---

## 4. Secuencia: ciclo de medición en el nodo

```mermaid
sequenceDiagram
    participant T as Timer HW
    participant ISR as onTimerMedicion (ISR)
    participant M as TareaMedicion (núcleo 0)
    participant Q as Cola qLecturas
    participant F as TareaFusionAlerta (núcleo 1)
    participant L as LCD / LEDs / Buzzer
    participant H as Histórico (mutex)
    participant W as Servidor web
    participant N as Navegador (WLAN)
    participant QM as Cola qMQTT
    participant TQ as TareaMQTT (núcleo 0)
    participant B as Mosquitto (gateway)

    T->>ISR: interrupción cada PERIODO_MEDICION_MS
    ISR->>M: vTaskNotifyGiveFromISR()
    M->>M: leer HC-SR04, DHT22, BMP280, LDR
    M->>Q: xQueueSend(Lectura)
    Q->>F: xQueueReceive(Lectura)
    F->>F: tasa, evaporación, riesgo, estado
    F->>L: actualizar LCD, semáforo y buzzer
    Note over F,L: La alarma ya actuó antes de enviar cualquier dato
    F->>H: agregar registro
    F->>W: publicar evento "lectura"
    W-->>N: SSE: lectura (JSON)
    alt el estado de la alarma cambió
        F->>W: publicar evento "alerta"
        W-->>N: SSE: alerta → banner + sonido
        F->>QM: mqttAvisarCambioAlarma() (xQueueSend)
    end
    F->>TQ: mqttAvisarLectura() (xTaskNotifyGive)
    QM->>TQ: xQueuePeek / xQueueReceive
    TQ->>B: PUBLISH sabana/tanque01/alerta (retenido), si hubo cambio
    TQ->>B: PUBLISH sabana/tanque01/lectura (QoS 0)
```

Si el broker no responde, `TareaMQTT` reintenta la conexión sin bloquear las demás tareas; como tiene la prioridad más baja del núcleo 0, la siguiente medición se ejecuta a tiempo ([02e, sección 3](02e-Tablero-Web-y-Seguridad#3-tareas-concurrentes-en-el-esp32)).

---

## 5. Secuencia: del nodo a Ubidots

```mermaid
sequenceDiagram
    participant TQ as TareaMQTT (ESP32)
    participant B as Mosquitto
    participant G as Programa del gateway
    participant DB as SQLite
    participant U as Ubidots

    TQ->>B: PUBLISH sabana/tanque01/lectura
    B->>G: entrega (suscrito a sabana/#)
    G->>DB: INSERT en lecturas (hora NTP)
    Note over G: Se repite cada 5 s; 12 lecturas por minuto

    loop cada minuto
        G->>DB: promedio del último minuto por variable
        alt hay internet
            G->>U: PUBLISH /v1.6/devices/tanque01 (TLS)
        else sin internet
            G->>DB: INSERT en pendientes
        end
    end

    TQ->>B: PUBLISH sabana/tanque01/alerta (retenido)
    B->>G: entrega
    G->>DB: INSERT en eventos
    G->>U: estado_alarma (inmediato, sin esperar el promedio)

    Note over G,U: Cuando vuelve internet
    G->>DB: leer pendientes en orden
    G->>U: PUBLISH con la marca de tiempo original
    G->>DB: borrar los enviados
```

Si el ESP32 se desconecta sin avisar, Mosquitto publica su *Last Will* (`desconectado`) en `sabana/tanque01/conexion`, y el gateway envía `nodo_en_linea = 0` a Ubidots.

---

## 6. Diagrama de estados de la alarma

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> PRECAUCION : riesgo > 0.40
    PRECAUCION --> NORMAL : riesgo ≤ 0.40
    PRECAUCION --> ALERTA : riesgo > 0.65 en 3 muestras seguidas, ventana llena
    ALERTA --> SILENCIADA : silenciar (tablero local o cmd/alarma desde Ubidots)
    ALERTA --> PRECAUCION : 0.40 < riesgo < 0.60 (histéresis)
    ALERTA --> NORMAL : riesgo ≤ 0.40
    SILENCIADA --> PRECAUCION : 0.40 < riesgo < 0.60 (rearme automático)
    SILENCIADA --> NORMAL : riesgo ≤ 0.40 (rearme automático)
    SILENCIADA --> ALERTA : rearmar (tablero local)

    note right of ALERTA
        LED rojo + buzzer
        LCD "!!! ALERTA !!!"
        SSE "alerta" + MQTT alerta (retenido)
    end note
    note right of SILENCIADA
        LED rojo, buzzer apagado
        LCD "ALERTA SILENC."
    end note
```

| Estado | LED | Buzzer | LCD | Tablero local | Tablero global |
|---|---|---|---|---|---|
| `NORMAL` | Verde | Apagado | Variables | Indicador verde | `estado_alarma = 0` |
| `PRECAUCION` | Ámbar | Apagado | Variables + "PRECAUCION" | Indicador ámbar | `estado_alarma = 1` |
| `ALERTA` | Rojo | Intermitente (500 ms) | "!!! ALERTA !!!" + IP, alternando con las variables | Banner rojo, sonido, botón *Silenciar* | `estado_alarma = 2`, aviso al personal autorizado, interruptor *Silenciar* |
| `SILENCIADA` | Rojo | Apagado | "ALERTA SILENC." + IP, alternando con las variables | Banner rojo sin sonido, botón *Rearmar* | `estado_alarma = 3` |

> ALERTA exige además que la ventana móvil esté llena (6 muestras, 30 s tras el arranque), para no alertar con una tasa de descenso calculada sobre pocos datos. La máquina de estados corre en el ESP32 (`MaquinaAlarma`, `fusion.cpp`): el gateway y Ubidots solo pueden **pedir** silenciar, y la orden se rechaza si la alarma no está en ALERTA. Por eso un mensaje QoS 1 duplicado no tiene efecto. **Cambio frente al Challenge 1:** `reto1.ino` alertaba en cuanto el riesgo superaba 0.65, sin persistencia ni histéresis; la persistencia de 3 muestras y la histéresis de 0.05 se validan con la prueba C-05.

---

## 7. Secuencia: silenciar la alarma desde el tablero local

```mermaid
sequenceDiagram
    actor A as Autoridad en la WLAN
    participant N as Navegador
    participant W as Servidor web (ESP32)
    participant AL as MaquinaAlarma
    participant B as Buzzer / LCD
    participant TQ as TareaMQTT
    participant G as Gateway

    A->>N: abre http://monitor-hidrico.local
    N->>W: GET /
    W->>W: ¿IP dentro de la subred permitida?
    alt IP no permitida
        W-->>N: 403 Forbidden
    else IP permitida
        W-->>N: 401 + desafío Digest
        A->>N: usuario y contraseña
        N->>W: GET / (credenciales Digest)
        W-->>N: 200 tablero
    end
    A->>N: clic en "Silenciar alarma"
    N->>W: POST /api/alarma/silenciar
    W->>AL: alarmaSilenciar(IP del cliente)
    AL->>B: buzzer OFF, LCD "ALERTA SILENC."
    W-->>N: 200 {estado: "SILENCIADA"}
    W-->>N: SSE: lectura con alarma_silenciada = true
    AL->>TQ: encolar alerta (estado SILENCIADA, origen IP)
    TQ->>G: PUBLISH sabana/tanque01/alerta (retenido)
    Note over G: Guarda el evento y actualiza estado_alarma en Ubidots
```

---

## 8. Secuencia: silenciar la alarma desde Ubidots

```mermaid
sequenceDiagram
    actor A as Autoridad (cualquier lugar)
    participant U as Ubidots
    participant G as Programa del gateway
    participant DB as SQLite
    participant B as Mosquitto
    participant TQ as TareaMQTT (ESP32)
    participant AL as MaquinaAlarma
    participant BZ as Buzzer / LCD

    A->>U: inicia sesión y activa el interruptor "silenciar"
    U->>G: MQTT /v1.6/devices/tanque01/silenciar/lv = 1 (TLS)
    G->>DB: INSERT en eventos (silenciar, origen Ubidots)
    G->>B: PUBLISH sabana/tanque01/cmd/alarma "silenciar" (QoS 1)
    B->>TQ: entrega
    TQ-->>B: PUBACK
    TQ->>AL: alarmaSilenciar("Ubidots")
    alt la alarma estaba en ALERTA
        AL->>BZ: buzzer OFF, LCD "ALERTA SILENC."
        AL->>TQ: encolar alerta (estado SILENCIADA)
        TQ->>B: PUBLISH sabana/tanque01/alerta (retenido)
        B->>G: entrega
        G->>U: estado_alarma = 3
    else la alarma no estaba en ALERTA
        AL-->>TQ: orden rechazada (sin efecto)
    end
    G->>U: silenciar = 0 (deja el interruptor listo para otra orden)
```

El tablero global se actualiza con la confirmación que envía el ESP32, no con la orden. Así, si la orden no llega o se rechaza, el tablero no muestra la alarma como silenciada cuando no lo está.

---

## 9. Actividad: módulo de IA

```mermaid
flowchart TD
    A([Cada 5 min]) --> B[Calcular en SQLite los promedios por minuto<br/>de la tabla lecturas, últimos 15 min]
    B --> G{¿nivel actual ≤ nivel crítico?}
    G -- Sí --> G1[horas_restantes = 0]
    G -- No --> C{¿Hay al menos 5 datos?}
    C -- No --> C1[Mantener el último pronóstico con su hora<br/>'Tendencia no clara'<br/>sin consultar a Gemini]
    C -- Sí --> D[Regresión lineal: pendiente b y R²]
    D --> F{¿b < −0.5 %/h?}
    F -- No --> F1[horas_restantes = −1<br/>'Nivel estable']
    F -- Sí --> E{¿R² ≥ 0.4?}
    E -- No --> C1
    E -- Sí --> G2[horas_restantes =<br/>nivel − crítico / abs b]
    C1 --> M
    F1 --> H
    G1 --> H
    G2 --> H[Enviar datos a Gemini<br/>espera máxima 10 s]
    H --> I{¿Respuesta válida en JSON?}
    I -- Sí --> J[Usar la recomendación de Gemini<br/>modelo = Gemini]
    I -- No / error / tiempo agotado --> K[Usar la recomendación de plantilla<br/>modelo = plantilla]
    J --> L[Guardar en la tabla predicciones]
    K --> L
    L --> M[Publicar horas_restantes y la recomendación<br/>en Ubidots]
    M --> A
```

La pendiente se revisa antes que el R²: con el nivel quieto la recta es plana y el R² sale cercano a 0, así que con el orden inverso un tanque estable nunca se reportaría como "Nivel estable".

La IA no tiene ninguna flecha hacia la alarma: solo lee SQLite y escribe en `predicciones` y en Ubidots. Detalle de los parámetros en [Arquitectura, sección 4](02c-Arquitectura-y-Logica-de-Fusion#4-módulo-de-inteligencia-artificial).

---

## 10. Actividad: tarea de medición

```mermaid
flowchart TD
    A([Inicio TareaMedicion]) --> B[Esperar notificación de la ISR<br/>ulTaskNotifyTake]
    B --> B1[Registrar periodo real<br/>para /api/diag]
    B1 --> C[Disparar HC-SR04 y medir eco]
    C --> D{¿Eco válido?<br/>2–400 cm}
    D -- Sí --> D2[nivel = altura − distancia<br/>fallos = 0]
    D -- No --> D1[fallos + 1<br/>nivel_ok = false]
    D1 --> D3{¿fallos ≥ 3?}
    D3 -- Sí --> D4[Asumir tanque vacío<br/>falla segura]
    D3 -- No --> D5[Reusar último nivel válido]
    D2 --> E[Leer DHT22]
    D4 --> E
    D5 --> E
    E --> F{¿Lectura NaN?}
    F -- Sí --> F1[Reusar última temp/humedad válida<br/>dht_ok = false]
    F -- No --> G[Leer BMP280 con mtxI2C y LDR]
    F1 --> G
    G --> I{¿Cola qLecturas llena?}
    I -- Sí --> I1[Descartar la lectura más antigua<br/>perdidas + 1]
    I -- No --> J[xQueueSend]
    I1 --> J
    J --> B
```

> **Cambio frente al Challenge 1:** `reto1.ino` reemplazaba una lectura fallida del DHT22 por valores fijos (20 °C y 60 %), aunque el mensaje decía "se usa el último valor válido", y asumía tanque vacío desde el primer eco perdido. Ahora se reusa de verdad el último valor válido, el tablero marca el sensor en rojo y el registro de eventos anota la falla.

---

## Navegación

- ⬅️ [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad)
- ➡️ [Estándares y Criterios de Diseño](02g-Estandares-y-Criterios-de-Diseno)
- 🏠 [Home](Home)
