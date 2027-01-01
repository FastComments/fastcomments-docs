在项目工具栏中打开 `Code` 标签页以查看项目文件。`package.json` 中的 `dependencies` 应列出 `fastcomments-react` 和 `lodash`。

组件文件应与以下代码等效：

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

`tenantId` 的值必须是您自己的租户 ID。使用 `demo` 时，该组件会加载公开的 FastComments 演示账户。

如果您的 FastComments 账户位于欧盟（EU）区域，请在 `CommentWidget` 上添加 `region="eu"`。

#### 服务器端渲染

2026 年 5 月 13 日及之后创建的 Lovable 应用使用 TanStack Start，它会在服务器上渲染页面。在企业版工作区中，该日期为 2026 年 6 月 22 日。较旧的应用使用 React 和 Vite，并在浏览器中渲染页面。要查看项目使用的是哪一种，请在 `Code` 标签页中打开 `package.json`。较新的应用会列出 `@tanstack/react-start`。

评论组件在浏览器中运行。该组件在挂载之后才导入 `fastcomments-react`，因此服务器渲染页面时不会加载该包。同一个组件在两种类型的应用中都可以使用。

#### 修正组件

如果生成的组件有所不同，例如它在文件顶部导入了 `fastcomments-react`，请将上面的代码粘贴到项目聊天中，并要求 Lovable 将其用于 `src/components/Comments.tsx`。

该文件也可以直接编辑：

- 在 `Code` 标签页中，需要付费计划。点击进入文件，进行修改，然后点击 `Save`。在免费计划中，代码编辑器是只读的。
- 在已连接的 GitHub 仓库中。Lovable 会将推送到活动分支的更改同步回项目。与 github.com 的连接在所有 Lovable 计划中均可用。