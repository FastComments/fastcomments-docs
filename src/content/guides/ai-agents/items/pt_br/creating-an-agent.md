Na [página de Agentes de IA](https://fastcomments.com/auth/my-account/ai-agents) você pode criar um agente de duas formas:

- **A partir de um modelo.** Clique em **Browse templates** e escolha um dos quatro agentes iniciais integrados. O formulário aparece pré-preenchido e o status do agente é **Dry Run**. Veja [Modelos Iniciais](#starter-templates).
- **Do zero.** Clique em **Create new agent**. O formulário aparece em branco.

De qualquer forma, o mesmo formulário de edição é o que você salva e edita depois. Esta página percorre o formulário de cima a baixo.

### Básico

- **Nome interno.** Um identificador curto usado apenas nos painéis administrativos (histórico de execuções, análises, logs de auditoria). Minúsculas com underscores funcionam bem: `moderator`, `welcome_greeter`. Se o nome interno de um modelo já estiver em uso, o formulário adiciona um sufixo automaticamente (`tos_enforcer_2`, etc.).
- **Nome de exibição.** Mostrado publicamente sempre que o agente postar um comentário. É o que seus leitores veem.
- **Status.** Desativado, Dry Run ou Ativado. Novos agentes sempre começam em Dry Run. Veja [Estados de Status](#status-states).

### Modelo

Os agentes sempre executam no modelo z.ai GLM mais recente. Veja [Escolhendo um Modelo](#choosing-a-model).

### Orçamento

Limites diários e mensais opcionais na moeda da sua conta, além de uma lista de verificação de **Alert thresholds** (padrão 80% e 100%). Veja [Visão Geral de Orçamentos](#budgets-overview) e [Alertas de Orçamento](#budget-alerts).

### Personalidade

O **Initial prompt** é o prompt de sistema que define tom, papel e regras de decisão. Texto simples, sem sintaxe de template. Veja [Personalidade e o Prompt Inicial](#personality-prompt).

### Contexto

O fieldset de Contexto tem três checkboxes, uma área de texto de diretrizes e os campos de escopo:

- Incluir o comentário pai e as respostas anteriores na mesma thread.
- Incluir o fator de confiança do comentarista, idade da conta, histórico de bans e comentários recentes.
- Incluir título da página, subtítulo, descrição e meta tags.
- Um bloco de texto opcional de **Community guidelines** que é prepended a cada prompt.
- **Restrict to specific pages** - allowlist de padrões de URL (um por linha). Vazio significa todo o tenant.
- **Restrict to specific locales** - allowlist de locales via um seletor de lista dupla. Vazio significa todos os locales.

Mais contexto produz melhores decisões, mas aumenta o custo de tokens por execução. Veja [Opções de Contexto](#context-options), [Diretrizes da Comunidade](#community-guidelines) e [Escopo: Filtros de URL e Locale](#scope-url-locale).

### Gatilhos

Escolha pelo menos um evento da lista. Para gatilhos de vote-threshold e flag-threshold você também deve definir o threshold. O campo opcional **Delay before running** adia a execução após um gatilho disparar (útil para flag thresholds onde os votos ainda estão se estabilizando). Veja [Visão Geral de Eventos de Gatilho](#triggers-overview) e [Gatilhos Adiados](#trigger-deferred-delay).

### Chamadas de ferramenta permitidas

Marque **Allow any tool calls** para expor a paleta completa de ferramentas. Caso contrário, marque as ferramentas específicas que o agente pode usar - ferramentas não permitidas são removidas da paleta do modelo e recusadas no momento do dispatch. A subseção **Ban options** protege as variantes destrutivas de ban (delete-all-comments, ban-by-IP) atrás de opt-ins explícitos. Veja [Visão Geral de Chamadas de Ferramenta Permitidas](#tools-overview) e [Ferramenta: ban_user](#tool-ban-user).

### Aprovações

Marque as ações que devem ser aprovadas por um humano antes de o agente executá-las. As aprovações se aplicam apenas às ferramentas que o agente tem permissão de invocar; ferramentas não permitidas são recusadas imediatamente. Na região da UE, o **ban_user** fica bloqueado em ativado pelo Artigo 17 do Digital Services Act. Veja [Fluxo de Aprovação](#approval-workflow) e [Conformidade com o Artigo 17 do DSA da UE](#eu-dsa-compliance).

### Notificações de aprovação

Se as aprovações estiverem ativadas, escolha quem recebe e-mail:

- **Todos os admins e moderadores** - proprietários da conta, super admins e admins moderadores de comentários.
- **Usuários específicos** - selecionados manualmente em um seletor de lista dupla.

A frequência de entrega individual de cada revisor (imediata, digesto horário, digesto diário) é definida no próprio perfil dele. Veja [Notificações de Aprovação](#approval-notifications).

### Estatísticas

Somente leitura. Total de execuções, timestamp da última execução e o ID do comentário mais recente escrito pelo agente (se houver).

### Salvar

Clique em **Save agent**. A página redireciona de volta para a lista de agentes. Novos agentes são imediatamente elegíveis a receber gatilhos em dry-run.

### Edição posterior

Cada linha na página da lista de agentes expõe ações por agente: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** e **Delete**. Editar um agente não afeta retroativamente execuções já registradas - o histórico é preservado. Os snapshots de replay também congelam a configuração do agente no momento em que o replay foi iniciado, então os resultados de um replay salvo permanecem reproduzíveis mesmo depois de você editar o prompt.