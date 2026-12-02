開啟 entry 模板，並在留言應出現的位置（通常在 entry 內容之後）加入以下程式碼。

[inline-code-attrs-start title = 'Craft CMS Entry 模板程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

將 `demo` 替換為您的租戶 ID，可在 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code) 查看。

如果模板透過 `{% extends %}` 繼承了版面配置，請將程式碼放在輸出頁面內容的 `{% block %}` 內。Twig 不允許繼承其他模板的模板在 block 之外輸出內容。

此程式碼片段使用了以下 entry 屬性：

- `entry.id`：entry 的元素 ID。它被用作 [urlId](/guide-customizations-and-configuration.html#url-id)，因此即使 entry 的 slug 或該區塊的 `Entry URI Format` 變更，留言串仍會與該 entry 保持關聯。
- `entry.url`：entry 的完整網址。FastComments 會用它從通知郵件和審核頁面連結到該 entry。
- `entry.title`：entry 的標題，會與留言串一併儲存，供審核工具使用。

`e('js')` 過濾器會對值進行跳脫處理，避免標題或網址中的引號破壞 JavaScript 字串。

儲存模板並載入該區塊中的某個 entry，留言小工具就會出現在加入程式碼的位置。