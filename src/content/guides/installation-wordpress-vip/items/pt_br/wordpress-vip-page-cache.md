O cache de páginas do WordPress VIP armazena respostas `200` por 30 minutos por padrão ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). O widget do FastComments é renderizado no navegador do visitante: o HTML em cache contém um elemento `<div id="fastcomments-widget">` e um script que carrega de `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` para contas da UE). Para visitantes que não estão logados no WordPress, a configuração do widget na página identifica apenas o post, então a mesma página em cache pode ser servida a todos eles. Novos comentários aparecem sem a necessidade de limpar o cache.

#### Usuários Logados e SSO

Quando a opção SSO do plugin está habilitada, cada página inclui um payload SSO para o usuário do WordPress que está logado. Requisições de usuários do WordPress logados contornam o cache de páginas, então uma página que contém o payload SSO de um usuário não é servida a outro visitante.

A mesma regra se aplica à página de configuração do plugin e às suas requisições da REST API, que são enviadas com o cookie de login do administrador.

#### Limpando o Cache Após a Configuração

Páginas em cache antes da conclusão da configuração do FastComments contêm a seção de comentários anterior do tema até que sua entrada de cache expire. Para atualizar páginas específicas imediatamente, use uma das [ferramentas de limpeza do cache de páginas](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Barra de ferramentas do admin do WordPress: abra o post enquanto estiver logado e clique em `Purge Page Cache`.
- Admin do WordPress: vá para `VIP > Purge Cache`, selecione `Purge a specific URL` e insira a URL completa.
- Dashboard VIP: selecione o ambiente, vá para `Performance > Cache`, insira até 4.000 URLs, uma por linha, e selecione `Purge`.
- VIP-CLI: passe as URLs para `cache purge-url`:

[inline-code-attrs-start title = 'Limpar Posts com VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` também tem uma opção para limpar o cache do site inteiro. O WordPress VIP alerta que uma limpeza completa pode causar instabilidade temporária e problemas de desempenho. As páginas em cache são atualizadas em até 30 minutos sem isso.