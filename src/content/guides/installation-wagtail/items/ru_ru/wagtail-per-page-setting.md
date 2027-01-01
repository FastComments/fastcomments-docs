Чтобы редакторы могли выбирать страницы с комментариями, добавьте логическое поле в модель страницы и покажите его на вкладке `Settings` редактора страниц. Этот шаг необязателен.

Добавьте поле и панель в модель:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Сохраните существующие поля и панели.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Создайте и примените миграцию. Замените `blog` на название вашего приложения:

[inline-code-attrs-start title = 'Создание и применение миграции'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

В шаблоне страницы проверяйте поле перед подключением шаблона комментариев:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

При `default=True` существующие страницы будут показывать комментарии после миграции. Используйте `default=False`, чтобы комментарии были выключены, пока редактор их не включит.

Чтобы изменить настройку, откройте страницу в админ-панели Wagtail, выберите вкладку `Settings`, измените `Show comments` и опубликуйте страницу. Отключение настройки скрывает виджет, но не удаляет комментарии страницы. Они снова отображаются, когда настройка включена обратно.

Добавьте поле, панель и проверку в шаблоне для каждого типа страниц, которому нужна эта настройка.