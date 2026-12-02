A Global CDN da Pantheon armazena em cache páginas completas. O FastComments funciona com ela sem regras ou exclusões de cache, tanto no WordPress quanto no Drupal.

#### Visitantes Anônimos

O plugin do WordPress e o módulo do Drupal geram um elemento container e um script que carrega de `cdn.fastcomments.com` e chama `FastCommentsUI`. Os comentários são carregados no navegador do visitante, não renderizados no HTML. A configuração do widget na página é a mesma para todos os visitantes anônimos de uma página, então as páginas em cache estão corretas para todos os visitantes anônimos, e novos comentários aparecem sem a necessidade de limpar o cache.

O módulo do Drupal também adiciona o contexto de cache `user` e a tag de cache `config:fastcomments.settings` à sua saída, para que o próprio cache de renderização do Drupal varie o widget por usuário e o invalide quando as configurações do módulo forem salvas.

#### Usuários Autenticados e SSO

Com o SSO habilitado, o HTML da página contém o payload SSO do usuário autenticado. A Global CDN não armazena em cache requisições que carregam um cookie de sessão. A lista de padrões de cookies que invalidam o cache da Pantheon inclui ([Documentação da Pantheon: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, que corresponde aos cookies de sessão `SESS` e `SSESS` do Drupal.
- `wordpress[A-Za-z0-9_]*`, que corresponde ao cookie `wordpress_logged_in_` do WordPress.

Requisições de usuários autenticados ignoram o cache, então um payload SSO nunca é armazenado em uma página em cache nem servido a outro visitante. A lista de cookies é definida pela Pantheon para toda a plataforma e não pode ser alterada por site.

#### Limpando o Cache

Limpe o cache de um ambiente após habilitar, configurar ou remover o FastComments nele:

- No Painel do Site, abra o ambiente e clique em `Clear Caches`. Isso limpa os caches do ambiente e a Global CDN.
- Com o Terminus:

[inline-code-attrs-start title = 'Limpar o Cache do Ambiente Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Ao fazer deploy para o Live pelo painel, a opção `Clear Caches` limpa o cache como parte do deploy. Personalizações do widget feitas no painel do FastComments não exigem limpeza de cache, pois o widget as carrega no navegador.