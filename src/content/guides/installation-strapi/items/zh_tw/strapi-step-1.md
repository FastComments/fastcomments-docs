在 Strapi 5 中，一個文件會將每個語系條目的草稿與已發布版本分組在一起，而 REST API 透過 `documentId` 來識別文件。使用 `documentId` 作為 FastComments 的討論串 ID，可以在條目的 slug、標題或 URL 變更時，讓留言仍然附著在該條目上。

前端通常會透過 slug 來載入條目。本指南中的範例使用一個複數 API ID 為 `articles` 的集合類型，以及一個 `slug` 欄位。請將它們替換為您自己的內容類型與欄位名稱。

[inline-code-attrs-start title = '透過 Slug 尋找條目'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

回應會在 `data` 陣列中包含符合的條目。每個條目都包含其 `documentId`：

[inline-code-attrs-start title = '回應'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

請使用 `data[0].documentId` 作為討論串 ID。請勿使用數字的 `id`：在 Strapi 5 中，同一文件的不同語系之間該值會有所不同。

#### 存取 REST API

內容類型預設為私有。若要允許前端讀取條目，請執行以下其中一項操作：

- 在管理面板中，開啟 Users & Permissions 外掛 > Roles，編輯 Public 角色，為該內容類型啟用 `find` 操作，然後點擊 Save。
- 在 Settings > Global settings > API Tokens 中建立一個 Read-only 權杖，並在 `Authorization: Bearer <token>` 標頭中傳送。請僅從伺服器端程式碼傳送該權杖，以避免暴露給瀏覽器。

#### 已發布內容與語系

除非請求設定 `status=draft`，否則 REST API 會回傳文件的已發布版本。草稿與已發布版本的 `documentId` 是相同的。

文件的所有語系共用同一個 `documentId`，因此條目的每個語系都會顯示相同的留言討論串。若要為每個語系保留獨立的討論串，請將兩個值組合起來，例如 `documentId + '-' + locale`。

#### Strapi 4

在 Strapi 4 中，REST API 的回應不包含 `documentId`。每個條目都有一個數字的 `id`，且其欄位巢狀於 `attributes` 之下。請使用 `data[0].id` 作為討論串 ID，並從 `data[0].attributes` 讀取欄位。