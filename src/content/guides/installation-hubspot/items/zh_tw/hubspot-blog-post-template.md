帶有程式碼標記的部落格文章範本（即標註了 `templateType: blog_post` 的範本檔案）可以使用 HubL 來渲染小工具。此方法會將 `urlId` 設定為文章 ID，即使文章的 URL slug 變更，該 ID 也保持不變。

在設計管理工具中建立與編輯範本需要 HubSpot 的 Design tools 權限。

1. 在您的 HubSpot 帳戶中，前往 `Content` > `Design Manager`。如果您的帳戶顯示 `More` 選單，請前往 `More` > `Content` > `Design Manager`。
2. 在搜尋器中，點擊您的部落格所使用的部落格文章範本。該範本會顯示在程式碼編輯器中。
3. 找到輸出 HubSpot 留言模組的區塊。在 HubSpot 的 boilerplate 主題中，它看起來像這樣：

[inline-code-attrs-start title = '部落格文章範本中的 HubSpot 留言模組'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. 將該區塊替換為下方的程式碼片段。如果範本中沒有留言區塊，請在輸出 `content.post_body` 的元素之後新增該程式碼片段。

[inline-code-attrs-start title = 'HubSpot 部落格文章範本程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. 使用 `Preview` 下拉選單檢查範本，然後點擊 `Publish changes`。

將 `demo` 替換為您的租戶 ID，該 ID 顯示在 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code)。

該程式碼片段使用了以下 HubL 變數：

- `content.id`：部落格文章的唯一 ID。它被用作 [urlId](/guide-customizations-and-configuration.html#url-id)，因此每篇文章都有自己獨立的留言串。
- `content.absolute_url`：文章的完整 URL。FastComments 使用它從通知電子郵件和審核頁面連結到該文章。
- `content.name`：文章標題，會與留言串一起儲存，以供審核工具使用。

`escape_js` 過濾器會對值進行跳脫處理，這樣標題或 URL 中的引號就不會破壞 JavaScript 字串。

如果部落格文章範本所屬的主題無法直接編輯，例如從 HubSpot 市集安裝的主題，HubSpot 的[子主題文件](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes)說明如何建立子主題並覆寫父主題的範本。帳戶可以擁有的子主題數量取決於其 HubSpot 訂閱方案。