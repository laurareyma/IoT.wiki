# Arquitectura y Lógica de Fusión

> Página 2c de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Esquemático ESP32](02d-Esquematico-ESP32), [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad), [Diagramas UML](02f-Diagramas-UML).

---

## 1. Microcontrolador

| Criterio | ESP32 DevKit | Arduino Uno R4 WiFi | Decisión |
|---|---|---|---|
| Núcleos | 2 (Xtensa LX6, 240 MHz) | 1 (Cortex-M4, 48 MHz) + ESP32-S3 como módulo Wi-Fi | El segundo núcleo permite separar la medición del servidor web |
| Sistema operativo en tiempo real | FreeRTOS integrado en el núcleo de Arduino-ESP32 | Requiere agregarlo | Tareas, colas y mutex disponibles sin librerías extra |
| Wi-Fi | Integrado, IEEE 802.11 b/g/n | A través del módulo | El servidor web corre en el mismo chip que la lógica |
| RAM | 520 KB SRAM | 32 KB | Alcanza para el servidor asíncrono y el histórico (~11.5 KB) |
| ADC | ADC1 funciona con Wi-Fi activo | 14 bits | Suficiente para el LDR |
| Costo | ~32.000 COP | Mayor | ESP32 |

Fuente de las características del ESP32: [6].

**Uso de la red:** el ESP32 se conecta en modo estación a la WLAN de la alcaldía **solo para servir el tablero**. La lógica de fusión y la alerta física corren localmente y no dependen de la conexión (ver [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad#3-conexión-a-la-red)).

---

## 2. Arquitectura modular

Siguiendo el enfoque modular de Terán et al. [5], el sistema se divide en subsistemas; cada uno tiene una función, su hardware y su software.

| Subsistema | Función | Hardware | Software |
|---|---|---|---|
| **Adquisición** | Leer las variables físicas en un periodo fijo | HC-SR04, DHT22, BMP280, LDR | ISR `onTimerMedicion()` + `TareaMedicion` (core 0); módulo `sensores.cpp` |
| **Procesamiento y fusión** | Calcular tasa de descenso, evaporación y riesgo; decidir el estado | ESP32 | `TareaFusionAlerta` (core 1); módulos `fusion.cpp` e `historico.cpp` |
| **Actuación local** | Avisar en el sitio | LCD 16×2 I²C, 3 LEDs, buzzer con transistor 2N2222A | `actuacionActualizar()` cada 250 ms; módulo `actuacion.cpp` |
| **Servidor y tablero** | Mostrar datos, histórico y notificaciones; recibir la orden de silenciar | Radio Wi-Fi del ESP32 + router de la alcaldía | `ESPAsyncWebServer` + SSE; página HTML en flash (`tablero_html.h`); módulo `servidor.cpp` |
| **Cliente** | Interfaz de la autoridad | PC o celular | Navegador web (HTML, JS y gráfica SVG propia, sin librerías externas) |

### Diagrama de bloques (hardware y software)

```mermaid
flowchart LR
    subgraph HW_IN["Sensores"]
        S1["HC-SR04<br/>nivel"]
        S2["DHT22<br/>temp. / humedad"]
        S3["BMP280<br/>presión"]
        S4["LDR<br/>radiación relativa"]
    end
    subgraph ESP["ESP32"]
        direction TB
        ISR["ISR timer<br/>cada 5 s"] --> TM["TareaMedicion<br/>core 0"]
        TM -- "cola qLecturas" --> TF["TareaFusionAlerta<br/>core 1"]
        TF --> H[("Histórico<br/>360 muestras")]
        TF --> EST[("Estado actual<br/>mutex")]
        WS["Servidor web<br/>HTTP + SSE + Digest"] --> H
        WS --> EST
        WS -- "silenciar / rearmar" --> TF
    end
    subgraph HW_OUT["Actuación in situ"]
        A1["LCD 16x2 I²C"]
        A2["LEDs semáforo"]
        A3["Buzzer"]
    end
    S1 -- "GPIO 5/18" --> TM
    S2 -- "GPIO 4" --> TM
    S3 -- "I²C 21/22" --> TM
    S4 -- "ADC1 GPIO 34" --> TM
    TF --> A1
    TF --> A2
    TF --> A3
    WS <-- "Wi-Fi 802.11" --> R["Router WLAN<br/>alcaldía"]
    R <--> C["PC / celular<br/>autorizados"]
```

El detalle de las tareas, la API y la seguridad está en [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad), y el comportamiento en el tiempo en [Diagramas UML](02f-Diagramas-UML).

---

## 3. Lógica de fusión

### 3.1 Fórmula de riesgo

En vez de un umbral fijo sobre una sola variable ("nivel < X → alerta"), el sistema combina tres señales en un índice de riesgo entre 0 y 1:

```
riesgo = W1·(1 − n) + W2·t + W3·e        con W1 = 0.5, W2 = 0.3, W3 = 0.2
```

| Término | Qué representa | Cálculo en el firmware |
|---|---|---|
| `n` | Nivel normalizado (0 = vacío, 1 = lleno) | `nivel_cm / TANQUE_ALTURA_CM` |
| `t` | Tasa de descenso normalizada | `(nivel más antiguo − nivel más reciente) / (VENTANA_MUESTRAS − 1) / TASA_MAX_CM`, limitada a [0, 1] |
| `e` | Índice de evaporación potencial | Ver sección 3.3 |

### 3.2 Parámetros y umbrales de todas las variables

| Parámetro | Valor | Justificación |
|---|---|---|
| `PERIODO_MEDICION_MS` | 5000 ms (prototipo) | Permite ver cambios durante la demostración; en campo se usaría 10 min |
| `TANQUE_ALTURA_CM` | 100 cm [PENDIENTE: altura real de la maqueta] | Referencia para normalizar el nivel |
| `VENTANA_MUESTRAS` | 6 (30 s en el prototipo) | Promedia el ruido del ultrasónico (olas, rebotes) sin retrasar mucho la detección |
| Tasa máxima esperada | 5 cm por muestra → `t = 1` | Descenso que en la maqueta equivale a vaciado rápido o fuga |
| Temperatura | 10 °C → `fT = 0`; 35 °C → `fT = 1` | Por debajo de 10 °C la evaporación es baja. En la Sabana las máximas rondan los 20–25 °C, así que en campo `fT` llegaría a ~0.6; los 35 °C dejan margen para las pruebas con lámpara o secador en la maqueta. [PENDIENTE: ajustar el rango con los datos de la prueba P-02] |
| Humedad relativa | 100 % → `fH = 0`; 0 % → `fH = 1` | A menor humedad, mayor déficit de presión de vapor y mayor evaporación [12] |
| LDR | 0 → `fR = 0`; 4095 → `fR = 1` | Escala completa del ADC de 12 bits |
| Umbral PRECAUCION | riesgo > 0.40 | Nivel bajo sin agravantes (escenario C-03b del protocolo) |
| Umbral ALERTA | riesgo > 0.65 durante **3 muestras seguidas**, con la ventana llena | Exige nivel bajo **más** un agravante (descenso o evaporación); la persistencia evita alertas por una lectura aislada, y esperar la ventana llena evita alertar con una tasa calculada sobre pocos datos al arrancar |
| Histéresis | 0.05 (la alerta se rearma cuando riesgo < 0.60) | Evita que el buzzer se prenda y apague cuando el riesgo oscila cerca del umbral |
| Falla del HC-SR04 (sin eco o fuera de 2–400 cm) | Se reusa el último nivel válido; tras 3 lecturas seguidas sin eco se asume tanque vacío | Una lectura perdida (una ola, un rebote) no dispara nada, pero un sensor dañado no puede ocultar un tanque vacío: ante la duda persistente, alertar |
| Falla del DHT22 o del BMP280 | Se reusa el último valor válido y el tablero marca el sensor en rojo | El riesgo sigue calculándose; si el DHT22 nunca dio una lectura válida, sus factores no suman al índice de evaporación |

### 3.3 Índice de evaporación potencial

El modelo de referencia de la FAO para la evapotranspiración es Penman-Monteith [12], que necesita radiación neta en W/m², velocidad del viento y déficit de presión de vapor. La alternativa simplificada de Hargreaves-Samani [10] solo usa temperatura y radiación extraterrestre:

```
ET0 = 0.0023 · Ra · (Tmedia + 17.8) · √(Tmax − Tmin)      [mm/día]
```

**Por qué no se aplica tal cual:** Hargreaves requiere las temperaturas máxima y mínima **del día** y la radiación extraterrestre `Ra`. El nodo da resultados cada 5 s y el LDR no mide W/m². Por eso el sistema usa un **índice relativo** que conserva los tres factores que más influyen en la evaporación según ambos modelos (temperatura, humedad y radiación), normalizados entre 0 y 1 con pesos iguales:

```
fT = clamp((T − 10) / 25, 0, 1)
fH = clamp((100 − HR) / 100, 0, 1)
fR = clamp(LDR / 4095, 0, 1)
e  = (fT + fH + fR) / 3
```

**Ejemplo:** T = 30 °C, HR = 30 %, LDR = 3500 → fT = 0.80, fH = 0.70, fR = 0.85 → **e = 0.79**.

> **Limitación:** `e` **no está en mm/día** ni es comparable con la ET0 del IDEAM. Indica si las condiciones del momento favorecen más o menos la evaporación. Calibrarlo contra una estación meteorológica queda como trabajo futuro.

El índice se muestra en el LCD y en el tablero (prueba P-05).

### 3.4 Por qué la presión no entra en la fórmula

En Penman-Monteith, la presión solo interviene a través de la constante psicrométrica, que depende de la altitud [12]. En un punto fijo de Sabana Centro (~2600 m s. n. m.) la presión varía apenas unos hPa a lo largo del día, así que su efecto sobre la evaporación es despreciable frente al de la temperatura, la humedad y la radiación. El BMP280 se mantiene porque el enunciado pide medir presión, y el valor se muestra en el LCD y en el tablero como variable meteorológica.

### 3.5 Justificación de los pesos

| Peso | Valor | Razón |
|---|---|---|
| `W1` (nivel) | 0.5 | Es la medida directa de cuánta agua queda y la del sensor más preciso |
| `W2` (tasa de descenso) | 0.3 | Distingue un descenso lento (normal) de uno rápido (fuga, sobreconsumo o evaporación extrema) |
| `W3` (evaporación) | 0.2 | Agrava el riesgo, pero es el término menos preciso por el LDR |

**Consecuencias verificables** (ver la sección 3.2 del [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas#32-lógica-de-fusión)):

- Sin el término de nivel, el riesgo máximo es 0.3 + 0.2 = **0.50**. **El clima por sí solo nunca dispara la alerta**, de modo que un día caluroso con el tanque lleno no genera alarmas falsas.
- Con descenso máximo (`t = 1`) y evaporación moderada (`e = 0.2`), la alerta se activa cuando el nivel baja del **38 %**. [PENDIENTE: después de las pruebas, decidir si se sube `W2` para detectar fugas antes y documentar el resultado]

---

## 4. Notificación in situ y remota

| Canal | Componente | Qué muestra |
|---|---|---|
| Visual (datos) | LCD 16×2 I²C | Rota cada 2.5 s entre 4 pantallas: nivel y temperatura → humedad y presión → evaporación y riesgo → estado (NORMAL / PRECAUCION / ALERTA / SILENCIADA) e IP del tablero. En alerta, la pantalla de estado aparece una vez sí y una vez no. Un `!` junto a un valor indica que el sensor falló y se muestra el último valor válido |
| Visual (estado) | 3 LEDs verde, ámbar y rojo | Semáforo visible a distancia; rojo también cuando la alarma está silenciada |
| Sonora | Buzzer | Pitido intermitente (500 ms) en ALERTA, hasta que se silencia o baja el riesgo |
| Remota | Tablero web | Valores actuales, histórico, causa probable, banner y sonido de alerta, botones para silenciar y rearmar |

---

## 5. Elementos de diferenciación

1. **Alerta combinada, no por umbral simple:** la fusión evita alarmas por un día caluroso o por una lectura aislada (sección 3.5).
2. **Causa probable del descenso:** el tablero indica si el descenso es coherente con el clima o no:
   - `t ≥ 0.5` y `e < 0.4` → *"El nivel baja rápido sin que el clima lo explique: posible fuga o sobreconsumo"*.
   - `t ≥ 0.1` y `e ≥ 0.6` → *"El descenso coincide con alta evaporación"*. El mínimo de 0.1 evita que el ruido del ultrasónico se interprete como descenso.

   Con esto el operador sabe si debe revisar tuberías o aplicar racionamiento. Implementado en `estimarCausa()` (`fusion.cpp`); se valida con los escenarios C-03c y C-03d.
3. **Silenciar sin ocultar:** desde el tablero se apaga el buzzer, pero el LED y el LCD siguen avisando en el sitio, y la alarma se rearma sola si el riesgo vuelve a subir.
4. **Alerta local independiente de la red:** si se cae el Wi-Fi, la comunidad sigue recibiendo la alerta.

---

## 6. Riesgos y trade-offs

| Riesgo / trade-off | Descripción y mitigación |
|---|---|
| Precisión (LDR) vs. costo (piranómetro) | El LDR es un proxy relativo con peso bajo; ver [Selección de Sensores](02b-Seleccion-de-Sensores#3-limitación-conocida-del-ldr) |
| Longitud de la ventana | Muy larga → detección tardía de fugas; muy corta → falsas alertas por olas. Se usan 6 muestras y persistencia de 3 |
| Disponibilidad del tablero vs. energía | El servidor web necesita el Wi-Fi siempre activo, así que no se usa deep-sleep. El panel solar con batería LiPo queda como trabajo futuro |
| HC-SR04 en intemperie | La condensación y la suciedad afectan el eco. Si no hay eco, se asume tanque vacío (falla segura) y se requiere protección física en campo |
| Seguridad sin HTTPS | Las credenciales Digest van como hash, pero los datos viajan sin cifrar dentro de la WLAN; ver [Tablero Web y Seguridad](02e-Tablero-Web-y-Seguridad#72-limitaciones-conocidas) |

### Cambios frente al diseño del Challenge 1

- **Se retira:** autonomía con panel solar, LiPo y deep-sleep. No se implementó y es incompatible con un servidor web siempre disponible; pasa a [Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro).
- **Se agrega:** medición en ISR/tarea FreeRTOS, servidor web embebido, histórico, silenciar remoto, persistencia de 3 muestras e histéresis.

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Selección de Sensores](02b-Seleccion-de-Sensores)
- ➡️ [Esquemático ESP32](02d-Esquematico-ESP32)
- 🏠 [Home](Home)
