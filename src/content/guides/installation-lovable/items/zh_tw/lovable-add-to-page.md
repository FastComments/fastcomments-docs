顯示該記錄的頁面應匯入該元件，並將記錄的值傳遞給它。在此範例中，頁面已將一篇部落格文章載入到名為 `post` 的變數中：

[inline-code-attrs-start title = '部落格文章頁面上的留言'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

變數名稱、欄位名稱和路徑取決於您的專案。如果專案未定義 `@` 匯入別名，請使用相對路徑來引用該元件。

#### 值

- `urlId` 用於識別留言串。請使用不會變更的值，例如記錄的資料庫 ID。如果改用 slug，變更 slug 將會開啟新的留言串。請參閱 [urlId](/guide-customizations-and-configuration.html#url-id)。
- `url` 用於通知電子郵件與審核連結。請使用已發佈應用程式的網址，這樣電子郵件中的連結才不會指向 Lovable 預覽。
- `pageTitle` 會與留言串一起儲存，以供審核工具使用。

在不顯示記錄的頁面上，請為 `urlId` 使用固定值，例如 `urlId="about"`。每個需要擁有自己留言串的頁面都需要不同的值。

當訪客在未完整重新載入頁面的情況下從一篇文章移動到另一篇文章時，`urlId` prop 會變更，且小工具會載入新文章的留言串。這需要 `fastcomments-react` 4.1.4 或更新版本。若要更新較舊的版本，請在專案聊天中要求 Lovable 將 `fastcomments-react` 更新至最新版本。

預覽與已發佈的應用程式使用相同的 `urlId` 值，因此在預覽中發佈的留言也會出現在已發佈的應用程式中。