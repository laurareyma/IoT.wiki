# Arquitectura y Lógica de Fusión

> Página 2c de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Esquemático ESP32](02d-Esquematico-ESP32), [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad), [Diagramas UML](02f-Diagramas-UML).

---

## 1. Hardware de procesamiento: nodo y gateway

El sistema tiene dos equipos de procesamiento con funciones distintas: el **ESP32** mide, decide y alerta en el sitio; la **Raspberry Pi** concentra los datos, los guarda, los analiza y los lleva a la nube.

### 1.1 Microcontrolador del nodo

| Criterio | ESP32 DevKit | Arduino Uno R4 WiFi | Decisión |
|---|---|---|---|
| Núcleos | 2 (Xtensa LX6, 240 MHz) | 1 (Cortex-M4, 48 MHz) + ESP32-S3 como módulo Wi-Fi | El segundo núcleo permite separar la medición de la comunicación |
| Sistema operativo en tiempo real | FreeRTOS integrado en el núcleo de Arduino-ESP32 | Requiere agregarlo | Tareas, colas y mutex disponibles sin librerías extra |
| Wi-Fi | Integrado, IEEE 802.11 b/g/n | A través del módulo | El servidor web y el cliente MQTT corren en el mismo chip que la lógica |
| RAM | 520 KB SRAM | 32 KB | Alcanza para el servidor asíncrono, el cliente MQTT y el histórico local (~11.5 KB) |
| ADC | ADC1 funciona con Wi-Fi activo | 14 bits | Suficiente para el LDR |
| Costo | ~32.000 COP | Mayor | ESP32 |

Fuente de las características del ESP32: [6].

### 1.2 Gateway

| Criterio | Raspberry Pi | Un segundo ESP32 | PC o portátil | Decisión |
|---|---|---|---|---|
| Sistema operativo | Linux completo | FreeRTOS | Windows / Linux | Linux permite instalar Mosquitto, Python y SQLite sin adaptar nada |
| Base de datos local | SQLite en la microSD | Sin sistema de archivos práctico para una base de datos | Sí | El enunciado exige SQLite antes de la nube |
| TLS hacia la nube y llamadas a la API de IA | Sin restricciones | Limitado por la memoria | Sin restricciones | Raspberry Pi o PC |
| Consumo y tamaño | Pocos vatios; cabe en una caja junto al router | Muy bajo | Decenas de vatios; ocupa un puesto de trabajo | La Pi puede quedar encendida todo el año en la sede de la alcaldía |
| Costo | Medio | Bajo | Alto | **Raspberry Pi** (además, el enunciado la exige como gateway) |

El modelo exacto de la Raspberry Pi no se registró en esta entrega; el diseño no depende de un modelo en particular, porque solo necesita Linux, Wi-Fi y una microSD. Costo en [Modelo de Negocio](02h-Modelo-de-Negocio#32-costo-del-gateway).

**Uso de la red:** el ESP32 se conecta en modo estación a la WLAN de la alcaldía para dos cosas: servir el tablero local y publicar por MQTT en el gateway. El gateway es el único equipo que sale a internet (Ubidots y Gemini). La lógica de fusión y la alerta física corren en el ESP32 y **no dependen de ninguna conexión** (ver [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad#61-conexión-a-la-red)).

---

## 2. Arquitectura modular

Siguiendo el enfoque modular de Terán et al. [5], el sistema se divide en subsistemas; cada uno tiene una función, su hardware y su software. Los subsistemas se agrupan en tres capas:

| Capa | Subsistema | Función | Hardware | Software |
|---|---|---|---|---|
| **Nodo** | **Adquisición** | Leer las variables físicas en un periodo fijo | HC-SR04, DHT22, BMP280, LDR | ISR `onTimerMedicion()` + `TareaMedicion` (núcleo 0); módulo `sensores.cpp` |
| | **Procesamiento y fusión** | Calcular tasa de descenso, evaporación y riesgo; decidir el estado de la alarma | ESP32 | `TareaFusionAlerta` (núcleo 1); módulos `fusion.cpp` e `historico.cpp` |
| | **Actuación local** | Avisar en el sitio | LCD 16×2 I²C, 3 LEDs, buzzer con transistor 2N2222A | `actuacionActualizar()` cada 250 ms; módulo `actuacion.cpp` |
| | **Tablero local** | Mostrar datos, histórico y alertas en la WLAN; recibir la orden de silenciar | Radio Wi-Fi del ESP32 | `ESPAsyncWebServer` + SSE; página HTML en flash; módulo `servidor.cpp` |
| | **Transmisión** | Publicar lecturas, alertas y estado de conexión; recibir órdenes del gateway | Radio Wi-Fi del ESP32 | `TareaMQTT` (núcleo 0, prioridad 1) alimentada por la cola `qMQTT` |
| **Gateway** | **Broker local** | Recibir los mensajes de los nodos y entregar las órdenes | Raspberry Pi | Mosquitto con usuario y contraseña y lista de control de acceso (ACL) |
| | **Almacenamiento y procesamiento** | Guardar todo en SQLite, promediar por minuto, guardar en cola lo que no se pudo enviar | Raspberry Pi + microSD | Programa del gateway (Python) + SQLite |
| | **Módulo de IA** | Pronosticar las horas hasta el nivel crítico y redactar una recomendación | Raspberry Pi + API de Gemini | Sección 4 |
| **Nube** | **Plataforma IoT** | Histórico remoto, tablero global, eventos y notificaciones | Servidores de Ubidots | Ubidots (MQTT sobre TLS) |
| **Usuarios** | **Clientes** | Interfaz de la autoridad | PC o celular | Navegador web: tablero local en la WLAN y tablero global desde cualquier lugar |

### Diagrama de bloques (hardware y software)

```mermaid
flowchart LR
    subgraph HW_IN["Sensores"]
        S1["HC-SR04<br/>nivel"]
        S2["DHT22<br/>temp. / humedad"]
        S3["BMP280<br/>presión"]
        S4["LDR<br/>radiación relativa"]
    end
    subgraph ESP["ESP32 (nodo)"]
        direction TB
        ISR["ISR timer<br/>cada 5 s"] --> TM["TareaMedicion<br/>núcleo 0"]
        TM -- "cola qLecturas" --> TF["TareaFusionAlerta<br/>núcleo 1"]
        TF --> H[("Histórico local<br/>360 muestras")]
        TF --> EST[("Estado actual<br/>mutex")]
        TF -- "cola qMQTT" --> TQ["TareaMQTT<br/>núcleo 0"]
        TQ -- "silenciar / rearmar" --> TF
        WS["Servidor web<br/>HTTP + SSE + Digest"] --> H
        WS --> EST
        WS -- "silenciar / rearmar" --> TF
    end
    subgraph HW_OUT["Actuación in situ"]
        A1["LCD 16x2 I²C"]
        A2["LEDs semáforo"]
        A3["Buzzer"]
    end
    subgraph GW["Raspberry Pi (gateway)"]
        direction TB
        MOS["Mosquitto"] --> PG["Programa del gateway"]
        PG --> DB[("SQLite")]
        DB --> IA["Módulo de IA<br/>pronóstico"]
        IA --> PG
    end
    subgraph NUBE["Internet"]
        UB["Ubidots<br/>tablero global"]
        GEM["API de Gemini"]
    end
    S1 -- "GPIO 5/18" --> TM
    S2 -- "GPIO 4" --> TM
    S3 -- "I²C 21/22" --> TM
    S4 -- "ADC1 GPIO 34" --> TM
    TF --> A1
    TF --> A2
    TF --> A3
    TQ <-- "MQTT · WLAN" --> MOS
    WS <-- "HTTP · WLAN" --> CL["PC / celular<br/>en la WLAN"]
    PG <-- "MQTT + TLS" --> UB
    IA <-- "HTTPS" --> GEM
    UB <--> CR["PC / celular<br/>en cualquier lugar"]
```

Las flechas de la izquierda (sensores → ESP32 → actuadores) forman el lazo de alerta y no pasan por ninguna red. Todo lo que está a la derecha del ESP32 agrega almacenamiento, análisis y acceso remoto, pero si falla, la alarma sigue funcionando.

El detalle de las tareas, los temas MQTT, las tablas de SQLite y la seguridad está en [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad); el comportamiento en el tiempo, en [Diagramas UML](02f-Diagramas-UML).

---

## 3. Lógica de fusión

La fusión corre en el ESP32 y no cambió frente al Challenge 2: el gateway y la nube reciben el riesgo y el estado ya calculados.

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
| `TANQUE_ALTURA_CM` | 100 cm (valor por defecto en `config.h`; se ajusta a la altura medida de la maqueta antes de las pruebas, ver [03](03-Configuracion-Experimental#8-procedimiento-general)) | Referencia para normalizar el nivel |
| `VENTANA_MUESTRAS` | 6 (30 s en el prototipo) | Promedia el ruido del ultrasónico (olas, rebotes) sin retrasar mucho la detección |
| Tasa máxima esperada | 5 cm por muestra → `t = 1` | Descenso que en la maqueta equivale a vaciado rápido o fuga |
| Temperatura | 10 °C → `fT = 0`; 35 °C → `fT = 1` | Por debajo de 10 °C la evaporación es baja. En la Sabana las máximas rondan los 20–25 °C, así que en campo `fT` llegaría a ~0.6; los 35 °C dejan margen para las pruebas con lámpara o secador en la maqueta. El rango se ajustará con los datos de la prueba P-02 cuando se ejecute el protocolo. |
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

El índice se muestra en el LCD y en los dos tableros (prueba P-05).

### 3.4 Por qué la presión no entra en la fórmula

En Penman-Monteith, la presión solo interviene a través de la constante psicrométrica, que depende de la altitud [12]. En un punto fijo de Sabana Centro (~2600 m s. n. m.) la presión varía apenas unos hPa a lo largo del día, así que su efecto sobre la evaporación es despreciable frente al de la temperatura, la humedad y la radiación. El BMP280 se mantiene porque el enunciado pide medir presión, y el valor se muestra en el LCD y en los tableros como variable meteorológica.

### 3.5 Justificación de los pesos

| Peso | Valor | Razón |
|---|---|---|
| `W1` (nivel) | 0.5 | Es la medida directa de cuánta agua queda y la del sensor más preciso |
| `W2` (tasa de descenso) | 0.3 | Distingue un descenso lento (normal) de uno rápido (fuga, sobreconsumo o evaporación extrema) |
| `W3` (evaporación) | 0.2 | Agrava el riesgo, pero es el término menos preciso por el LDR |

**Consecuencias verificables** (ver la sección 3.2 del [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas#32-lógica-de-fusión)):

- Sin el término de nivel, el riesgo máximo es 0.3 + 0.2 = **0.50**. **El clima por sí solo nunca dispara la alerta**, de modo que un día caluroso con el tanque lleno no genera alarmas falsas.
- Con descenso máximo (`t = 1`) y evaporación moderada (`e = 0.2`), la alerta se activa cuando el nivel baja del **38 %**. En esta entrega se mantiene `W2 = 0.3`: subirlo detectaría las fugas antes, pero también acercaría al umbral los descensos normales por consumo. La decisión se tomará con los datos de C-03d en el prototipo ([trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro#3-trabajo-futuro)).

---

## 4. Módulo de inteligencia artificial

### 4.1 Para qué sirve y por qué es pertinente

La fusión responde *"¿hay peligro ahora?"*. La autoridad municipal necesita además responder *"¿cuánto tiempo queda y qué hago?"* para programar racionamientos o enviar un carrotanque a tiempo. Leer esa respuesta en una gráfica exige experiencia que no siempre tiene quien recibe la alerta.

El módulo de IA corre en el gateway y hace dos cosas:

1. **Pronóstico:** estima cuántas horas faltan para que el tanque llegue al nivel crítico, con el histórico de SQLite.
2. **Recomendación:** Gemini convierte el pronóstico y las condiciones del momento en una recomendación corta, en lenguaje sencillo, que se muestra en el tablero global.

**Lo que la IA no hace:** no enciende, apaga ni retrasa la alarma (CD-15 en [Estándares y Criterios de Diseño](02g-Estandares-y-Criterios-de-Diseno)). La decisión de alertar sigue en el ESP32 y la decisión de racionar sigue siendo de la autoridad. Así, una recomendación equivocada o una API caída no ponen en riesgo a la comunidad.

**Por qué en el gateway y no en el ESP32:** el gateway tiene el histórico completo, conexión a internet y capacidad de cómputo de sobra. El ESP32 se dedica a medir y alertar.

### 4.2 Pronóstico de horas hasta el nivel crítico

Se usa una **regresión lineal por mínimos cuadrados** sobre los promedios por minuto del nivel. La tabla `lecturas` guarda cada medición (una cada 5 s); el gateway calcula los promedios por minuto con una consulta que agrupa esas lecturas por minuto, igual que para el envío a Ubidots ([02e, sección 5.3](02e-Tablero-Web-y-Seguridad#53-procesamiento-local-antes-de-enviar)):

```
nivel(t) ≈ a + b·t                       (b en % por hora)
horas_restantes = (nivel_actual − NIVEL_CRITICO_PCT) / |b|     si b < 0
```

| Parámetro | Valor | Justificación |
|---|---|---|
| `NIVEL_CRITICO_PCT` | 20 % | Reserva mínima para consumo básico mientras llega un carrotanque o se aplica el racionamiento. Configurable por tanque en el gateway |
| Ventana de datos | Últimos 15 min (15 promedios) en el prototipo; últimas 24 h en campo | En la maqueta el nivel cambia en minutos; en campo, 24 h incluyen un ciclo completo de consumo diurno y nocturno |
| Datos mínimos | 5 promedios | Con menos puntos la pendiente depende demasiado del ruido del ultrasónico |
| Periodo de recálculo | Cada 5 min | Un dato por minuto llega al gateway; recalcular cada 5 min da tiempo a que la tendencia cambie y limita las llamadas a la API de Gemini (unas 12 por hora) |
| Confianza | Coeficiente de determinación R² de la regresión: ≥ 0.7 alta; 0.4–0.7 media; < 0.4 baja | Indica si el descenso es una tendencia clara o ruido. Con confianza baja no se publica un número de horas ni se consulta a Gemini |

**Casos especiales.** Se revisan en este orden; el primero que se cumple define lo que se publica:

| # | Situación | Qué se publica | ¿Se consulta a Gemini? |
|---|---|---|---|
| 1 | El nivel actual ya está en el nivel crítico o por debajo | `horas_restantes = 0` | Sí |
| 2 | Menos de 5 promedios en la ventana | Se mantiene el último pronóstico válido con su hora y el texto "Tendencia no clara" | No |
| 3 | El nivel no baja (`b ≥ −0.5 %/h`) | `horas_restantes = −1` y el texto "Nivel estable" | Sí |
| 4 | Confianza baja (R² < 0.4) | Igual que el caso 2 | No |
| 5 | Descenso con confianza media o alta | `horas_restantes` según la fórmula | Sí |

La pendiente se revisa **antes** que el R²: si el nivel está quieto, la recta es casi plana y el R² sale cercano a 0, así que con el orden inverso un tanque estable se reportaría como "Tendencia no clara" y nunca como "Nivel estable".

**Por qué una regresión lineal y no un modelo entrenado:** todavía no hay meses de datos para entrenar un modelo de consumo, y una regresión se puede explicar y verificar a mano: con los mismos datos, cualquiera obtiene el mismo número (prueba IA-01). El pronóstico es un modelo estadístico; la parte de IA generativa es la recomendación de Gemini. Un modelo entrenado con una temporada seca completa queda como [trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro#3-trabajo-futuro).

**Limitación:** la regresión supone que el ritmo de descenso reciente se mantiene. Si el consumo cambia (por ejemplo, de noche) el pronóstico se corrige en el siguiente recálculo, pero no lo anticipa.

### 4.3 Recomendación con Gemini

Cada vez que se recalcula el pronóstico y hay un resultado nuevo (casos 1, 3 y 5 de la sección 4.2), el gateway envía a la API de Gemini un mensaje con este formato:

```
Eres un asistente de gestión del riesgo hídrico para un acueducto veredal de
Sabana Centro (Cundinamarca). Con estos datos medidos, escribe una
recomendación para la autoridad municipal.

Datos:
- Nivel actual: {nivel_pct} %   Nivel crítico: {nivel_critico} %
- Horas hasta el nivel crítico: {horas_restantes} (confianza {confianza})
- Estado de la alarma: {estado}   Causa probable: {causa}
- Temperatura: {temp_c} °C   Humedad: {hum_pct} %   Índice de evaporación: {evaporacion}

Reglas:
- Responde solo con JSON: {"prioridad": "baja|media|alta", "recomendacion": "..."}
- Máximo dos frases, en español sencillo.
- No inventes datos que no estén arriba.
- Si la confianza es media, di que el pronóstico puede cambiar.
- Si las horas son -1, el nivel está estable; si son 0, ya se alcanzó el nivel crítico.
```

| Decisión | Motivo |
|---|---|
| Respuesta en JSON con prioridad y texto | El gateway puede validar la respuesta antes de publicarla |
| Máximo dos frases | Debe caber en el tablero global y leerse de un vistazo |
| Solo datos ambientales | No se envía ningún dato personal ni la ubicación exacta del tanque (Ley 1581 de 2012 [28]) |
| Tiempo máximo de espera: 10 s | Si la API tarda, no se acumulan llamadas pendientes |
| Se guarda en `predicciones` el pronóstico, la recomendación y el modelo usado | Trazabilidad: se puede revisar qué dijo la IA, cuándo y con qué datos (CD-17) |

### 4.4 Si la API de Gemini falla

Si Gemini no responde en 10 s, devuelve un error o un texto que no cumple el formato, el gateway publica una **recomendación de plantilla** según las horas restantes y la causa probable, y registra `plantilla` como modelo usado. Las filas se revisan en orden; el caso "nivel estable" va primero porque su valor (−1) es numéricamente menor que 6 y, si no, caería en prioridad alta:

| Horas restantes | Prioridad | Recomendación de plantilla |
|---|---|---|
| −1 (nivel estable) o > 24 h | Baja | "Sin acción inmediata; seguir el monitoreo." |
| 0 a < 6 h | Alta | "Aplicar racionamiento de inmediato y coordinar el suministro alterno." |
| 6–24 h | Media | "Programar racionamiento y avisar a la comunidad." |
| Causa probable `FUGA` (cualquier horario) | Se agrega | "Revisar tuberías y válvulas: el descenso no se explica por el clima." |

Así el tablero global nunca queda sin recomendación, y el resto del sistema no se entera de la falla (CD-16, prueba IA-03).

### 4.5 Dónde se ve el resultado

- **Tablero global (Ubidots):** variable `horas_restantes`, con la recomendación y la prioridad en su contexto ([02e, sección 7](02e-Tablero-Web-y-Seguridad#7-tablero-global-ubidots)).
- **SQLite:** tabla `predicciones`, con el historial de todos los pronósticos.

El tablero local no muestra el pronóstico: el ESP32 no recibe datos del gateway, salvo las órdenes de silenciar y rearmar.

---

## 5. Notificación in situ y remota

| Canal | Componente | Qué muestra |
|---|---|---|
| Visual (datos) | LCD 16×2 I²C | Rota cada 2.5 s entre 4 pantallas: nivel y temperatura → humedad y presión → evaporación y riesgo → estado (NORMAL / PRECAUCION / ALERTA / SILENCIADA) e IP del tablero. En alerta, la pantalla de estado aparece una vez sí y una vez no. Un `!` junto a un valor indica que el sensor falló y se muestra el último valor válido |
| Visual (estado) | 3 LEDs verde, ámbar y rojo | Semáforo visible a distancia; rojo también cuando la alarma está silenciada |
| Sonora | Buzzer | Pitido intermitente (500 ms) en ALERTA, hasta que se silencia o baja el riesgo |
| Remota en la WLAN | Tablero local (ESP32) | Valores actuales cada 5 s, histórico de 30 min, causa probable, banner y sonido de alerta, botones para silenciar y rearmar |
| Remota desde cualquier lugar | Tablero global (Ubidots) | Promedios por minuto, histórico completo, estado del nodo, pronóstico y recomendación de la IA, interruptor para silenciar y aviso al personal autorizado aunque el tablero esté cerrado |

---

## 6. Elementos de diferenciación

1. **Alerta combinada, no por umbral simple:** la fusión evita alarmas por un día caluroso o por una lectura aislada (sección 3.5).
2. **Causa probable del descenso:** los tableros indican si el descenso es coherente con el clima o no:
   - `t ≥ 0.5` y `e < 0.4` → *"El nivel baja rápido sin que el clima lo explique: posible fuga o sobreconsumo"*.
   - `t ≥ 0.1` y `e ≥ 0.6` → *"El descenso coincide con alta evaporación"*. El mínimo de 0.1 evita que el ruido del ultrasónico se interprete como descenso.

   Con esto el operador sabe si debe revisar tuberías o aplicar racionamiento. Implementado en `estimarCausa()` (`fusion.cpp`); se valida con los escenarios C-03c y C-03d.
3. **Cuántas horas quedan y qué hacer:** el pronóstico y la recomendación de la IA convierten los datos en una decisión concreta para la alcaldía (sección 4).
4. **Silenciar sin ocultar:** desde cualquiera de los dos tableros se apaga el buzzer, pero el LED y el LCD siguen avisando en el sitio, y la alarma se rearma sola si el riesgo vuelve a subir.
5. **Alerta local independiente de la red:** si se caen el Wi-Fi, el gateway o internet, la comunidad sigue recibiendo la alerta.
6. **Sin huecos en el histórico:** si no hay internet, el gateway guarda los datos y los envía después con su hora original.

---

## 7. Riesgos y trade-offs

| Riesgo / trade-off | Descripción y mitigación |
|---|---|
| Precisión (LDR) vs. costo (piranómetro) | El LDR es un proxy relativo con peso bajo; ver [Selección de Sensores](02b-Seleccion-de-Sensores#3-limitación-conocida-del-ldr) |
| Longitud de la ventana | Muy larga → detección tardía de fugas; muy corta → falsas alertas por olas. Se usan 6 muestras y persistencia de 3 |
| Disponibilidad vs. energía | El servidor web y el cliente MQTT necesitan el Wi-Fi siempre activo, así que no se usa deep-sleep. El gateway también necesita energía continua. El panel solar con batería queda como trabajo futuro |
| HC-SR04 en intemperie | La condensación y la suciedad afectan el eco. Si no hay eco, se asume tanque vacío (falla segura) y se requiere protección física en campo |
| Gateway como punto único de falla | Si la Raspberry Pi se apaga, se pierden el envío a la nube, el pronóstico y el silenciar desde Ubidots, pero la alarma y el tablero local siguen funcionando. El ESP32 guarda en `qMQTT` las alertas hasta que el broker vuelve |
| Caída de internet | Los datos quedan en la tabla `pendientes` y se envían al volver la conexión. El tablero global muestra la hora del último dato |
| Dependencia de Ubidots y de Gemini | Ubidots: límites del plan y cambios de condiciones; se mitiga promediando por minuto y conservando todo el histórico propio en SQLite. Gemini: respuestas equivocadas o API caída; se mitiga con la plantilla de la sección 4.4 y porque la IA no controla la alarma |
| Seguridad dentro de la WLAN | El tráfico HTTP del tablero local y el MQTT entre nodo y gateway no van cifrados; el que sale a internet sí. Ver [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad#92-limitaciones-conocidas) |

---

## 8. Cambios frente a los challenges anteriores

**Frente al Challenge 1:**

- **Se retira:** autonomía con panel solar, LiPo y deep-sleep. No se implementó y es incompatible con un nodo siempre conectado; pasa a [Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro).
- **Se agrega (Challenge 2):** medición en ISR/tarea FreeRTOS, servidor web embebido, histórico, silenciar remoto, persistencia de 3 muestras e histéresis.

**Frente al Challenge 2:**

| Se mantiene | Se agrega | Cambia |
|---|---|---|
| Sensores, actuadores y esquemático del nodo; lógica de fusión, umbrales y máquina de alarma; tablero local con autenticación Digest | `TareaMQTT` y cola `qMQTT` en el ESP32; gateway Raspberry Pi con Mosquitto, SQLite y el programa del gateway; tablero global en Ubidots; módulo de IA; silenciar desde la nube | El ESP32 ya no es el único equipo del sistema: el histórico largo, la hora real y la conexión a internet pasan al gateway. El ESP32 sigue sin salir a internet |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Selección de Sensores](02b-Seleccion-de-Sensores)
- ➡️ [Esquemático ESP32](02d-Esquematico-ESP32)
- 🏠 [Home](Home)
