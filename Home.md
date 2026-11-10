# Sistema IoT de Monitoreo Hídrico para Sabana Centro

Ante la crisis hídrica agravada por el Fenómeno de El Niño 2026 en Sabana Centro (Cundinamarca), este proyecto propone un ecosistema IoT para vigilar el agua en tanques y reservorios comunitarios. Un nodo ESP32 mide en tiempo real el nivel de agua y las variables meteorológicas asociadas a la evaporación potencial, y una lógica de fusión combina nivel, velocidad de descenso y evaporación para distinguir un descenso normal de uno peligroso. Ante riesgo de desabastecimiento, el nodo activa una alarma física en el sitio (LCD, semáforo y buzzer) que funciona aunque no haya red.

El nodo envía sus datos por **MQTT** a un **gateway Raspberry Pi**, que los guarda en una base de datos **SQLite** y los reenvía por MQTT a la plataforma en la nube **Ubidots**. Un **módulo de IA** en el gateway usa el histórico para estimar en cuántas horas se agotaría el agua y redacta, con IA generativa, una recomendación de racionamiento. Las autoridades consultan dos tableros con acceso restringido: uno **local**, alojado en el ESP32 y accesible desde la WLAN de la alcaldía, y uno **global** en Ubidots, accesible desde cualquier parte de Colombia. En ambos pueden ver los valores actuales, el histórico y las alertas, recibir notificaciones y silenciar la alarma física.

## 🎥 Videos

- **Challenge 3:** [Video de validación — Corte 3](https://youtu.be/_L7feSzYhwY)
- Challenge 2: [Video de validación — Corte 2](https://youtu.be/eUURwKq-KeM)
- Challenge 1: [Video del proyecto - Corte 1](https://youtu.be/0chmTnOnVls)

## 🎯 Acceso rápido

- ¿Qué restricciones tiene y cómo se cumplen? → [Problema y Restricciones](02a-Problema-y-Restricciones)
- ¿Cómo decide cuándo alertar? → [Arquitectura y Lógica de Fusión](02c-Arquitectura-y-Logica-de-Fusion)
- ¿Cómo viajan los datos y quién puede entrar? → [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad)
- ¿Funcionó en las pruebas? → [Resultados y Análisis](04-Resultados-y-Analisis) · [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
- ¿Qué se usó de IA y cómo se validó? → [Declaración de Uso de IA](10-Declaracion-Uso-de-IA)

## 📂 Índice

1. [Resumen general](01-Resumen-General): motivación, justificación y estructura de la documentación
2. **Solución propuesta**
   - 2a. [Problema y restricciones](02a-Problema-y-Restricciones)
   - 2b. [Selección de sensores y lista de materiales](02b-Seleccion-de-Sensores)
   - 2c. [Arquitectura y lógica de fusión](02c-Arquitectura-y-Logica-de-Fusion)
   - 2d. [Esquemático ESP32](02d-Esquematico-ESP32)
   - 2e. [Tableros de control, MQTT y seguridad](02e-Tablero-Web-y-Seguridad)
   - 2f. [Diagramas UML](02f-Diagramas-UML)
   - 2g. [Estándares de ingeniería y criterios de diseño](02g-Estandares-y-Criterios-de-Diseno)
   - 2h. [Modelo de negocio](02h-Modelo-de-Negocio)
3. [Configuración experimental](03-Configuracion-Experimental)
4. [Resultados y análisis](04-Resultados-y-Analisis)
5. [Autoevaluación del protocolo de pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)
6. [Conclusiones, retos y trabajo futuro](06-Conclusiones-Retos-Trabajo-Futuro)
7. [Referencias](07-Referencias)
8. [Anexos](08a-Anexos): código fuente documentado, actas de reunión · [Esquemáticos completos](08b-Esquematicos-Completos) · [Actas de reunión](08c-Actas-de-Reunion)
9. [Equipo: roles y contribuciones](09-Equipo-Roles-y-Contribuciones)
10. [Declaración de uso de IA](10-Declaracion-Uso-de-IA)

## 👥 Equipo

| Integrante | Rol |
|---|---|
| Laura Vanesa Reyes Martínez | Diseño y documentación |
| Ana María Cordero Escobar | Implementación, gateway y pruebas |

Actividades y contribuciones detalladas en [Equipo: roles y contribuciones](09-Equipo-Roles-y-Contribuciones).

*Internet de las Cosas · Facultad de Ingeniería · Universidad de La Sabana · 2026-2*
