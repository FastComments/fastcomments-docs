留言範本會為每個頁面輸出不同的 `urlId`。如果它被包含在快取的範本片段中，快取鍵必須能識別該頁面。否則，為某個頁面快取的片段也會在其他頁面上輸出，導致那些頁面顯示第一個頁面的留言。

Wagtail 的 `{% wagtailpagecache %}` 標籤會將頁面與網站包含在快取鍵中：

[inline-code-attrs-start title = '包含留言的快取片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

使用 `{% wagtailcache %}` 時，請將頁面 ID 作為額外參數傳入，例如 `{% wagtailcache 500 comments page.pk %}`。

兩個 Wagtail 標籤在預覽時都會跳過快取。Django 自身的 `{% cache %}` 標籤則不會，因此預覽可能會儲存一個不含小工具的片段，而該片段隨後會在已發布的頁面上輸出。對於包含留言範本的片段，請使用其中一個 Wagtail 標籤，或將 `{% include %}` 那一行放在快取片段之外。

留言是由瀏覽器從 FastComments 載入的，因此快取的頁面與片段無需清除即可顯示新留言。