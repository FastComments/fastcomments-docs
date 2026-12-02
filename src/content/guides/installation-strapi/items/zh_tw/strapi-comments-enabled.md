內容類型上的布林值欄位可讓編輯者針對個別條目關閉留言功能。前端會讀取該欄位，並僅在留言功能啟用時渲染小工具。

#### 在 Content-Type Builder 中新增欄位

Content-Type Builder 僅在 Strapi 以開發模式執行時可用。

1. 開啟 Content-Type Builder 並選擇集合類型，例如 Article。
2. 點擊 Add another field 並選擇 Boolean。
3. 輸入 `commentsEnabled` 作為名稱。在進階設定中，將預設值設為 `true`。
4. 點擊 Finish，然後點擊 Save。

Content-Type Builder 會將該欄位寫入內容類型的 `schema.json` 檔案，例如 `src/api/article/content-types/article/schema.json`。該屬性也可以直接加入該檔案：

[inline-code-attrs-start title = 'schema.json 屬性'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### 在前端檢查該欄位

REST API 會將該欄位與條目的其他欄位一併回傳。在步驟 2 的 Next.js 頁面中，僅在該欄位不為 `false` 時渲染 `FastComments` 元件：

[inline-code-attrs-start title = '條件渲染'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

如果您已登入 FastComments，上述程式碼片段會包含您的租戶 ID。否則，請將 `demo` 替換為您的租戶 ID。

此檢查使用 `!== false`，因此沒有該欄位值的條目（例如在新增該欄位之前建立的條目）仍會顯示留言。

隱藏小工具並不會刪除該條目現有的留言。當該欄位重新設為 `true` 時，留言會再次顯示。