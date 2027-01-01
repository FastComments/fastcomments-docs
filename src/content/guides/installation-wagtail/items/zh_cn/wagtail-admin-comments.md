Wagtail 在页面编辑器中包含评论功能。编辑人员使用它在管理后台中对页面的字段留言并互相回复。这些评论不会显示给网站访客，并且与 FastComments 无关。两者可以在同一个网站上同时使用。

管理员评论默认启用。它们由一个 Django 设置控制：

[inline-code-attrs-start title = '关闭 Wagtail 管理员评论'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

此设置对 FastComments 组件没有影响。FastComments 评论是在您的 [FastComments 账户](https://fastcomments.com/auth/my-account) 中审核的，而不是在 Wagtail 管理后台中。