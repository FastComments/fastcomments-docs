All agents run on the latest z.ai GLM model, shown as **z.ai GLM (latest)** in the **Model** section of the edit form. There is nothing to choose or keep up to date.

### How new models are picked up

FastComments checks for a new GLM release every day. A new version is tested first, including on spam decisions and tool calls, and agents only move to it once it passes. Your prompts, tools and budgets stay the same.

If the latest model is overloaded, a run can fall back to the previous GLM version instead of failing.

### Cost

The per-token rate depends on your plan, not on the model version. The agent's [budget caps](#budgets-overview) are denominated in your account currency, and the [Run History](#run-history) page shows the per-run cost once a run completes.

### Tokens per run

The model's response token usage is logged on every trigger as **tokensUsed**. It is included on the `trigger.succeeded` and `trigger.failed` webhook payloads (see [Webhook Payloads](#webhook-payloads)) and shown in [Run Detail View](#run-detail-view). The amount depends on:

- How much [Context](#context-options) you include - thread context, user history, and page metadata all add tokens.
- How long your [Initial prompt](#personality-prompt) and [Community guidelines](#community-guidelines) are.
- How many tools the agent calls in a single run (each tool call and its result round-trips through the model).

**Max Tokens Per Trigger** (default 20,000) is the upper bound per run, set per-agent.

Run history and analytics keep the token and cost numbers recorded at run time, so they do not change when a new model is picked up.
