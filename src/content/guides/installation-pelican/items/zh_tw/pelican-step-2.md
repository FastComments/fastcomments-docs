將以下程式碼複製到 `theme_overrides/article.html`：

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

將 `demo` 替換為您的租戶 ID，該 ID 顯示在 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code)。

如果您的帳戶位於 EU 區域，請將腳本位址更改為 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`，並在設定物件中加入 `region: 'eu'`。

此範本的運作方式如下：

- `{% extends "!theme/article.html" %}` 繼承了目前主題的文章範本。`{{ super() }}` 輸出主題原本的文章內容，留言板小工具則放置在其後。
- `{% if %}` 條件會排除草稿以及[關閉留言功能](#pelican-disable-per-article)的文章。
- `urlId` 用於識別文章的留言串。它被設定為文章的 slug。請參閱 [Slugs 與翻譯](#pelican-slugs-and-translations)。
- `url` 是文章的完整網址，FastComments 會在通知電子郵件與審核頁面中使用它作為連結。僅當 `SITEURL` 是完整位址時才會包含此項。
- `tojson` 過濾器會將每個值輸出為帶引號且已跳脫的 JavaScript 字串，因此請勿在其周圍再加上引號。
- `body` class 會讓小工具在 `notmyidea` 主題中取得內容欄的寬度。

#### 結構不同的主題

此程式碼要求主題的 `article.html` 定義一個名為 `content` 的區塊，如同內建的 `notmyidea` 與 `simple` 主題那樣。如果小工具沒有出現，請開啟主題的 `article.html`，並使用包含文章內容的區塊名稱。

如果主題沒有自己的 `article.html`，Pelican 會使用 `simple` 主題中的那個。在這種情況下，請將第一行更改為 `{% extends "!simple/article.html" %}`。