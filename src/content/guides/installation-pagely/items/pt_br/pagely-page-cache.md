PressCACHE é o cache de páginas baseado em NGINX da Pagely. O widget do FastComments é renderizado no navegador do visitante: o HTML em cache contém um elemento `<div id="fastcomments-widget">` e um script que carrega de `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` para contas da UE). Para visitantes que não estão logados no WordPress, a configuração do widget na página identifica apenas o post, então a mesma página em cache pode ser servida a todos eles. Novos comentários aparecem sem necessidade de limpar o cache.

#### Limpando o Cache Após a Ativação

Páginas em cache antes da ativação do plugin ainda contêm a seção de comentários anterior do tema. O PressCACHE [limpa as páginas relevantes automaticamente](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) quando um post é modificado ou publicado, mas ativar um plugin não modifica nenhum post. Limpe todas as páginas em cache uma vez após a conclusão da configuração do FastComments, usando um dos métodos nas [instruções de limpeza](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) da Pagely:

- Admin do WordPress: clique em `Pagely`, depois em `App Dashboard`, e pressione `Purge All Caches + CDN`.
- Painel de controle Atomic: clique em `Apps` no menu à esquerda, selecione o app, clique no ícone de CDN abaixo do nome do app, e clique em `Purge Cache`. A data de `Last Purged` é atualizada para o horário atual.
- WP-CLI via SSH, a partir do diretório inicial do site ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Limpar o cache de páginas e CDN da Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Usuários Logados e SSO

Quando a opção SSO do plugin está habilitada, cada página inclui um payload SSO para o usuário do WordPress que está logado. O PressCACHE não serve páginas em cache para visitantes que estão logados no WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), então uma página que contém o payload SSO de um usuário não é servida a outro visitante.

A Pagely pode configurar [chaves de cache personalizadas](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), incluindo uma chave que serve páginas em cache para usuários logados. Não use uma regra que faz cache de páginas para usuários logados enquanto o SSO do FastComments estiver habilitado.

#### PressCDN

O [PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) entrega os ativos estáticos do site, como CSS, JavaScript, imagens e fontes. O script do FastComments e as requisições de API do widget vão para os servidores do FastComments, não para o domínio do site, então o PressCDN não faz cache deles.