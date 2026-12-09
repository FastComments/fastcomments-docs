Os comentários são moderados na página [Moderar Comentários](https://fastcomments.com/auth/my-account/moderate-comments) do FastComments em vez da tela `Comments` no admin do WordPress. A página do plugin FastComments no admin do WordPress contém um link para ela. A referência completa é o [guia de Moderação](/guide-moderation.html).

#### Escolhendo Quanto é Revisado

O número de comentários que precisam de revisão depende das configurações de aprovação na página [Configurações de Moderação de Comentários](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` exibe os comentários assim que são publicados, a menos que sejam detectados como spam. Com essa configuração desativada, todo comentário fica oculto até que um moderador o aprove.
- `Only Auto Approve For Approved Users` exige aprovação apenas do primeiro comentário de um comentarista. Depois que um de seus comentários for aprovado, os comentários seguintes são exibidos sem revisão.
- `Only Auto Approve Verified Comments` exige aprovação apenas para comentários de comentaristas que não verificaram seu endereço de e-mail.
- `Automatically Un-Approve Flagged Comments` oculta um comentário depois que ele é sinalizado pelo número de leitores que você definir, para que os leitores possam remover um comentário antes que um moderador o veja.

Essas configurações são descritas em [Como Funcionam as Aprovações](/guide-moderation.html#moderation-approvals) e [Sinalização](/guide-moderation.html#flagging).

#### Trabalhando na Fila

- As ações em massa aprovam, excluem, marcam como spam ou marcam como revisados todos os comentários selecionados. `Select All` pode ser estendido a todos os comentários que correspondem ao filtro atual, não apenas aos comentários da página atual. Veja [Ações em Massa](/guide-moderation.html#bulk-actions).
- Um comentarista pode ser banido a partir de qualquer um de seus comentários, por endereço de e-mail ou por endereço IP, seja permanentemente ou com um shadow ban. Veja [Banindo Usuários](/guide-moderation.html#banning-users).
- A página de moderação possui [atalhos de teclado](/guide-moderation.html#keyboard-shortcuts), [filtros](/guide-moderation.html#filters) e [busca](/guide-moderation.html#search).
- Palavrões são mascarados automaticamente usando uma lista negra de palavras que você pode editar. Veja [Mascarando Palavrões](/guide-moderation.html#profanity-mask).

As ações de moderação são aplicadas imediatamente aos visitantes que têm a página aberta. Não é necessário limpar o cache do Pagely, porque os comentários não fazem parte do HTML em cache.

#### Moderando por E-mail

Administradores e moderadores podem receber um e-mail resumo diário, semanal ou mensal. O resumo lista os três comentários mais recentes que precisam de revisão. Cada um tem links para aprová-lo, marcá-lo como spam ou abri-lo para uma resposta, sem precisar fazer login antes. A frequência é definida na página [Editar Notificações](https://fastcomments.com/auth/my-account/edit-notifications). Veja [Moderação Via E-mail](/guide-moderation.html#moderation-via-email).

Esses e-mails são enviados pelo FastComments e não usam a configuração de e-mail do site WordPress.

#### Moderando a Partir do Post

Um moderador conectado pode agir sobre um comentário a partir do tópico de comentários no próprio post: fixar, editar, excluir, excluir e banir o comentarista, aprovar ou ocultar, e marcar como spam ou não spam. `Close Thread` no menu no topo da área de comentários impede novos comentários naquele post. Veja [Ações de Moderação a Partir do Widget de Comentários](/guide-moderation.html#comment-actions-from-comment-widget).

Um post com `Allow comments` desativado no editor do WordPress exibe seus comentários existentes como somente leitura.

#### Compartilhando o Trabalho

- Moderadores são adicionados com um nome e um endereço de e-mail na página [Moderadores de Comentários](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Eles não precisam de uma conta WordPress no site Pagely. Veja [Adicionando Moderadores](/guide-moderation.html#moderators-adding).
- Quando a opção SSO do plugin está ativada, os usuários do WordPress fazem login no widget de comentários com sua conta do WordPress. Adicione seus administradores do WordPress em [Usuários e Administradores](https://fastcomments.com/auth/my-account/users) e seus moderadores em Moderadores de Comentários com os mesmos endereços de e-mail.
- A página de moderadores mostra, para cada moderador, o número de comentários aprovados, revisados, excluídos, editados e marcados como spam, e o número de usuários banidos. Veja [Estatísticas de Moderadores](/guide-moderation.html#moderator-stats).
- [Grupos de Moderação](/guide-moderation.html#moderation-groups) limitam quais comentários um moderador vê.

#### Moderação Automatizada e Gerenciada

[Agentes de IA](/guide-ai-agents.html) respondem a eventos como um novo comentário ou um limite de sinalizações e podem marcar spam, banir usuários e escrever respostas. Cada agente começa em modo dry run, no qual registra as ações que tomaria sem executá-las.

[Serviços de Moderação Humana](/guide-moderation.html#human-moderation-services) é a moderação da sua fila por moderadores do FastComments sob suas diretrizes.