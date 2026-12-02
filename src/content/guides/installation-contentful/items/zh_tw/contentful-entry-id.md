每個 Contentful 條目在其 `sys.id` 屬性中都有一個唯一的 ID。Contentful 的 `sys` 屬性無法編輯,因此當編輯者更改條目的 slug、標題或任何其他欄位時,ID 保持不變。將 `sys.id` 作為 `urlId` 傳遞給 FastComments,即使條目的 slug 或網站的 URL 結構發生變化,評論串仍會與該條目保持關聯。

本指南中的範例使用 Contentful 的 JavaScript 函式庫 `contentful`,它可以在 Node.js 和瀏覽器中執行:

[inline-code-attrs-start title = '安裝 Contentful 函式庫'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

以下模組建立一個 Content Delivery API 用戶端,並根據 slug 查詢部落格文章條目。它假設存在一個 ID 為 `blogPost` 的內容類型,且該類型有一個 `slug` 欄位。空間 ID 和 Content Delivery API 存取權杖從環境變數中讀取。

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` 回傳一個集合,其 `items` 陣列包含符合條件的條目。每個條目都有一個包含 ID 的 `sys` 物件,以及一個包含內容類型欄位值的 `fields` 物件。對於上面回傳的條目,評論串 ID 是 `entry.sys.id`,例如 `5PeGS2SoZGSa4GuiQsigQu`。

適用於此查詢的 Content Delivery API 要求:

- 每當查詢對 `fields` 進行篩選時,`content_type` 都是必需的。
- 等值篩選 `'fields.slug': slug` 不適用於長文字欄位(API 類型 `Text`)。slug 欄位必須是短文字欄位(API 類型 `Symbol`)。