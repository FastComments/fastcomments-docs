Por padrão, o FastComments vem com detecção de spam treinável.

Conforme você modera comentários e os marca como **Spam**, ou marca comentários encontrados automaticamente como **Spam** como **Not Spam**, o sistema de detecção de spam aprenderá com essas ações para determinar com mais precisão o que você deseja que seja spam.

Comentários marcados como **Spam** não serão aprovados automaticamente, então não aparecerão até serem explicitamente marcados como **Not Spam**.

A Detecção de Spam pode ser desativada na página de Configurações de Moderação de Comentários.

### Diferentes Detectores de Spam

O FastComments suporta três formas de detectar spam:

1. Um classificador tradicional Naïve-Bayes que é treinado continuamente, compartilhado entre todos os tenants do FastComments.com.
2. Um classificador tradicional Naïve-Bayes que é treinado continuamente e **isolado** para o seu tenant.
3. Usando um LLM (modelo de linguagem de grande escala).

Todos têm acesso aos classificadores Naïve-Bayes compartilhados e isolados.

A opção de LLM pode ser selecionada na página de Configurações de Moderação de Comentários se você estiver no plano Flex, que cobra com base nos tokens utilizados, ou no Unlimited, que a inclui.

### Fator de Confiança

O FastComments ajusta o filtro de spam para um usuário com base em quanto ele é confiável para o site em questão.

Por exemplo, se administradores fixaram muitos dos comentários dele, provavelmente ele é um usuário muito confiável. Ou, se ele é membro do site há muito tempo e tem muitos comentários, seu fator de confiança também pode ser alto.

### SSO

Comentários postados por usuários SSO podem ser considerados spam e serão verificados como tal. A exceção é se o usuário SSO tiver o mesmo e-mail que um usuário do tenant que possui uma ou mais das seguintes permissões:

- Account Owner
- Super Admin
- Comment Moderator Admin

Usuários SSO com essas permissões não terão seus comentários verificados quanto a spam.

### Mensagens Repetidas

O FastComments detectará e impedirá mensagens repetidas. Ele também detectará mensagens repetidas muito semelhantes para ajudar a prevenir spam. Isso não pode ser desativado, pois evita que nossa plataforma seja usada para abusos. Se você tiver um fator de confiança alto, isso é levado em consideração ao realizar a prevenção de mensagens repetidas.