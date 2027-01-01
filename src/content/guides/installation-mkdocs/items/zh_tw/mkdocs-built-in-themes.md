`mkdocs` 與 `readthedocs` 主題沒有留言的範本。此小工具是透過擴充 `main.html` 中的 `content` 區塊來加入的。

在專案的根目錄(即包含 `mkdocs.yml` 的資料夾)中,建立一個名為 `overrides` 的資料夾。將其設定為 `mkdocs.yml` 中主題的 `custom_dir`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

若使用 Read the Docs 主題,請使用 `name: readthedocs`。將 `site_url` 設定為網站發佈的位址,以便 FastComments 能收到每個頁面的完整 URL。

建立 `overrides/main.html`,內容如下:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

將 `demo` 替換為您的租戶 ID,該 ID 顯示於 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code)。

`{{ super() }}` 會輸出主題原本的頁面內容,小工具則放置在其後。`col-md-9 offset-md-3` 類別可讓小工具與 `mkdocs` 主題的內容欄位對齊。在 `readthedocs` 主題中則沒有作用。

如果 `overrides/main.html` 已存在,請將 `content` 區塊加入現有檔案中。

#### 選擇頁面

小工具會出現在 front matter 中設定了 `comments: true` 的頁面上:

[inline-code-attrs-start title = '頁面 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

若要在除了設定 `comments: false` 的頁面以外的所有頁面顯示留言,請修改 `main.html` 中的條件:

[inline-code-attrs-start title = '所有頁面的條件'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### 深色模式

小工具會在頁面載入時偵測頁面的深色背景。如果在 `mkdocs` 主題中啟用了 `user_color_mode_toggle`,且訪客變更了色彩模式,小工具會在下一次頁面載入時變更。若要立即變更,請依照 [切換深色模式](/guide-customizations-and-configuration.html#has-dark-background-toggle) 中的說明呼叫小工具的 `update` 函式。