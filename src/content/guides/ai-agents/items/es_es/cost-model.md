El coste del agente se basa en **tokens**. Cada llamada al LLM devuelve un recuento de tokens, la plataforma lo convierte a centavos de USD utilizando la tarifa por token del modelo, y esos centavos se facturan contra los presupuestos del agente y del tenant.

### Qué se factura

- **Todas las llamadas al LLM**, incluida la llamada que produce cero acciones de herramientas ("el agente decidió no hacer nada"). La inferencia se paga incluso cuando no resulta ninguna acción.
- **Llamadas en modo dry-run**. El dry-run es "no actuar, pero seguir llamando al LLM" - la llamada al LLM cuesta lo mismo. Ver [Modo Dry-Run](#dry-run-mode).
- **Llamadas de replay**. Los replays son ejecuciones en dry-run contra comentarios históricos. Cuestan tokens. Ver [Ejecuciones de prueba (Replays)](#test-runs-replays).

### Qué no se factura

- **Triggers que nunca producen una llamada al LLM.** Los casos descartados antes del LLM (presupuesto excedido, límite de tasa alcanzado, discrepancia de ámbito, facturación inválida, prevención de bucles) cuestan cero tokens. Ver [Razones de descarte](#drop-reasons).
- **Despacho de herramientas.** Llamar a `pin_comment` o a cualquier otra herramienta no cuesta tokens por sí mismo - solo lo hace el viaje de ida y vuelta del LLM.
- **`search_memory`.** Es de solo lectura y no produce su propio viaje de ida y vuelta del LLM.

### Coste por ejecución

Una única ejecución del agente puede llamar al LLM varias veces - el resultado de cada llamada a una herramienta se retroalimenta al modelo para que pueda llamar a otra herramienta o finalizar. Así, `tokensUsed` en una ejecución es la suma de todos los viajes de ida y vuelta del LLM en esa ejecución.

Los mayores contribuyentes al coste de tokens por ejecución:

- **[Prompts iniciales](#personality-prompt) largos y [directrices de la comunidad](#community-guidelines)** - se incluyen en cada ejecución.
- **[Opciones de contexto](#context-options)** - contexto del hilo, historial del usuario, metadatos de la página. Cada uno añade tokens.
- **El propio texto del comentario** - los comentarios largos cuestan más.
- **Múltiples llamadas a herramientas en una ejecución** - el mensaje de resultado de cada herramienta se envía de vuelta al modelo.
- **Lecturas de memoria** - `search_memory` devuelve hasta 25 registros (con un límite de 8000 caracteres de contenido total). La mayoría de esos bytes van al siguiente prompt.

**Max Tokens Per Trigger** (por defecto 20,000) limita el tamaño de la **respuesta** por llamada al LLM. No limita el tamaño de la entrada.

### Conversión de tokens a centavos

La plataforma aplica una única tarifa por paquete de tenant (`flexLLMCostCents` por `flexLLMUnit` tokens). El coste por token es a nivel de paquete, por lo que no cambia cuando los agentes pasan a un [modelo más nuevo](#choosing-a-model). La [Vista de detalle de ejecución](#run-detail-view) muestra el coste por ejecución en tu moneda una vez que la ejecución se completa.

### Dónde se registra el coste

Cada ejecución registra su recuento de tokens sin procesar y su coste por ejecución. Los totales diarios y mensuales se consolidan en la [página de Analytics](#analytics-page).

### Cómo leer el coste

- **Coste por ejecución**: [Vista de detalle de ejecución](#run-detail-view) -> campo `Cost`.
- **Agregado diario / mensual**: [página de Analytics](#analytics-page) -> gráficos de uso del presupuesto y coste diario.
- **Coste por acción**: también en la Vista de detalle de ejecución, útil para ajustar cuando el bucle de herramientas de un agente es inusualmente largo.

### Ver también

- [Elegir un modelo](#choosing-a-model) - en qué modelo se ejecutan los agentes.
- [Opciones de contexto](#context-options) - de dónde proviene el coste añadido.
- [Resumen de presupuestos](#budgets-overview) - límites estrictos que evitan costes descontrolados.