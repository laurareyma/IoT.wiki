# Configuración Experimental

> Sección 3 de la documentación. Ver también: [Autoevaluación del Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas), [Resultados y Análisis](04-Resultados-y-Analisis).

---

## 1. Objetivo

Reproducir en laboratorio las condiciones de un punto de almacenamiento de agua en Sabana Centro para validar cada requisito del enunciado: medición, fusión, alerta en el sitio, tablero web y acceso restringido. La instalación sobre un cuerpo de agua real requeriría permiso de la CAR ([02a](02a-Problema-y-Restricciones#4-restricciones-de-diseño-identificadas)), así que el punto se simula con una maqueta.

---

## 2. Maqueta del punto de monitoreo

| Elemento | Descripción |
|---|---|
| Tanque | [PENDIENTE: tipo de recipiente, material y dimensiones] |
| Altura sensor–fondo (`TANQUE_ALTURA_CM`) | [PENDIENTE: valor medido y configurado en `config.h`] |
| Montaje del HC-SR04 | [PENDIENTE: en la tapa, apuntando perpendicular a la superficie del agua, a ≥ 2 cm del nivel máximo (distancia mínima del sensor)] |
| Ubicación del DHT22, BMP280 y LDR | [PENDIENTE: fuera del tanque, junto a la maqueta; el LDR orientado hacia la fuente de luz] |
| Carcasa del circuito | [PENDIENTE] |
| Alimentación | [PENDIENTE: USB del computador o fuente de 5 V] |

[PENDIENTE: foto de la maqueta con cada elemento señalado]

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

---

## 4. Red y dispositivos cliente

| Elemento | Configuración |
|---|---|
| WLAN (simula la red de la alcaldía) | [PENDIENTE: router o hotspot, modelo, SSID de prueba, WPA2, banda de 2.4 GHz] |
| IP del ESP32 | [PENDIENTE: IP asignada o reservada por DHCP] |
| Subred | [PENDIENTE: por ejemplo 192.168.1.0/24] |
| Cliente autorizado 1 | [PENDIENTE: PC, sistema operativo y navegador] |
| Cliente autorizado 2 | [PENDIENTE: celular, sistema operativo y navegador] |
| Cliente no autorizado (S-04) | [PENDIENTE: dispositivo excluido de `IPS_AUTORIZADAS`] |
| Cliente fuera de la red (S-05) | Celular con datos móviles |

---

## 5. Instrumentos de referencia

| Variable | Instrumento de referencia | Resolución |
|---|---|---|
| Nivel del agua | [PENDIENTE: regla o cinta métrica fijada al tanque] | [PENDIENTE] |
| Temperatura y humedad | [PENDIENTE: termohigrómetro de referencia] | [PENDIENTE] |
| Presión | [PENDIENTE: estación IDEAM más cercana, app de referencia o barómetro] | [PENDIENTE] |
| Tiempo | Marcas de tiempo del firmware (`t_ms`) y consola del navegador | 1 ms |

---

## 6. Software y registro de datos

| Herramienta | Versión | Uso |
|---|---|---|
| Arduino IDE | [PENDIENTE] | Compilar y cargar el firmware |
| Core esp32 (Espressif) | 3.3.12 | Plataforma del ESP32 |
| Firmware | `firmware/monitor_hidrico` | Ver [Anexos](08a-Anexos#a-código-fuente) |
| Monitor Serie (115200 baudios) | — | Registro CSV de cada medición |
| `firmware/pruebas/analizar_csv.py` | — | Estadísticas y gráficas a partir del CSV |
| Navegador | [PENDIENTE] | Tablero; consola de desarrollador para medir latencia (T-03) |
| `curl` | — | Pruebas de seguridad sin navegador (S-03) |

**Parámetros del firmware durante las pruebas:** periodo de medición de 5 s, ventana de 6 muestras, pesos 0.5 / 0.3 / 0.2, umbrales 0.40 / 0.65, histéresis 0.05, persistencia de 3 muestras. Si algún parámetro se cambió para una prueba, se indica en su resultado.

---

## 7. Procedimiento general

1. Armar el circuito y revisar el [checklist de armado](02d-Esquematico-ESP32#4-checklist-de-armado-antes-de-energizar).
2. Medir con la regla la altura sensor–fondo y configurarla en `TANQUE_ALTURA_CM`.
3. Cargar el firmware, abrir el Monitor Serie y anotar la IP que aparece en el LCD.
4. Esperar 30 s para que se llene la ventana móvil (`ventana_llena = true` en el tablero).
5. Ejecutar cada prueba del [protocolo](05-Autoevaluacion-Protocolo-de-Pruebas) en el orden P → C → A → T → S → R → X, guardando el CSV de cada una con el nombre de la prueba (ej. `C-03c.csv`).
6. Procesar cada CSV con `analizar_csv.py`, pegar las tablas en [Resultados](04-Resultados-y-Analisis) y subir las gráficas y los CSV a los anexos.

---

## Navegación

- ⬅️ [Modelo de Negocio](02h-Modelo-de-Negocio)
- ➡️ [Resultados y Análisis](04-Resultados-y-Analisis)
- 🏠 [Home](Home)
