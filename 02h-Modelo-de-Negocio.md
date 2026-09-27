# Modelo de Negocio

> Página 2h de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Selección de Sensores y costos](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos).

---

## 1. Oportunidad

La CAR identificó 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento por El Niño 2026 [2], y el plan de contingencia departamental ordena reforzar el monitoreo hidrometeorológico continuo [4]. Las estaciones del IDEAM y de la CAR cubren cuencas y embalses, pero no los **puntos de consumo comunitarios**: tanques de acueductos veredales, aljibes y reservorios, que son los primeros en secarse. Allí la vigilancia hoy depende de que alguien revise el nivel a mano.

El nodo propuesto llena ese vacío: es de bajo costo, se instala sin obra civil, alerta en el sitio aunque no haya red y da a la alcaldía un tablero en su propia WLAN, sin suscripciones a plataformas en la nube.

---

## 2. Lienzo del modelo de negocio (Business Model Canvas)

| Bloque | Contenido |
|---|---|
| **Segmentos de clientes** | **Compradores:** alcaldías de Sabana Centro (Cajicá, Chía, Cogua, Cota, Gachancipá, Nemocón, Sopó, Tabio, Tenjo, Tocancipá y Zipaquirá) y sus oficinas de gestión del riesgo; empresas de servicios públicos municipales. **Usuarios:** operadores de acueductos veredales y Juntas de Acción Comunal. **Aliado institucional:** CAR Cundinamarca |
| **Propuesta de valor** | Alerta temprana de desabastecimiento en el punto de consumo, que distingue un descenso normal de uno peligroso y sugiere su causa (fuga o evaporación). Funciona sin internet, no tiene costos mensuales de nube y los datos quedan en la red del municipio |
| **Canales** | Contratación pública directa o de mínima cuantía; proyectos de gestión del riesgo financiados con recursos departamentales o de regalías; demostraciones con la CAR y la UAEGRD de Cundinamarca |
| **Relación con clientes** | Instalación y capacitación a operadores y JAC; soporte y mantenimiento anual (limpieza del sensor ultrasónico, verificación de calibración) |
| **Fuentes de ingreso** | (1) Venta del nodo instalado; (2) contrato anual de mantenimiento; (3) opcional: calibración de umbrales para cada tanque y reportes del histórico para la toma de decisiones de racionamiento |
| **Recursos clave** | Diseño del hardware y firmware; conocimiento de la lógica de fusión y su calibración; proveedores locales de componentes |
| **Actividades clave** | Ensamble y pruebas de cada nodo; instalación en sitio; calibración de la altura del tanque y los umbrales; mantenimiento |
| **Socios clave** | Alcaldías (proveen la WLAN y el punto de instalación); CAR e IDEAM (datos de referencia para calibrar el índice de evaporación); universidades (validación técnica); proveedores de electrónica |
| **Estructura de costos** | Hardware por nodo; carcasa resistente a la intemperie; mano de obra de ensamble, instalación y capacitación; desplazamientos a veredas; mantenimiento |

---

## 3. Costo por nodo

| Concepto | Costo (COP) | Fuente |
|---|---|---|
| Sensores y actuadores | 101.100 | [Lista de materiales](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos) |
| Componentes pasivos, transistor, protoboard o PCB, cables | [PENDIENTE] | Completar en 02b |
| Fuente de 5 V | [PENDIENTE] | Completar en 02b |
| Carcasa IP54 | [PENDIENTE] | Cotizar |
| **Costo directo de hardware** | **[PENDIENTE]** | |

El precio de venta debe cubrir el hardware, el ensamble y pruebas, la instalación con capacitación y un margen. [PENDIENTE: definir el precio con cotizaciones reales]

---

## 4. Comparación con alternativas

| Alternativa | Costo | Ventaja | Limitación frente a este nodo |
|---|---|---|---|
| Revisión manual del tanque | Solo tiempo del operador | No requiere equipos | No detecta a tiempo un descenso acelerado; no hay registro |
| Estación hidrometeorológica profesional | Muy alto | Precisión certificada | No se justifica en cada tanque veredal; no alerta a la comunidad en el sitio |
| Sensor de nivel IoT comercial con plataforma en la nube | Medio, más suscripción mensual | Instalación rápida | Depende de internet y de un proveedor externo; los datos salen del municipio; no combina clima y nivel |
| **Este nodo** | Bajo | Alerta local sin red, tablero propio, fusión de variables | Menor precisión que una estación; el LDR solo da radiación relativa |

---

## 5. Viabilidad

| Dimensión | Evaluación |
|---|---|
| **Técnica** | Se usan componentes de prototipado rápido disponibles en Colombia. El prototipo valida la lógica ([Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas)). Para campo falta: carcasa IP54, alimentación solar, protección del ultrasónico contra la condensación y calibración con una estación de referencia ([Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro)) |
| **Económica** | El costo de los sensores (101.100 COP) es una fracción del de una estación profesional. No hay costos recurrentes de nube ni de conectividad celular |
| **Operativa** | Operar el nodo solo requiere un navegador. El mantenimiento es simple (limpieza del sensor y revisión de conexiones) y lo puede hacer el operador del acueducto con capacitación básica |
| **Regulatoria** | Instalarlo sobre un cuerpo de agua natural puede requerir permiso de la CAR; en tanques y reservorios comunitarios basta la autorización del acueducto o la JAC. Los datos no son personales |
| **Riesgos** | Robo o vandalismo del nodo en zonas rurales; falta de mantenimiento; ciclos de contratación pública lentos. Mitigación: instalación en lugares con custodia comunitaria y contrato de mantenimiento incluido desde la compra |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Estándares y Criterios de Diseño](02g-Estandares-y-Criterios-de-Diseno)
- ➡️ [Configuración Experimental](03-Configuracion-Experimental)
- 🏠 [Home](Home)
