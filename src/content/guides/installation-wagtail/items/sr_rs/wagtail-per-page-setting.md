Да бисте уредницима омогућили да бирају које странице имају коментаре, додајте логичко поље моделу странице и прикажите га у картици `Settings` уредника странице. Овај корак је опцион.

Додајте поље и панел моделу:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Задржите постојећа поља и панеле.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Креирајте и примените миграцију. Замените `blog` називом ваше апликације:

[inline-code-attrs-start title = 'Креирање и примена миграције'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

У шаблону странице проверите поље пре укључивања шаблона коментара:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Са `default=True`, постојеће странице приказују коментаре након миграције. Користите `default=False` да коментари буду искључени док их уредник не укључи.

Да бисте променили подешавање, отворите страницу у Wagtail администрацији, изаберите картицу `Settings`, промените `Show comments` и објавите страницу. Искључивање подешавања сакрива виџет и не брише коментаре странице. Они се поново приказују када се подешавање поново укључи.

Додајте поље, панел и проверу у шаблону свакој врсти странице којој је потребно ово подешавање.