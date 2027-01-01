Wagtail 使用以頁面模型命名的範本來呈現每種頁面類型。在名為 `blog` 的應用程式中，`BlogPage` 模型會使用 `blog/templates/blog/blog_page.html`，除非模型設定了不同的 `template`。

開啟應該有留言的頁面類型範本，並在留言應出現的位置引入留言範本：

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

此範本的其餘部分僅為範例。請保留您自己的標記，只新增 `{% include %}` 這一行。該行必須位於 `{% block %}` 內，因為 Django 不會輸出在繼承其他範本的範本中位於區塊之外的內容。

對每個應該有留言的頁面類型重複此步驟。每個頁面只需引入範本一次。

被引入的範本會從頁面範本中讀取 `page` 和 `request` 變數。Wagtail 會在每個頁面範本中提供 `page`。`request` 變數需要 `django.template.context_processors.request` 內容處理器，該處理器在使用 `wagtail start` 建立的專案中預設已啟用。

部署範本變更並開啟一個已發佈的頁面。留言小工具會出現在範本被引入的位置。