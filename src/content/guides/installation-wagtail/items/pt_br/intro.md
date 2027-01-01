Este guia adiciona o widget de comentários ao vivo do FastComments a um site Wagtail. O código do widget é colocado em um template Django que os templates de página incluem, para que cada página Wagtail tenha seu próprio tópico de comentários.

O recurso de comentários incluído no Wagtail é para editores que trabalham no admin e não adiciona comentários ao site público. Veja [Wagtail Admin Comments](#wagtail-admin-comments).

A instalação requer acesso aos templates do projeto. A configuração opcional por página também requer uma alteração no modelo de página e uma migração de banco de dados.

Este guia requer uma conta FastComments. [Você pode criar uma conta aqui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)