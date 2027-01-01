За да позволите на редакторите да избират кои страници да имат коментари, добавете булево поле към модела на страницата и го покажете в таба `Settings` на редактора на страници. Тази стъпка е по избор.

Добавете полето и панела към модела:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Запазете съществуващите си полета и панели.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Създайте и приложете миграцията. Заменете `blog` с името на вашето приложение:

[inline-code-attrs-start title = 'Създаване и прилагане на миграцията'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

В шаблона на страницата проверете полето, преди да включите шаблона за коментари:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

С `default=True` съществуващите страници ще показват коментари след миграцията. Използвайте `default=False`, за да имате коментарите изключени, докато редактор не ги включи.

За да промените настройката, отворете страницата в Wagtail администрацията, изберете таба `Settings`, променете `Show comments` и публикувайте страницата. Изключването на настройката скрива уиджета и не изтрива коментарите на страницата. Те се показват отново, когато настройката бъде включена обратно.

Добавете полето, панела и проверката в шаблона към всеки тип страница, който се нуждае от тази настройка.