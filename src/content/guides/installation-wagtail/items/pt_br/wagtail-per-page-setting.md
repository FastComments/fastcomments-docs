Para permitir que editores escolham quais páginas têm comentários, adicione um campo booleano ao modelo de página e exiba-o na aba `Settings` do editor de páginas. Esta etapa é opcional.

Adicione o campo e o painel ao modelo:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Mantenha seus campos e painéis existentes.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Crie e aplique a migração. Substitua `blog` pelo nome do seu app:

[inline-code-attrs-start title = 'Criar e Aplicar a Migração'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

No template da página, verifique o campo antes de incluir o template de comentários:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Com `default=True`, as páginas existentes exibem comentários após a migração. Use `default=False` para que os comentários fiquem desativados até que um editor os ative.

Para alterar a configuração, abra a página no admin do Wagtail, selecione a aba `Settings`, altere `Show comments` e publique a página. Desativar a configuração oculta o widget e não exclui os comentários da página. Eles são exibidos novamente quando a configuração for reativada.

Adicione o campo, o painel e a verificação no template a cada tipo de página que precisar da configuração.