Open the `Code` tab in the project toolbar to view the project's files. The `dependencies` in `package.json` should list `fastcomments-react` and `lodash`.

The component file should be equivalent to the following code:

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

The `tenantId` value must be your own tenant ID. With `demo`, the widget loads the public FastComments demo account.

If your FastComments account is in the EU region, add `region="eu"` to `CommentWidget`.

#### Server Rendering

Lovable apps created on or after May 13, 2026 use TanStack Start, which renders pages on the server. In Enterprise workspaces, the date is June 22, 2026. Older apps use React and Vite and render pages in the browser. To see which one a project uses, open `package.json` in the `Code` tab. Newer apps list `@tanstack/react-start`.

The comment widget runs in the browser. The component imports `fastcomments-react` after it has mounted, so the package is not loaded while the server renders the page. The same component works in both types of app.

#### Correcting the Component

If the generated component is different, for example because it imports `fastcomments-react` at the top of the file, paste the code above into the project chat and ask Lovable to use it for `src/components/Comments.tsx`.

The file can also be edited directly:

- In the `Code` tab, on a paid plan. Click into the file, make the change, and click `Save`. On the Free plan, the code editor is read-only.
- In a connected GitHub repository. Lovable syncs changes pushed to the active branch back into the project. Connections to github.com are available on all Lovable plans.
