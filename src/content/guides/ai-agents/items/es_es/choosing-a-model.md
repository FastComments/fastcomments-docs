Todos los agentes se ejecutan en el último modelo z.ai GLM, que se muestra como **z.ai GLM (latest)** en la sección **Model** del formulario de edición. No hay nada que elegir ni mantener actualizado.

### Cómo se incorporan los nuevos modelos

FastComments comprueba a diario si hay una nueva versión de GLM. Una nueva versión se prueba primero, incluidas las decisiones de spam y las llamadas a herramientas, y los agentes solo pasan a ella una vez que supera las pruebas. Sus prompts, herramientas y presupuestos permanecen igual.

Si el último modelo está sobrecargado, una ejecución puede recurrir a la versión anterior de GLM en lugar de fallar.

### Coste

La tarifa por token depende de su plan, no de la versión del modelo. Los [límites de presupuesto](#budgets-overview) del agente se expresan en la moneda de su cuenta, y la página [Run History](#run-history) muestra el coste por ejecución una vez que esta se completa.

### Tokens por ejecución

El uso de tokens de respuesta del modelo se registra en cada activación como **tokensUsed**. Se incluye en las cargas de los webhooks `trigger.succeeded` y `trigger.failed` (consulte [Webhook Payloads](#webhook-payloads)) y se muestra en [Run Detail View](#run-detail-view). La cantidad depende de:

- Cuánto [Context](#context-options) incluya: el contexto del hilo, el historial del usuario y los metadatos de la página añaden tokens.
- La longitud de su [Initial prompt](#personality-prompt) y de sus [Community guidelines](#community-guidelines).
- Cuántas herramientas llama el agente en una sola ejecución (cada llamada a una herramienta y su resultado hacen un recorrido de ida y vuelta a través del modelo).

**Max Tokens Per Trigger** (por defecto 20.000) es el límite superior por ejecución, configurado por agente.

El historial de ejecuciones y las analíticas conservan las cifras de tokens y costes registradas en el momento de la ejecución, por lo que no cambian cuando se incorpora un nuevo modelo.