Todos os agentes executam no modelo mais recente z.ai GLM, exibido como **z.ai GLM (latest)** na seção **Model** do formulário de edição. Não há nada para escolher ou manter atualizado.

### Como novos modelos são incorporados

O FastComments verifica diariamente se há um novo lançamento do GLM. Uma nova versão é testada primeiro, incluindo em decisões de spam e chamadas de ferramentas, e os agentes só migram para ela depois que ela é aprovada. Seus prompts, ferramentas e orçamentos permanecem os mesmos.

Se o modelo mais recente estiver sobrecarregado, uma execução pode recorrer à versão anterior do GLM em vez de falhar.

### Custo

A taxa por token depende do seu plano, não da versão do modelo. Os [limites de orçamento](#budgets-overview) do agente são denominados na moeda da sua conta, e a página [Run History](#run-history) exibe o custo por execução assim que uma execução é concluída.

### Tokens por execução

O uso de tokens de resposta do modelo é registrado em cada gatilho como **tokensUsed**. Ele é incluído nos payloads dos webhooks `trigger.succeeded` e `trigger.failed` (veja [Webhook Payloads](#webhook-payloads)) e exibido em [Run Detail View](#run-detail-view). A quantidade depende de:

- Quanto [Context](#context-options) você inclui - contexto da thread, histórico do usuário e metadados da página adicionam tokens.
- Quão longos são o seu [Initial prompt](#personality-prompt) e as [Community guidelines](#community-guidelines).
- Quantas ferramentas o agente chama em uma única execução (cada chamada de ferramenta e seu resultado passam pelo modelo ida e volta).

**Max Tokens Per Trigger** (padrão 20.000) é o limite superior por execução, definido por agente.

O histórico de execuções e as análises mantêm os números de tokens e custo registrados no momento da execução, de modo que eles não mudam quando um novo modelo é incorporado.