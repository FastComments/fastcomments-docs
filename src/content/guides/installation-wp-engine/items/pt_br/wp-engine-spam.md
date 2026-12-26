Depois que a configuração do FastComments é concluída, os comentários não são mais enviados ao WordPress. O widget envia cada comentário do navegador do visitante para o FastComments, onde ele é verificado contra spam antes de ser exibido.

#### Endpoints Nativos de Comentários do WordPress

O plugin bloqueia as duas formas nativas de enviar um comentário ao WordPress. Requisições para `wp-comments-post.php` e a criação de comentários através da API REST do WordPress são rejeitadas com uma resposta `403`. Bots que publicam diretamente nesses endpoints não adicionam mais linhas à tabela `wp_comments`.

Plugins de spam que filtram o formulário nativo de comentários do WordPress, como o Akismet, não verificam comentários publicados através do FastComments. A filtragem de spam é feita pelo FastComments.

#### Comentários Importados do WordPress

A importação durante a configuração mantém o status que cada comentário tinha no WordPress:

- Comentários marcados como spam no WordPress são importados como spam e permanecem ocultos.
- Comentários pendentes de moderação são importados como não aprovados e permanecem ocultos.
- Comentários na lixeira não são importados.

#### Detecção de Spam

A detecção de spam é habilitada por padrão e é executada quando um comentário é publicado. Um comentário detectado como spam fica oculto até que um moderador o marque como `Not Spam`. Comentários de administradores e moderadores não são verificados.

O detector aprende com a moderação. Marcar um comentário como `Spam`, ou marcar um comentário detectado como `Not Spam`, o treina. A configuração `Spam Filter` seleciona qual detector é usado:

- `Naïve Bayes (Shared)`: um classificador treinado por todas as contas do FastComments.
- `Naïve Bayes (Isolated)`: um classificador treinado apenas pelas ações de moderação da sua conta.
- `LLM`: um modelo de linguagem de grande escala. Esta opção está disponível no Flex, onde é cobrada pelos tokens utilizados, e no Unlimited, onde está incluída.

O FastComments também mantém um fator de confiança para cada comentarista no site, baseado em fatores como há quanto tempo ele comenta, quantos comentários ele tem e se seus comentários foram fixados. O filtro de spam é menos rigoroso para comentaristas com um fator de confiança alto.

Os detectores e o fator de confiança são descritos em [Spam Detection](/guide-moderation.html#spam-detection).

#### Configurações para Alto Volume de Spam

As seguintes configurações estão na página [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` rejeita um comentário que parece ser spam e pede ao comentarista para alterá-lo. O comentário não é salvo e não entra na fila de moderação.
- `How to Handle Repeat Comments` permite comentários repetidos, bloqueia-os ou marca-os como spam e os mantém para moderação.
- `Only Auto Approve Verified Comments` oculta comentários de comentaristas que não verificaram seu endereço de e-mail até que um moderador os aprove.
- `Automatically Remove Unverified Comments` exclui comentários que permanecem não verificados após um período que você escolhe. Comentários não verificados que um moderador aprovou são mantidos.
- `Automatically Send Profane Comments to Spam` oculta comentários que correspondem à lista de palavras proibidas e os marca como spam, em vez de mascarar as palavras correspondentes.

#### Spam e o Cache de Página

Os comentários são carregados pelo widget no navegador e não fazem parte do HTML que o WP Engine armazena em cache. Um comentário marcado como spam ou removido desaparece da página sem a necessidade de limpar o cache.