編集者がどのページにコメントを表示するかを選択できるようにするには、ページモデルにブール値フィールドを追加し、ページエディターの `Settings` タブにそれを表示します。この手順は任意です。

モデルにフィールドとパネルを追加します:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # 既存のフィールドとパネルはそのまま維持してください。

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

マイグレーションを作成して適用します。`blog` はお使いのアプリ名に置き換えてください:

[inline-code-attrs-start title = 'マイグレーションの作成と適用'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

ページテンプレートでは、コメントテンプレートを含める前にフィールドをチェックします:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

`default=True` にすると、マイグレーション後、既存のページにはコメントが表示されます。`default=False` にすると、編集者が有効にするまでコメントはオフになります。

設定を変更するには、Wagtail 管理画面でページを開き、`Settings` タブを選択して、`Show comments` を変更し、ページを公開します。設定をオフにするとウィジェットが非表示になりますが、ページのコメントは削除されません。設定を再度オンにすると、コメントは再び表示されます。

この設定が必要な各ページタイプに、フィールド、パネル、テンプレートのチェックを追加してください。