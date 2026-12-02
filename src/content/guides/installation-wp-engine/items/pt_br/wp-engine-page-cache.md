O WP Engine armazena páginas em cache por 600 segundos (10 minutos) por padrão ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). O widget do FastComments é renderizado no navegador do visitante: o HTML em cache contém um elemento `<div id="fastcomments-widget">` e um script que carrega de `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` para contas da UE). Para visitantes que não estão autenticados no WordPress, a configuração do widget na página identifica apenas o post, então a mesma página em cache pode ser servida a todos eles. Novos comentários aparecem sem a necessidade de limpar o cache.

#### Limpando o Cache Após a Ativação

Páginas armazenadas em cache antes da ativação do plugin ainda contêm a seção de comentários anterior do tema até que sua entrada de cache expire. Para atualizá-las imediatamente, limpe o cache uma vez após a conclusão da configuração do FastComments, usando qualquer um dos métodos de [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- Admin do WordPress: clique na aba `WP Engine` no menu principal, selecione `Caching` e clique em `Clear All Caches`.
- User Portal: na página `Sites`, clique no nome do ambiente, selecione `Cache` no menu à esquerda (em `Manage`) e escolha `Clear all caches`.

`Clear All Caches` também limpa o Edge Full Page Cache quando ele está ativado.

#### Usuários Autenticados e SSO

Quando a opção SSO do plugin está ativada, cada página inclui um payload SSO para o usuário do WordPress que está autenticado. As exclusões de cache padrão do WP Engine incluem qualquer requisição com um cookie cujo nome contenha `wordpress_` e tenha um valor definido, o que cobre o cookie `wordpress_logged_in_`, e o WP Engine afirma que [sessões de usuários autenticados contornam o cache de página](https://wpengine.com/support/cookies-and-php-sessions/). Portanto, uma página que contém o payload SSO de um usuário não é servida a outro visitante.

A mesma exclusão se aplica às requisições da REST API do plugin feitas a partir da página de configuração, que são enviadas com o cookie de login do administrador.

#### Edge Full Page Cache e a CDN

O Edge Full Page Cache (EFPC) armazena o HTML das páginas na rede do WP Engine para domínios no Global Edge Security ou na Advanced Network. A documentação do WP Engine afirma que o EFPC não respeita exclusões de cookies personalizadas, e que páginas que geram conteúdo personalizado em PHP, como páginas de plugins de membership e LMS, podem não funcionar corretamente com ele. Se o EFPC estiver ativado para o domínio e o SSO do FastComments estiver ligado, verifique se as páginas de usuários autenticados não estão sendo compartilhadas: faça login no WordPress e abra um post, depois abra o mesmo post em uma janela privada do navegador. O widget na janela privada não deve mostrar você como autenticado.

A CDN do WP Engine serve os ativos estáticos do site. O script do FastComments e as requisições de API do widget vão para os servidores do FastComments, não para o domínio do site, então a CDN do WP Engine não os armazena em cache.