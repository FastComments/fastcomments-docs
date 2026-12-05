Elige el modelo en la sección **Model** del formulario de edición:

- **z.ai GLM (latest)**, el predeterminado, se ejecuta en el modelo z.ai GLM más reciente.
- **DeepSeek (latest)** se ejecuta en el modelo DeepSeek Flash más reciente. Suele ser más rápido y rindió tan bien como GLM en nuestras pruebas de decisiones de moderación.

Ambos están alojados por DeepInfra, que no entrena con tus datos. No hay nada que mantener actualizado.

### Cómo se adoptan los nuevos modelos

FastComments comprueba a diario si hay nuevas versiones de GLM y DeepSeek. Una nueva versión se prueba primero, incluidas las decisiones de spam y las llamadas a herramientas, y los agentes solo se mudan a ella una vez que pasa las pruebas. Tus prompts, herramientas y presupuestos permanecen igual.

Si el modelo está sobrecargado, una ejecución puede recurrir a otro en lugar de fallar: la versión GLM anterior para los agentes GLM, y el GLM más reciente para los agentes DeepSeek.

### Coste

La tarifa por token depende de tu plan, no de la versión del modelo. Los [límites de presupuesto](#budgets-overview) del agente se denominan en la moneda de tu cuenta, y la página [Run History](#run-history) muestra el coste por ejecución una vez que esta se completa.

### Tokens por ejecución

El uso de tokens de respuesta del modelo se registra en cada activación como **tokensUsed**. Se incluye en las cargas útiles de los webhooks `trigger.succeeded` y `trigger.failed` (ver [Webhook Payloads](#webhook-payloads)) y se muestra en [Run Detail View](#run-detail-view). La cantidad depende de:

- Cuánto [Context](#context-options) incluyas: el contexto del hilo, el historial del usuario y los metadatos de la página añaden tokens.
- La longitud de tu [Initial prompt](#personality-prompt) y de tus [Community guidelines](#community-guidelines).
- Cuántas herramientas llama el agente en una sola ejecución (cada llamada a una herramienta y su resultado viaja de ida y vuelta a través del modelo).

**Max Tokens Per Trigger** (por defecto 20,000) es el límite superior por ejecución, configurado por agente.

El historial de ejecuciones y las analíticas conservan las cifras de tokens y coste registradas en el momento de la ejecución, por lo que no cambian cuando se adopta un nuevo modelo.