Material for MkDocs 在頁面內容的結尾包含模板 `partials/comments.html`。主題本身的這個檔案版本是空的。

將以下程式碼複製到 `overrides/partials/comments.html`：

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

此模板會輸出一個標題（由主題翻譯為網站語言）以及一個空的容器。容器的 `data-page` 屬性保存了目前頁面的值：

- `urlId` 識別頁面的留言串。它是頁面在網站內的路徑，例如 `/guide/install/`，首頁則為 `/`。頁面可以透過 `comments_id` 設定不同的值，如 [移動或重新命名頁面](#mkdocs-moving-pages) 中所述。
- `url` 是頁面的完整 URL，由 `site_url` 產生。
- `pageTitle` 是在審核工具中顯示的頁面標題。

`tojson` 過濾器會跳脫這些值，因此標題中的引號不會破壞標記。請保留 `data-page` 值周圍的單引號，因為 JSON 中包含雙引號。

`page.url` 不包含 `site_url` 中設定的路徑。如果您使用同一個 FastComments 帳號發佈多份文件副本，例如每個版本一個資料夾，則具有相同路徑的頁面會共用同一個留言串。若要將它們分開，請在值前面加上前綴，例如 `"/v2/" ~ page.url`。