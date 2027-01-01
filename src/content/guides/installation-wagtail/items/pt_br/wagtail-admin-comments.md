O Wagtail inclui um recurso de comentários no editor de páginas. Os editores o utilizam para deixar notas nos campos de uma página e responder uns aos outros no admin. Esses comentários não são exibidos aos visitantes do site e não têm relação com o FastComments. Ambos podem ser usados no mesmo site.

Os comentários do admin são habilitados por padrão. Eles são controlados por uma configuração do Django:

[inline-code-attrs-start title = 'Desativar Comentários do Admin do Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Essa configuração não tem efeito sobre o widget do FastComments. Os comentários do FastComments são moderados na sua [conta FastComments](https://fastcomments.com/auth/my-account), não no admin do Wagtail.