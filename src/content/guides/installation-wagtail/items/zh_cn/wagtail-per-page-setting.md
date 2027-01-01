要让编辑选择哪些页面有评论，请在页面模型中添加一个布尔字段，并在页面编辑器的 `Settings` 标签页中显示它。此步骤是可选的。

将该字段和面板添加到模型中：

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # 保留你现有的字段和面板。

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

创建并应用迁移。将 `blog` 替换为你的应用名称：

[inline-code-attrs-start title = '创建并应用迁移'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

在页面模板中，在包含评论模板之前先检查该字段：

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

由于设置了 `default=True`，迁移后现有页面会显示评论。使用 `default=False` 可以让评论默认关闭，直到编辑者将其开启。

要更改此设置，请在 Wagtail 管理后台打开该页面，选择 `Settings` 标签页，更改 `Show comments`，然后发布页面。关闭该设置会隐藏评论组件，但不会删除页面的评论。当设置重新开启时，评论会再次显示。

为每个需要此设置的页面类型添加该字段、面板和模板检查。