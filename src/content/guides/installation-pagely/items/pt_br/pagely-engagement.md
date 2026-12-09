O widget envia suas requisições para os servidores do FastComments, portanto a atividade de comentários não aparece nas estatísticas de tráfego ou nos logs de acesso do site Pagely. Ela é reportada na sua conta do FastComments.

#### Medindo a Atividade de Comentários

A [página de Analytics](https://fastcomments.com/auth/my-account/analytics) reporta o seguinte para a conta:

- `Users Online`: o número de visitantes visualizando atualmente páginas que contêm o widget. Este valor é ao vivo.
- `Top Pages`: as páginas com mais comentários. `Sort by users online` ordena a lista por visitantes atuais em vez disso.
- `Page Loads`: o número de vezes que uma página contendo o widget foi aberta, por dia.
- `Comments Left`: todos os comentários publicados, por dia, incluindo comentários não aprovados e spam.
- `Votes Left`: votos em comentários, por dia.
- `Accounts Created`: comentaristas que comentaram no site pela primeira vez, e novos usuários SSO, por dia.

As métricas diárias têm atraso de até um minuto. Veja [Site Analytics](/guide-analytics.html#analytics-site).

Comparar `Comments Left` com `Page Loads` fornece a proporção de visualizações de posts que resultam em um comentário.

O e-mail de resumo enviado a administradores e moderadores também inclui o número de novos comentários, comentários aprovados, comentários de spam e novos usuários no período.

#### Exibindo Atividade no Site

O plugin substitui a contagem de comentários do WordPress exibida ao lado de cada post nas listas de posts por uma contagem do FastComments. As contagens são carregadas com uma requisição por página após o carregamento da página, então uma página de arquivo em cache mostra contagens atuais.

Três widgets listam atividade de todo o site. Cada um está disponível como shortcode e como widget em `Appearance > Widgets`:

- `[fastcomments_recent_comments]` lista os comentários mais recentes. Veja [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` lista os posts com a atividade de comentários mais recente. Veja [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` lista os posts mais comentados. Veja [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Esses widgets carregam seu conteúdo no navegador, então exibem dados atuais em páginas servidas pelo cache de páginas do Pagely.

#### Trazendo Comentaristas de Volta

O FastComments notifica comentaristas por e-mail quando alguém responde ao comentário deles ou os menciona. Comentaristas também podem se inscrever em um post e receber novos comentários imediatamente, em um resumo por hora ou em um resumo diário. Comentaristas logados veem notificações sob o ícone de sino no widget. Veja [Notificações](/guide-notifications.html).

Os e-mails de notificação são enviados pelo FastComments e não usam a configuração de e-mail do site WordPress.

Novos comentários, votos e respostas aparecem ao vivo para visitantes que têm o post aberto, sem recarregar a página.

#### Reduzindo as Etapas para Comentar

Quando a opção SSO do plugin está ativada, visitantes logados no WordPress podem comentar com sua conta do WordPress e não criam uma conta separada. O SSO é ativado em `SSO Settings` na página do plugin FastComments. Veja [Sites Somente para Membros (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) e as notas sobre usuários logados na seção Page Cache deste guia.

#### Enquetes

Com `Enable Polls` ativado nas configurações de personalização do widget, um botão de enquete é adicionado à barra de ferramentas de comentários. Os resultados são atualizados ao vivo para todos que estão visualizando o post. Veja a [documentação de Enquetes](/guide-polls.html).