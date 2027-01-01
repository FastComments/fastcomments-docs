建立一個只包含小工具程式碼的模板，讓多種頁面類型都能使用它。在使用 `wagtail start mysite` 建立的專案中，專案層級的模板位於 `mysite/templates/`。建立 `mysite/templates/includes/fastcomments.html`，內容如下：

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

將 `demo` 替換為您的租戶 ID，可在 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code) 找到。

如果您的 FastComments 帳戶位於 EU 區域，請從 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 載入腳本，並在設定物件中加入 `region: 'eu'`。

#### 模板中的值

- `page.pk` 是頁面的 ID。它被用作 [urlId](/guide-customizations-and-configuration.html#url-id)，用於識別留言串。當頁面的 slug 變更時，留言串仍會與該頁面保持關聯。
- `fullpageurl` 會輸出頁面的絕對 URL。FastComments 在通知郵件和管理連結中使用它。
- `page.title` 會與留言串一起儲存，供管理工具使用。

`stringformat:"s"` 過濾器會輸出未經數字格式化的 ID。若啟用了 Django 的 `USE_THOUSAND_SEPARATOR` 設定，`{{ page.pk }}` 可能會渲染為 `1,234`，這會改變留言串的識別。`escapejs` 過濾器會跳脫引號和其他字元，使標題或 URL 不會破壞 JavaScript 字串。

#### 網站主機名稱

Wagtail 會根據網站記錄的 `Hostname` 和 `Port` 建構絕對 URL，這些可在 Wagtail 管理介面的 `Settings` → `Sites` 下編輯。新的 Wagtail 專案有一個主機名稱為 `localhost` 的網站記錄。請將主機名稱設為您的網域，如果網站使用 HTTPS，則將連接埠設為 `443`。若使用其他連接埠，Wagtail 會產生以 `http://` 開頭的 URL。

對於不屬於任何網站記錄的頁面，Wagtail 不會回傳 URL。在這種情況下，模板會省略 `url`。

#### 預覽

當編輯者預覽頁面時，Wagtail 會將 `request.is_preview` 設為 true，因此模板在預覽時不會輸出小工具。尚未儲存的新頁面還沒有 ID，因此其預覽沒有可載入的留言串。請使用已發布的頁面來檢查小工具。