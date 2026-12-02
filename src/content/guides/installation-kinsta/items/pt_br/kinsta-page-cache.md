A Kinsta faz cache de páginas completas no nível do servidor e, quando o Edge Caching está habilitado, na rede da Cloudflare. O FastComments funciona com ambos os caches sem exclusões ou regras de cache.

#### Visitantes Anônimos

O plugin gera um elemento `<div id="fastcomments-widget">` e um script que carrega de `cdn.fastcomments.com` e chama `FastCommentsUI`. Os comentários são carregados no navegador do visitante, não renderizados no HTML. Para visitantes que não estão logados no WordPress, a configuração do widget na página identifica apenas o post, então a mesma página em cache pode ser servida a todos eles. Novos comentários aparecem sem a necessidade de limpar o cache.

#### Usuários Logados e SSO

Quando o SSO está habilitado no plugin, o HTML da página contém o payload SSO do usuário WordPress logado. A Kinsta não serve páginas em cache para usuários logados:

- O cache de servidor da Kinsta detecta os cookies de login do WordPress e ignora o cache para essas requisições ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- O Edge Caching ignora o cache sempre que um usuário está logado ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Portanto, o payload SSO de um usuário nunca é armazenado em uma página em cache nem servido a outro visitante. A configuração do SSO é descrita no [guia do WordPress](/guide-installation-wordpress.html).

#### Limpando o Cache

Limpe o cache após instalar, configurar ou remover o plugin, para que as páginas em cache reflitam a mudança. As páginas em cache expiram após 24 horas por padrão.

- No MyKinsta, vá para `Sites > sitename > Caching > Server Caching` e clique em `Clear cache`. Se o Edge Caching estiver habilitado, limpe-o também em `Caching > Edge Caching`, o que limpa apenas o cache de borda.
- No painel do WordPress, clique em `Clear Caches` na barra de ferramentas administrativa, ou use a página `Kinsta Cache` na navegação à esquerda. Ambos são fornecidos pelo plugin MU da Kinsta, que a Kinsta instala em seus sites.
- Com WP-CLI via SSH, execute `wp kinsta cache purge --all`.

Personalizações do widget feitas no painel do FastComments não exigem a limpeza do cache, pois o widget as carrega no navegador.