Os AI Agents estão disponíveis nos planos **Flex**, **Pro** e **Unlimited**, e nos planos **Plus** e **Business** para contas que os possuem. Os planos Creators e Mini não os incluem.

### Limites por plano

Cada nível de plano define:

- **Limites padrão de orçamento diário e mensal.** Você pode reduzir esses valores por agente; aumentar o limite por conta requer um plano com um teto mais alto. Veja [Visão Geral de Orçamentos](#budgets-overview).

Os números exatos são exibidos na [página de preços](https://fastcomments.com/traffic-pricing) e na página de faturamento da sua conta. Eles também são exibidos diretamente no formulário de edição do agente, para que você nunca precise sair do formulário para encontrar seu limite.

O FastComments Pro e o FastComments Business incluem $200/mês em uso de IA, e o FastComments Plus inclui $50/mês. O FastComments Unlimited não tem limite de uso de IA nem de número de agentes. O Flex é cobrado à taxa de $20 por milhão de tokens. Os agentes usam o modelo mais recente da z.ai GLM ou DeepSeek, o que você escolher, pela mesma taxa.

### O faturamento deve estar válido

Os AI Agents só são executados quando o tenant possui **faturamento válido registrado**. Se o método de pagamento se tornar inválido, todos os agentes são pausados e a página de AI Agents exibe um banner direcionando quem tem a função **Billing Admin** a atualizar o faturamento. Os agentes retomam automaticamente assim que o faturamento for restaurado - sem repetição ou preenchimento retroativo de gatilhos disparados durante a interrupção.

Este é um pré-requisito rigoroso: o gasto de tokens é cobrado na sua conta, então a plataforma não despachará nenhuma chamada de LLM sem um método de pagamento funcional.

### Quem pode gerenciar agentes

As páginas de administração de agentes são restritas à função de dashboard **Customization Admin**. Os **Comment Moderator Admins** podem revisar e decidir aprovações (veja [Fluxo de Aprovação](#approval-workflow)), mas não podem criar ou editar agentes. Os **Billing Admins** recebem [e-mails de alerta de orçamento](#budget-alerts) independentemente de terem ou não acesso aos agentes.