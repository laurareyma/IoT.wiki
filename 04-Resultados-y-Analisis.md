# Resultados y Análisis

> Sección 4 de la documentación. Ver también: [Configuración Experimental](03-Configuracion-Experimental), [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas).

Las tablas de estadísticas y las gráficas se generan con `firmware/pruebas/analizar_csv.py` a partir del log serie de cada prueba:

```
python3 analizar_csv.py P-01_nivel20.csv --ref-nivel 20
```

Los CSV originales están en [Anexos](08a-Anexos#e-material-complementario).

---

## 1. Percepción

### 1.1 Exactitud del nivel (P-01)

30 lecturas por nivel con el agua quieta.

| Nivel real (regla) | Media medida | σ | Error medio | ¿Cumple ≤ 1 cm y σ ≤ 0.5 cm? |
|---|---|---|---|---|
| [PENDIENTE] cm | | | | |
| [PENDIENTE] cm | | | | |
| [PENDIENTE] cm | | | | |
| [PENDIENTE] cm | | | | |
| [PENDIENTE] cm | | | | |

**Análisis:** [PENDIENTE: ¿el error es constante (se corrige con un ajuste en `TANQUE_ALTURA_CM`) o crece con la distancia? ¿Afecta la temperatura a la velocidad del sonido?]

### 1.2 Variables meteorológicas en reposo (P-02, P-03, P-04)

[PENDIENTE: pegar la tabla que genera el script: media, máximo, mínimo y σ de cada variable durante 5 min, con la referencia y el error]

| Variable | Media | Máximo | Mínimo | σ | Referencia | Error |
|---|---|---|---|---|---|---|
| Temperatura (°C) | | | | | | |
| Humedad (%HR) | | | | | | |
| Presión (hPa) | | | | | | |
| LDR, oscuridad / interior / lámpara | | | | | — | — |

### 1.3 Índice de evaporación (P-05)

| T (°C) | HR (%) | LDR | `e` calculado a mano | `e` en el LCD | `e` en el tablero | Diferencia |
|---|---|---|---|---|---|---|
| | | | | | | |

---

## 2. Computación

### 2.1 Periodo de medición (C-01, C-02)

| Condición | Periodo mín. (µs) | Periodo máx. (µs) | *Jitter* (ms) | Lecturas perdidas | ¿Cumple? |
|---|---|---|---|---|---|
| Sin clientes web (C-01) | | | | | |
| 3 clientes web (C-02) | | | | | |

Valores tomados de `/api/diag` después de 10 min.

**Análisis:** [PENDIENTE: ¿el servidor web afecta al periodo? Si no, esto demuestra que separar la medición en otra tarea y otro núcleo cumple la restricción 1]

### 2.2 Lógica de fusión (C-03 a C-05)

| Escenario | Riesgo esperado | Riesgo medido | Estado esperado | Estado obtenido | Causa mostrada |
|---|---|---|---|---|---|
| C-03a Condición normal | 0.16 | | NORMAL | | |
| C-03b Nivel bajo, clima frío | 0.44 | | PRECAUCION | | |
| C-03c Sequía | 0.68 | | ALERTA | | EVAPORACION |
| C-03d Fuga | 0.54 | | PRECAUCION | | FUGA |
| C-03e Calor con tanque lleno | 0.23 | | NORMAL | | |

Los escenarios de la maqueta no reproducen exactamente los valores de n, t y e de la tabla. Lo que se evalúa es que el riesgo medido coincida con el calculado a mano para los n, t y e que realmente se midieron, y que el estado sea el correcto.

[PENDIENTE: Figura 1. Riesgo durante la prueba C-03c, con los umbrales y el intervalo de alarma activa (archivo `_riesgo.png` que genera el script, subido al repositorio e insertado como imagen)]

**Análisis:** [PENDIENTE: ¿en cuántas muestras pasó de PRECAUCION a ALERTA? ¿Una ola aislada (C-05) disparó la alarma? ¿Se confirmó que una fuga con el tanque sobre el 38 % solo da PRECAUCION? ¿Conviene subir W2?]

---

## 3. Actuación local (A-01 a A-03)

| Prueba | Resultado | Evidencia |
|---|---|---|
| A-01 Semáforo | | [PENDIENTE: foto o minuto del video] |
| A-02 Buzzer | | |
| A-03 LCD | | |

---

## 4. Tablero web

| Prueba | Métrica | Resultado | Criterio | ¿Cumple? |
|---|---|---|---|---|
| T-01 Carga en PC / celular | Tiempo de carga | | ≤ 3 s | |
| T-02 Valor actual | Coincidencia con el LCD | | Idénticos | |
| T-03 Latencia | Media de 30 muestras | | ≤ 1 s | |
| T-04 Histórico | Minutos sin huecos | | 30 min | |
| T-05 Notificación | Tiempo hasta el banner | | ≤ 2 s | |
| T-06 Silenciar | Tiempo hasta apagar el buzzer | | ≤ 1 s | |
| T-07 Rearme automático | ¿Vuelve a sonar? | | Sí | |
| T-08 3 clientes | ¿Reciben todas las actualizaciones? | | Sí | |

[PENDIENTE: capturas del tablero en PC y celular en estado NORMAL y ALERTA]

---

## 5. Seguridad

| Prueba | Código HTTP esperado | Código obtenido | ¿Cumple? |
|---|---|---|---|
| S-01 Sin credenciales | 401 | | |
| S-02 Credenciales incorrectas | 401 | | |
| S-03 `POST` sin autorización | 401, y el buzzer sigue sonando | | |
| S-04 IP no autorizada | 403 | | |
| S-05 Fuera de la WLAN | Sin conexión | | |
| S-06 `/events` sin credenciales | 401 | | |

---

## 6. Robustez

| Prueba | Resultado | Observaciones |
|---|---|---|
| R-01 Wi-Fi caído | | |
| R-02 Reconexión (tiempo) | | |
| R-03 Falla del DHT22 | | |
| R-04 Reinicio | | |
| R-05 2 h continuas (heap al inicio / al final) | | |

---

## 7. Discusión

[PENDIENTE: 3–5 párrafos que respondan:
- ¿El sistema distingue un descenso normal de uno peligroso? Evidencia de C-03.
- ¿Qué tan confiables son las mediciones frente a las referencias? ¿Qué limita la precisión (LDR, olas, condensación)?
- ¿El tablero y la seguridad cumplen lo que pide el enunciado?
- ¿Qué haría falta para instalarlo en campo?
Comparar con el trabajo de Terán et al. [5] en cuanto a arquitectura modular y validación experimental.]

---

## Navegación

- ⬅️ [Configuración Experimental](03-Configuracion-Experimental)
- ➡️ [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
- 🏠 [Home](Home)
