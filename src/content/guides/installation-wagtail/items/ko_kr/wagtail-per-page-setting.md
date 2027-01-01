편집자가 어떤 페이지에 댓글이 표시될지 선택할 수 있도록 하려면, 페이지 모델에 boolean 필드를 추가하고 페이지 편집기의 `Settings` 탭에 이를 표시하세요. 이 단계는 선택 사항입니다.

모델에 필드와 패널을 추가합니다:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Keep your existing fields and panels.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

마이그레이션을 생성하고 적용합니다. `blog`를 여러분의 앱 이름으로 바꾸세요:

[inline-code-attrs-start title = '마이그레이션 생성 및 적용'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

페이지 템플릿에서 댓글 템플릿을 포함하기 전에 필드를 확인합니다:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

`default=True`로 설정하면 마이그레이션 후 기존 페이지에 댓글이 표시됩니다. 편집자가 켤 때까지 댓글을 비활성화하려면 `default=False`를 사용하세요.

설정을 변경하려면 Wagtail 관리자에서 페이지를 열고, `Settings` 탭을 선택한 후, `Show comments`를 변경하고 페이지를 게시하세요. 설정을 끄면 위젯이 숨겨지지만 페이지의 댓글은 삭제되지 않습니다. 설정을 다시 켜면 댓글이 다시 표시됩니다.

이 설정이 필요한 각 페이지 유형에 필드, 패널, 템플릿 확인을 추가하세요.