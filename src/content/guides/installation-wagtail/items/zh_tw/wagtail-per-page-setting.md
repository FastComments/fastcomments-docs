若要讓編輯者選擇哪些頁面有留言，請在頁面模型中新增一個布林欄位，並在頁面編輯器的 `Settings` 分頁中顯示它。此步驟為選用。

在模型中新增欄位與面板：

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # 保留你現有的欄位與面板。

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

建立並套用遷移。將 `blog` 替換為你的應用程式名稱：

[inline-code-attrs-start title = '建立並套用遷移'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

在頁面範本中，於引入留言範本之前先檢查該欄位：

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

使用 `default=True` 時，現有頁面在遷移後會顯示留言。使用 `default=False` 則留言會保持關閉，直到編輯者將其開啟。

若要更改此設定，請在 Wagtail 管理介面中開啟該頁面，選擇 `Settings` 分頁，更改 `Show comments`，然後發布頁面。關閉此設定會隱藏小工具，但不會刪除該頁面的留言。當設定重新開啟時，留言會再次顯示。

請為每個需要此設定的頁面類型新增欄位、面板與範本檢查。