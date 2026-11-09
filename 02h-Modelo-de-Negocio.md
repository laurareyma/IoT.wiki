# Modelo de Negocio

> Página 2h de la sección **Solución Propuesta**. Ver también: [Problema y Restricciones](02a-Problema-y-Restricciones), [Selección de Sensores y costos](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos), [Tableros, MQTT y Seguridad](02e-Tablero-Web-y-Seguridad).

---

## 1. Oportunidad

La CAR identificó 20 municipios de Cundinamarca en riesgo extremo de desabastecimiento por El Niño 2026 [2], y el plan de contingencia departamental ordena reforzar el monitoreo hidrometeorológico continuo [4]. Las estaciones del IDEAM y de la CAR cubren cuencas y embalses, pero no los **puntos de consumo comunitarios**: tanques de acueductos veredales, aljibes y reservorios, que son los primeros en secarse. Allí la vigilancia hoy depende de que alguien revise el nivel a mano.

El sistema propuesto llena ese vacío en tres niveles:

- **En el sitio:** un nodo de bajo costo, instalable sin obra civil, que alerta a la comunidad aunque no haya red.
- **En el municipio:** un gateway que guarda todo el histórico y atiende varios nodos.
- **Desde cualquier lugar:** un tablero en la nube con el pronóstico de cuántas horas de agua quedan y una recomendación de racionamiento, para que la alcaldía decida a tiempo sin desplazarse a cada vereda.

---

## 2. Lienzo del modelo de negocio (Business Model Canvas)

| Bloque | Contenido |
|---|---|
| **Segmentos de clientes** | **Compradores:** alcaldías de Sabana Centro (Cajicá, Chía, Cogua, Cota, Gachancipá, Nemocón, Sopó, Tabio, Tenjo, Tocancipá y Zipaquirá) y sus oficinas de gestión del riesgo; empresas de servicios públicos municipales. **Usuarios:** operadores de acueductos veredales, Juntas de Acción Comunal y funcionarios de gestión del riesgo. **Aliado institucional:** CAR Cundinamarca |
| **Propuesta de valor** | Alerta temprana de desabastecimiento en el punto de consumo, que distingue un descenso normal de uno peligroso y sugiere su causa (fuga o evaporación). Además, pronostica cuántas horas de agua quedan y recomienda qué hacer. La alarma en el sitio no depende de internet ni de la nube; la nube agrega acceso remoto, notificaciones y análisis. Los datos quedan también en el gateway del municipio |
| **Canales** | Contratación pública directa o de mínima cuantía; proyectos de gestión del riesgo financiados con recursos departamentales o de regalías; demostraciones con la CAR y la UAEGRD de Cundinamarca |
| **Relación con clientes** | Instalación y capacitación a operadores, JAC y funcionarios; soporte técnico; mantenimiento anual (limpieza del sensor ultrasónico, verificación de calibración, actualización del gateway) |
| **Fuentes de ingreso** | (1) Venta e instalación de los nodos y del gateway; (2) **suscripción anual al servicio de monitoreo remoto**: tablero global, notificaciones, pronóstico y recomendaciones de la IA, y administración de usuarios; (3) contrato anual de mantenimiento; (4) opcional: calibración de umbrales por tanque e informes del histórico para planear racionamientos |
| **Recursos clave** | Diseño del hardware, el firmware y el programa del gateway; conocimiento de la lógica de fusión y su calibración; histórico de datos en SQLite, que mejora los pronósticos con el tiempo; proveedores locales de componentes |
| **Actividades clave** | Ensamble y pruebas de cada nodo; instalación y configuración del gateway; configuración de los tableros y los usuarios; calibración de la altura del tanque y los umbrales; mantenimiento |
| **Socios clave** | Alcaldías (proveen la WLAN, la conexión a internet y el punto de instalación); plataforma IoT en la nube (Ubidots); proveedor de la API de IA (Google, Gemini); CAR e IDEAM (datos de referencia para calibrar el índice de evaporación); universidades (validación técnica); proveedores de electrónica |
| **Estructura de costos** | **Únicos:** hardware de cada nodo y del gateway, carcasa resistente a la intemperie, ensamble, instalación y capacitación. **Recurrentes:** plan de la plataforma en la nube, consumo de la API de IA, conexión a internet del gateway (normalmente a cargo de la alcaldía), desplazamientos y mantenimiento |

---

## 3. Costos

### 3.1 Costo de un nodo

| Concepto | Costo (COP) | Fuente |
|---|---|---|
| Sensores y actuadores | 101.100 | [Lista de materiales](02b-Seleccion-de-Sensores#5-lista-de-materiales-y-costos) |
| Componentes pasivos, transistor, protoboard o PCB, cables | No cotizado | |
| Fuente de 5 V | No cotizado | |
| Carcasa IP67 | No cotizado | Requiere cotización con proveedor |
| **Costo directo del nodo** | **Más de 101.100** | Solo están cotizados los sensores y actuadores |

### 3.2 Costo del gateway

| Concepto | Costo (COP) | Fuente |
|---|---|---|
| Raspberry Pi | No cotizado | El modelo no se registró en esta entrega |
| Tarjeta microSD | No cotizado | |
| Fuente de alimentación | No cotizado | |
| Carcasa | No cotizado | |
| **Costo directo del gateway** | **No calculado** | Faltan las cotizaciones de las filas anteriores |

### 3.3 Costo por punto de monitoreo

Un gateway atiende varios nodos del mismo municipio, así que su costo se reparte entre ellos:

```
costo por punto = costo del nodo + (costo del gateway / número de nodos)
```

Por ejemplo, con 5 tanques en un mismo municipio, cada punto carga con una quinta parte del gateway. Cuantos más puntos se instalen, más se acerca el costo por punto al costo del nodo solo.

### 3.4 Costos recurrentes

| Concepto | Quién lo paga | Cómo se controla |
|---|---|---|
| Plan de la plataforma en la nube (Ubidots) | Incluido en la suscripción anual | El gateway promedia por minuto antes de enviar, lo que reduce el volumen de datos y permite un plan más pequeño ([02e, sección 5.3](02e-Tablero-Web-y-Seguridad#53-procesamiento-local-antes-de-enviar)) |
| API de IA (Gemini) | Incluido en la suscripción anual | Se consulta en un periodo fijo, no con cada lectura |
| Internet del gateway | La alcaldía | El gateway puede usar la conexión que ya tiene la sede donde se instala |

El precio de venta debe cubrir el hardware, el ensamble y las pruebas, la instalación con capacitación y un margen. La suscripción anual debe cubrir los costos recurrentes y el soporte.

---

## 4. Comparación con alternativas

| Alternativa | Costo | Ventaja | Limitación frente a este sistema |
|---|---|---|---|
| Revisión manual del tanque | Solo tiempo del operador | No requiere equipos | No detecta a tiempo un descenso acelerado; no hay registro |
| Estación hidrometeorológica profesional | Muy alto | Precisión certificada | No se justifica en cada tanque veredal; no alerta a la comunidad en el sitio |
| Sensor de nivel IoT comercial con plataforma en la nube | Medio, más suscripción mensual | Instalación rápida | Si falla internet, deja de alertar; los datos quedan solo en el proveedor; mide nivel, pero no lo combina con el clima ni pronostica |
| **Este sistema** | Bajo por punto | Alerta local sin red; histórico propio en el gateway; fusión de nivel y clima; pronóstico y recomendación con IA; tablero local y global | Menor precisión que una estación; el LDR solo da radiación relativa; el tablero global depende de un proveedor externo |

**Diferenciador:** el sistema no se limita a medir el nivel. Combina nivel y clima para decidir si hay peligro, alerta en el sitio aunque no haya red y le dice a la autoridad cuántas horas quedan y qué hacer.

---

## 5. Viabilidad

| Dimensión | Evaluación |
|---|---|
| **Técnica** | Se usan componentes de prototipado rápido disponibles en Colombia y servicios en la nube ya existentes (Ubidots, Gemini). El prototipo se valida con el [Protocolo de Pruebas](05-Autoevaluacion-Protocolo-de-Pruebas). Para campo falta: carcasa IP67, alimentación solar, protección del ultrasónico contra la condensación y calibración con una estación de referencia ([Trabajo Futuro](06-Conclusiones-Retos-Trabajo-Futuro)) |
| **Económica** | El costo de los sensores (101.100 COP) es una fracción del de una estación profesional, y el gateway se reparte entre varios nodos. Los costos recurrentes se cubren con la suscripción anual |
| **Operativa** | Consultar los tableros solo requiere un navegador. El mantenimiento del nodo es simple (limpieza del sensor y revisión de conexiones) y lo puede hacer el operador del acueducto con capacitación básica. El gateway se administra de forma remota |
| **Regulatoria** | Instalar el nodo sobre un cuerpo de agua natural puede requerir permiso de la CAR; en tanques y reservorios comunitarios basta la autorización del acueducto o la JAC. Los datos medidos son ambientales, no personales. Los únicos datos personales son los de los usuarios de los tableros (nombre, correo), que deben tratarse según la Ley 1581 de 2012 de protección de datos personales [28] |
| **Riesgos** | Robo o vandalismo del nodo en zonas rurales; falta de mantenimiento; ciclos de contratación pública lentos; cambios de precio o de condiciones de la plataforma en la nube o de la API de IA. Mitigación: instalación en lugares con custodia comunitaria, contrato de mantenimiento incluido desde la compra, y una arquitectura en la que la alarma y el histórico no dependen del proveedor externo |

Las referencias [n] están en [Referencias](07-Referencias).

---

## Navegación

- ⬅️ [Estándares y Criterios de Diseño](02g-Estandares-y-Criterios-de-Diseno)
- ➡️ [Configuración Experimental](03-Configuracion-Experimental)
- 🏠 [Home](Home)
