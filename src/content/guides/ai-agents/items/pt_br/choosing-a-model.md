Escolha o modelo na seção **Model** do formulário de edição:

- **z.ai GLM (latest)**, o padrão, roda no modelo z.ai GLM mais recente.
- **DeepSeek (latest)** roda no modelo DeepSeek Flash mais recente. Geralmente é mais rápido e, em nossos testes de decisões de moderação, teve desempenho tão bom quanto o GLM.

Ambos são hospedados pela DeepInfra, que não treina com seus dados. Não há nada que precise ser mantido atualizado.

### Como novos modelos são incorporados

O FastComments verifica novos lançamentos do GLM e do DeepSeek todos os dias. Uma nova versão é testada primeiro, incluindo decisões de spam e chamadas de ferramentas, e os agentes só migram para ela depois que ela é aprovada. Seus prompts, ferramentas e orçamentos permanecem os mesmos.

Se o modelo estiver sobrecarregado, uma execução pode recorrer a outro em vez de falhar: a versão anterior do GLM para agentes GLM, e o GLM mais recente para agentes DeepSeek.

### Custo

A taxa por token depende do seu plano, não da versão do modelo. Os [limites de orçamento](#budgets-overview) do agente são denominados na moeda da sua conta, e a página [Run History](#run-history) mostra o custo por execução assim que uma execução é concluída.

### Tokens por execução

O uso de tokens de resposta do modelo é registrado em cada gatilho como **tokensUsed**. Ele é incluído nos payloads dos webhooks `trigger.succeeded` e `trigger.failed` (veja [Webhook Payloads](#webhook-payloads)) e exibido em [Run Detail View](#run-detail-view). A quantidade depende de:

- Quanto [Contexto](#context-options) você inclui - contexto do tópico, histórico do usuário e metadados da página adicionam tokens.
- Quão longo é o seu [Prompt inicial](#personality-prompt) e as [Diretrizes da comunidade](#community-guidelines).
- Quantas ferramentas o agente chama em uma única execução (cada chamada de ferramenta e seu resultado passam pelo modelo ida e volta).

**Max Tokens Per Trigger** (padrão 20.000) é o limite superior por execução, definido por agente.

O histórico de execuções e as análises mantêm os números de tokens e custos registrados no momento da execução, de modo que eles não mudam quando um novo modelo é incorporado.