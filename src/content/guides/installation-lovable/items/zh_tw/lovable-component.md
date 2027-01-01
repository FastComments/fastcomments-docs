在專案工具列中開啟 `Code` 分頁以檢視專案的檔案。`package.json` 中的 `dependencies` 應列出 `fastcomments-react` 和 `lodash`。

元件檔案應等同於以下程式碼：

[inline-code-attrs-start title = 'src/components/Comments.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { lazy, Suspense, useEffect, useState } from 'react';

const CommentWidget = lazy(() =>
    import('fastcomments-react').then((module) => ({ default: module.FastCommentsCommentWidget }))
);

interface CommentsProps {
    urlId: string;
    url: string;
    pageTitle?: string;
}

export function Comments({ urlId, url, pageTitle }: CommentsProps) {
    const [isMounted, setIsMounted] = useState(false);

    useEffect(() => {
        setIsMounted(true);
    }, []);

    if (!isMounted) {
        return null;
    }

    return (
        <Suspense fallback={null}>
            <CommentWidget tenantId="demo" urlId={urlId} url={url} pageTitle={pageTitle} />
        </Suspense>
    );
}
[inline-code-end]

`tenantId` 的值必須是您自己的租戶 ID。使用 `demo` 時，小工具會載入公開的 FastComments 示範帳戶。

如果您的 FastComments 帳戶位於 EU 區域，請在 `CommentWidget` 中加入 `region="eu"`。

#### 伺服器端渲染

於 2026 年 5 月 13 日或之後建立的 Lovable 應用程式使用 TanStack Start，會在伺服器上渲染頁面。在 Enterprise 工作區中，該日期為 2026 年 6 月 22 日。較舊的應用程式使用 React 和 Vite，並在瀏覽器中渲染頁面。若要查看專案使用哪一種，請在 `Code` 分頁中開啟 `package.json`。較新的應用程式會列出 `@tanstack/react-start`。

留言小工具在瀏覽器中執行。該元件會在掛載後才匯入 `fastcomments-react`，因此在伺服器渲染頁面時不會載入此套件。同一個元件在兩種類型的應用程式中皆可運作。

#### 修正元件

如果產生的元件有所不同，例如因為它在檔案頂部匯入 `fastcomments-react`，請將上述程式碼貼到專案聊天中，並要求 Lovable 將其用於 `src/components/Comments.tsx`。

該檔案也可以直接編輯：

- 在 `Code` 分頁中，需使用付費方案。點擊進入檔案、進行修改，然後點擊 `Save`。在 Free 方案中，程式碼編輯器為唯讀。
- 在已連接的 GitHub 儲存庫中。Lovable 會將推送到使用中分支的變更同步回專案。所有 Lovable 方案皆可連接 github.com。