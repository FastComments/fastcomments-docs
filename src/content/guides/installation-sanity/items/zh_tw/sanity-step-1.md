每個 Sanity 文件都有一個 `_id`，且該 ID 在文件建立後無法修改。使用 `_id` 作為 FastComments 的討論串 ID，可以在文件的 slug、標題或 URL 變更時，讓留言持續附加在該文件上。

前端通常會透過 slug 載入文件。本指南中的範例使用名為 `post` 的文件類型，並帶有 `slug` 欄位。請將它們替換為您自己的文件類型與欄位名稱。

使用 `@sanity/client` 建立一個 client，例如在 `sanity/client.ts` 中。請將專案 ID 和 dataset 替換為您 Sanity 專案的值：

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

透過 slug 查詢文件，並使用 GROQ 選取其 `_id`：

[inline-code-attrs-start title = 'Fetch a Post by Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### 草稿與已發佈的 `_id`

Sanity 將未發佈的草稿儲存為獨立的文件，其 ID 為已發佈 ID 加上 `drafts.` 前綴，例如 `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`。已發佈文件的 `_id` 則沒有前綴。前端必須使用已發佈的 `_id`，這樣草稿頁面與已發佈頁面才會顯示相同的討論串。

- 使用 API 版本 `2025-02-19` 及之後的版本時，查詢預設使用 `published` perspective，且僅回傳已發佈的文件，因此 `_id` 沒有前綴。
- 使用 `drafts` perspective（用於預覽）時，`_id` 是已發佈的 ID，而草稿 ID 則位於 `_originalId` 中。
- 使用 `raw` perspective（`2025-02-19` 之前 API 版本的預設值）時，經過身分驗證的查詢可能會在回傳已發佈文件的同時也回傳草稿文件。請在 `createClient` 中設定 `perspective: 'published'`，或在將 `_id` 傳給 FastComments 之前移除 `drafts.` 前綴。