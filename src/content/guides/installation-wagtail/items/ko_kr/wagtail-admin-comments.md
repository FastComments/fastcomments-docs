Wagtail은 페이지 편집기에 댓글 기능을 포함하고 있습니다. 편집자는 이 기능을 사용하여 페이지 필드에 메모를 남기고 관리자 화면에서 서로 답변할 수 있습니다. 이러한 댓글은 사이트 방문자에게 표시되지 않으며, FastComments와는 관련이 없습니다. 두 기능은 같은 사이트에서 함께 사용할 수 있습니다.

관리자 댓글은 기본적으로 활성화되어 있습니다. 이는 Django 설정으로 제어됩니다:

[inline-code-attrs-start title = 'Wagtail 관리자 댓글 끄기'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

이 설정은 FastComments 위젯에는 영향을 주지 않습니다. FastComments 댓글은 Wagtail 관리자가 아닌 [FastComments 계정](https://fastcomments.com/auth/my-account)에서 검토됩니다.