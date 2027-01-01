通过 Secure SSO，登录到您的 Django 网站的访客可以使用其网站账户发表评论。[FastComments Django 包](/guide-lib-django.html)在服务器端创建签名的 SSO 数据，并通过模板标签输出评论组件。

该包支持 Django 4.2、5.0、5.1 和 5.2，并要求 Python 3.10 或更高版本。Wagtail 8.1 支持 Django 5.2、6.0 和 6.1，因此在使用 Wagtail 8.1 时，该包适用于使用 Django 5.2 的项目。在其他 Django 版本上，请按照 [Secure SSO 文档](/guide-customizations-and-configuration.html#sso-secure)中的说明，在您自己的服务器代码中生成 SSO 数据。

#### 在评论模板中使用该包

按照[包文档](/guide-lib-django.html)中的说明安装该包，并将 `fastcomments_django` 添加到 `INSTALLED_APPS` 中。然后将配置添加到您的设置文件中：

[inline-code-attrs-start title = 'FastComments 设置'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` 是您的 [FastComments API 密钥](https://fastcomments.com/auth/my-account/api-secret)。不要在模板或 JavaScript 中输出它。

将 `includes/fastcomments.html` 的内容替换为模板标签：

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

评论组件的登录和登出链接使用名为 `login` 和 `logout` 的 Django URL 模式。如果您的项目使用其他 URL，请在 `SSO` 设置中设置 `LOGIN_URL` 和 `LOGOUT_URL`。

该标签从请求中读取已登录的用户。Wagtail 管理后台账户也是 Django 用户，因此登录到管理后台的编辑人员在公开网站上也会使用该账户发表评论。

默认情况下，该包使用 Django 用户的主键作为 FastComments 用户 ID。包文档介绍了如何将 ID、名称和头像映射到其他字段。请在上线之前确定 ID，因为之后更改它会导致用户与其现有评论分离。

此模板的输出包含已登录用户的数据。不要将其放置在缓存的模板片段中，也不要从用户之间共享的页面缓存中提供它。