Щоб дозволити редакторам обирати, на яких сторінках є коментарі, додайте булеве поле до моделі сторінки та покажіть його на вкладці `Settings` редактора сторінок. Цей крок необов'язковий.

Додайте поле та панель до моделі:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Збережіть ваші наявні поля та панелі.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Створіть і застосуйте міграцію. Замініть `blog` на назву вашого застосунку:

[inline-code-attrs-start title = 'Створення та застосування міграції'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

У шаблоні сторінки перевіряйте поле перед включенням шаблону коментарів:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Зі значенням `default=True` наявні сторінки показуватимуть коментарі після міграції. Використайте `default=False`, щоб коментарі були вимкнені, доки редактор їх не увімкне.

Щоб змінити налаштування, відкрийте сторінку в адмінці Wagtail, оберіть вкладку `Settings`, змініть `Show comments` і опублікуйте сторінку. Вимкнення налаштування приховує віджет і не видаляє коментарі сторінки. Вони знову з'являться, коли налаштування буде знову увімкнено.

Додайте поле, панель і перевірку в шаблоні до кожного типу сторінок, якому потрібне це налаштування.