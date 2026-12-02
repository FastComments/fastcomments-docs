#### Domínios Kinsta

O FastComments só é carregado em domínios listados na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Adicione cada domínio a partir do qual o site é servido:

- O domínio personalizado do site, por exemplo `example.com`.
- O domínio temporário, `sitename.kinsta.cloud`, se visitantes ou testadores o utilizarem. Ele está listado no MyKinsta na página `Domains` do site.
- Domínios de ambientes de staging, se você testar o FastComments em staging. Ambientes de staging padrão usam `stg-sitename-environmentname.kinsta.cloud` e ambientes de staging premium usam `env-sitename-environmentname.kinsta.cloud`. Ambientes de staging mais antigos podem usar `staging-sitename.kinsta.cloud`.

#### Ambientes de Staging

Um ambiente de staging da Kinsta é uma cópia do site em produção. O cache de página completa da Kinsta é desativado em staging por padrão, e os cron jobs do servidor do ambiente de produção não estão ativos em staging ([Documentação da Kinsta: Ambientes de Staging](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Quando um ambiente de staging é criado a partir de um site em produção que já utiliza o FastComments, o banco de dados copiado inclui as configurações do plugin e o token que o conecta à sua conta FastComments.

O plugin identifica o tópico de comentários de um post pelo ID do post, não pelo domínio. Um post em uma cópia de staging do site exibe o mesmo tópico de comentários que o post em produção, e comentários publicados em staging aparecem em produção. Exclua os comentários de teste no painel de moderação do FastComments.

O token copiado permite que o site de staging execute sua própria sincronização de comentários com a mesma conta. Desative o plugin em staging quando não estiver sendo testado. Desativá-lo remove o token do banco de dados de staging e interrompe a sincronização lá. Isso não altera o site em produção.

#### Enviando o Staging para Produção

A Kinsta pode enviar arquivos, o banco de dados, ou ambos, do staging para a produção. Enviar o banco de dados substitui o banco de dados de produção, e comentários e outras alterações feitas no site em produção desde a criação do ambiente de staging são perdidos.

Para mover o plugin FastComments do staging para a produção, envie apenas `Files`, depois ative o plugin e execute a configuração do FastComments no site em produção. Executar a configuração em produção faz o upload dos comentários atuais do site em produção.