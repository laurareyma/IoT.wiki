# Diagramas UML

> Página 2f de la sección **Solución Propuesta**. Ver también: [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion), [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad), [Anexos: código fuente](08a-Anexos).

Los diagramas siguen la notación UML 2.5 y están escritos en Mermaid, que GitHub renderiza directamente en la wiki. Los nombres de tareas, funciones y constantes coinciden con el firmware.

| # | Diagrama | Qué responde |
|---|---|---|
| 1 | Despliegue | ¿Dónde corre cada parte del sistema? |
| 2 | Módulos de software | ¿Qué módulos tiene el firmware y cómo se relacionan? |
| 3 | Secuencia: ciclo de medición | ¿Cómo viaja una medición desde la ISR hasta el tablero? |
| 4 | Estados de la alarma | ¿Cuándo suena, cuándo se silencia y cuándo se rearma? |
| 5 | Secuencia: silenciar desde el tablero | ¿Cómo desactiva la autoridad la alarma física? |
| 6 | Actividad: tarea de medición | ¿Qué hace la tarea en cada ciclo, incluidos los errores? |

---

## 1. Diagrama de despliegue

```mermaid
flowchart LR
    subgraph CAMPO["Punto de monitoreo (tanque / reservorio)"]
        subgraph ESP["«device» ESP32 DevKit"]
            FW["«artifact» monitor_hidrico.ino<br/>FreeRTOS + fusión"]
            WEB["«artifact» Servidor web<br/>ESPAsyncWebServer"]
            FS["«artifact» tablero_html.h (flash)<br/>HTML, CSS, JS y gráfica SVG"]
        end
        SEN["«device» Sensores<br/>HC-SR04 · DHT22 · BMP280 · LDR"]
        ACT["«device» Actuadores<br/>LCD 16x2 · LEDs · Buzzer"]
        SEN -- "GPIO / I²C / ADC" --> ESP
        ESP -- "I²C / GPIO" --> ACT
    end
    AP["«device» Router Wi-Fi<br/>WLAN de la alcaldía (WPA2)"]
    PC["«device» PC autorizado<br/>navegador"]
    CEL["«device» Celular autorizado<br/>navegador"]
    ESP -- "IEEE 802.11 · HTTP / SSE" --> AP
    AP --> PC
    AP --> CEL
```

No hay nube, broker MQTT ni salida a internet: todo el tráfico se queda dentro de la WLAN.

---

## 2. Diagrama de módulos de software

Cada clase del diagrama corresponde a un archivo del firmware ([`firmware/monitor_hidrico`](https://github.com/laurareyma/IoT/tree/main/firmware/monitor_hidrico)).

```mermaid
classDiagram
    class Principal["monitor_hidrico.ino"] {
        +onTimerMedicion() ISR
        +TareaMedicion()
        +TareaFusionAlerta()
        -procesarLectura(Lectura)
        +alarmaSilenciar(IPAddress) bool
        +alarmaRearmar(IPAddress) bool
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
    Principal --> Sensores : TareaMedicion
    Sensores ..> Lectura : produce
    Principal --> Fusion : TareaFusionAlerta
    Fusion --> VentanaNivel
    Principal --> MaquinaAlarma
    Principal --> Actuacion : cada 250 ms
    Principal --> Historico : mtxEstado
    Principal --> Servidor : eventos SSE
    Servidor --> Historico : lee (mtxEstado)
    Servidor --> Principal : silenciar / rearmar
```

## 3. Secuencia: ciclo de medición

```mermaid
sequenceDiagram
    participant T as Timer HW
    participant ISR as onTimerMedicion (ISR)
    participant M as TareaMedicion (core 0)
    participant Q as Cola qLecturas
    participant F as TareaFusionAlerta (core 1)
    participant L as LCD / LEDs / Buzzer
    participant H as Histórico (mutex)
    participant W as Servidor web
    participant N as Navegador

    T->>ISR: interrupción cada PERIODO_MEDICION_MS
    ISR->>M: vTaskNotifyGiveFromISR()
    M->>M: leer HC-SR04, DHT22, BMP280, LDR
    M->>Q: xQueueSend(Lectura)
    Q->>F: xQueueReceive(Lectura)
    F->>F: tasa, evaporación, riesgo, estado
    F->>L: actualizar LCD, semáforo y buzzer
    F->>H: agregar registro
    F->>W: publicar evento "lectura"
    W-->>N: SSE: lectura (JSON)
    alt el estado cambió a ALERTA
        F->>W: publicar evento "alerta"
        W-->>N: SSE: alerta → banner + sonido
    end
```

---

## 4. Diagrama de estados de la alarma

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> PRECAUCION : riesgo > 0.40
    PRECAUCION --> NORMAL : riesgo ≤ 0.40
    PRECAUCION --> ALERTA : riesgo > 0.65 en 3 muestras seguidas, ventana llena
    ALERTA --> SILENCIADA : POST /api/alarma/silenciar
    ALERTA --> PRECAUCION : 0.40 < riesgo < 0.60 (histéresis)
    ALERTA --> NORMAL : riesgo ≤ 0.40
    SILENCIADA --> PRECAUCION : 0.40 < riesgo < 0.60 (rearme automático)
    SILENCIADA --> NORMAL : riesgo ≤ 0.40 (rearme automático)
    SILENCIADA --> ALERTA : POST /api/alarma/rearmar

    note right of ALERTA
        LED rojo + buzzer
        LCD "!!! ALERTA !!!"
        evento SSE "alerta"
    end note
    note right of SILENCIADA
        LED rojo, buzzer apagado
        LCD "ALERTA SILENC."
    end note
```

| Estado | LED | Buzzer | LCD | Tablero |
|---|---|---|---|---|
| `NORMAL` | Verde | Apagado | Variables | Indicador verde |
| `PRECAUCION` | Ámbar | Apagado | Variables + "PRECAUCION" | Indicador ámbar |
| `ALERTA` | Rojo | Intermitente (500 ms) | "!!! ALERTA !!!" + IP, alternando con las variables | Banner rojo, sonido, botón *Silenciar* |
| `SILENCIADA` | Rojo | Apagado | "ALERTA SILENC." + IP, alternando con las variables | Banner rojo sin sonido, botón *Rearmar* |

> ALERTA exige además que la ventana móvil esté llena (6 muestras, 30 s tras el arranque), para no alertar con una tasa de descenso calculada sobre pocos datos. **Cambio frente al Challenge 1:** `reto1.ino` alertaba en cuanto el riesgo superaba 0.65, sin persistencia ni histéresis, aunque la wiki decía que la alerta era "sostenida". El firmware actual implementa la persistencia de 3 muestras y la histéresis de 0.05 en `MaquinaAlarma` (`fusion.cpp`), que se validan con la prueba C-05.
---

## 5. Secuencia: silenciar la alarma desde el tablero

```mermaid
sequenceDiagram
    actor A as Autoridad local
    participant N as Navegador
    participant W as Servidor web (ESP32)
    participant AL as Alarma
    participant B as Buzzer / LCD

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
```

---

## 6. Actividad: tarea de medición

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

- ⬅️ [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad)
- ➡️ [Estándares y Criterios de Diseño](02g-Estandares-y-Criterios-de-Diseno)
- 🏠 [Home](Home)
