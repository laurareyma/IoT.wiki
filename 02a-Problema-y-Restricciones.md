# Problema y Restricciones

> Página 2a de la sección **Solución Propuesta**. Ver también: [Selección de Sensores](02b-Seleccion-de-Sensores), [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion).

---

## 1. El reto
 
Desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro (Cundinamarca), y alertar rápidamente a la comunidad y autoridades locales ante niveles de desabastecimiento o sequía peligrosos, en el contexto de la crisis hídrica agravada por el Fenómeno de El Niño 2026.

**Pregunta guía del reto:**
 
> ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas in situ, sin el uso de redes de comunicación convencionales?

---

## 2. Restricciones técnicas obligatorias (del enunciado)
 
Estas restricciones **no son negociables** — vienen dadas por el enunciado del Challenge, no son decisión del equipo:
 
1. **Microcontrolador tipo ESP32 / Arduino / Intel Galileo.**
   ⚠️ **Explícitamente prohibido:** Raspberry Pi.
2. **Notificación in situ:** alarma física y visualización de variables en tiempo real, **sin uso de ninguna red de comunicaciones ni tecnología física de comunicación** (WiFi, BLE, LoRa, GSM, etc.).



---

## 3. Problema acotado (planteamiento del equipo)
 
Dispositivo embebido autónomo, instalable en un punto crítico de suministro/almacenamiento de agua (reservorio veredal, tanque comunitario, aljibe o quebrada de una vereda de Sabana Centro), que:
 
- Mide continuamente el **nivel de agua** + variables meteorológicas asociadas a la **evaporación potencial**.
- Aplica **lógica de fusión** para distinguir descenso normal vs. peligroso.
- Emite **alerta física in situ** (visual + sonora), sin depender de redes de comunicación.

### Usuarios / beneficiarios
 
- Líderes comunitarios y Juntas de Acción Comunal (JAC)
- Operadores de acueductos veredales
- Autoridades locales (alcaldías, CAR)
### Criterio de "alerta válida"
 
No basta con un nivel bajo instantáneo — puede ser normal en época seca. Se requiere la combinación de:
 
- **(a)** nivel/caudal por debajo de umbral crítico, **y**
- **(b)** condiciones meteorológicas que aceleran el agotamiento (alta evaporación potencial: temperatura alta + humedad baja + alta radiación).
> Este criterio combinado es el núcleo de la lógica de fusión — ver [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion) para el desarrollo completo.

---

| Categoría | Restricción específica |
|---|---|
| **Técnica** | ESP32 (no Raspberry Pi); operación 100% standalone, sin WiFi/BLE/LoRa activos para la alerta; autonomía mínima de varios días. |
| **Económica** | Presupuesto bajo (sensores tipo YF-S201, DHT22, BMP280, LDR — pocos dólares c/u). |
| **Regulatoria** | Instalación sobre cuerpo de agua natural puede requerir permiso CAR; prototipo de curso simula el punto (tanque/reservorio controlado). |
| **Espacio** | Nodo compacto, resistente a intemperie (IP54+ deseable), montable sin obra civil. |
| **Escalabilidad** | Umbrales configurables (no hardcodeados) para replicar el nodo en múltiples puntos. |

---

## 5. Cómo se cumplen las restricciones (síntesis para el jurado)
 
| Restricción del enunciado | Cómo se cumple en este diseño |
|---|---|
| Microcontrolador ESP32/Arduino/Intel Galileo (no Raspberry Pi) | ESP32 — ver justificación completa en [Esquemático ESP32](02d-Esquematico-ESP32) |
| Alerta in situ sin redes de comunicación | WiFi/BLE del ESP32 presentes en el chip pero **no usados** para la función de alerta; notificación 100% local vía OLED + LED semáforo + buzzer/relé |

---

## Navegación
 
- ⬅️ [Resumen General](01-Resumen-General)
- ➡️ [Selección de Sensores](02b-Seleccion-de-Sensores)
- 🏠 [Home](Home)
