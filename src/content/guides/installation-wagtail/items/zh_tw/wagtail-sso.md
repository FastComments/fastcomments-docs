透過 Secure SSO，登入您 Django 網站的訪客可以使用其網站帳號發表評論。[FastComments Django 套件](/guide-lib-django.html)會在伺服器端建立已簽署的 SSO 資料，並透過模板標籤輸出小工具。

此套件支援 Django 4.2、5.0、5.1 與 5.2，並需要 Python 3.10 或更新版本。Wagtail 8.1 支援 Django 5.2、6.0 與 6.1，因此在使用 Wagtail 8.1 時，此套件適用於使用 Django 5.2 的專案。在其他 Django 版本上，請依照 [Secure SSO 文件](/guide-customizations-and-configuration.html#sso-secure)所述，在您自己的伺服器程式碼中產生 SSO 資料。

#### 在評論模板中使用此套件

依照[套件文件](/guide-lib-django.html)所述安裝套件，並將 `fastcomments_django` 加入 `INSTALLED_APPS`。然後將設定加入您的設定檔：

[inline-code-attrs-start title = 'FastComments 設定'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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

`API_KEY` 是您的 [FastComments API 密鑰](https://fastcomments.com/auth/my-account/api-secret)。請勿在模板或 JavaScript 中輸出它。

將 `includes/fastcomments.html` 的內容替換為模板標籤：

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

小工具的登入與登出連結使用名為 `login` 與 `logout` 的 Django URL 模式。如果您的專案使用其他 URL，請在 `SSO` 設定中設定 `LOGIN_URL` 與 `LOGOUT_URL`。

此標籤會從請求中讀取已登入的使用者。Wagtail 管理帳號即是 Django 使用者，因此登入管理介面的編輯者也會在公開網站上以該帳號發表評論。

預設情況下，此套件使用 Django 使用者的主鍵作為 FastComments 使用者 ID。套件文件說明如何將 ID、名稱與頭像對應到其他欄位。請在網站上線前選定 ID，因為日後更改它會使使用者與其現有的評論分離。

此模板的輸出包含已登入使用者的資料。請勿將其放置在快取的模板片段中，或從使用者之間共用的頁面快取中提供。