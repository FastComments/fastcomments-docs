プロジェクトツールバーの `Code` タブを開いて、プロジェクトのファイルを表示します。`package.json` の `dependencies` に `fastcomments-react` と `lodash` が記載されているはずです。

コンポーネントファイルは以下のコードと同等である必要があります:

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

`tenantId` の値はご自身のテナント ID である必要があります。`demo` を指定すると、ウィジェットは公開されている FastComments デモアカウントを読み込みます。

FastComments アカウントが EU リージョンにある場合は、`CommentWidget` に `region="eu"` を追加してください。

#### サーバーレンダリング

2026年5月13日以降に作成された Lovable アプリは TanStack Start を使用しており、ページをサーバー上でレンダリングします。Enterprise ワークスペースでは、その日付は2026年6月22日です。それより古いアプリは React と Vite を使用し、ブラウザ上でページをレンダリングします。プロジェクトがどちらを使用しているか確認するには、`Code` タブで `package.json` を開いてください。新しいアプリでは `@tanstack/react-start` が記載されています。

コメントウィジェットはブラウザ上で動作します。コンポーネントはマウント後に `fastcomments-react` をインポートするため、サーバーがページをレンダリングしている間はこのパッケージは読み込まれません。同じコンポーネントが両方のタイプのアプリで動作します。

#### コンポーネントの修正

生成されたコンポーネントが異なる場合(例えば、ファイルの先頭で `fastcomments-react` をインポートしている場合など)は、上記のコードをプロジェクトのチャットに貼り付け、`src/components/Comments.tsx` にそのコードを使用するよう Lovable に依頼してください。

ファイルは直接編集することもできます:

- `Code` タブから(有料プランのみ)。ファイルをクリックして変更を加え、`Save` をクリックします。Free プランでは、コードエディタは読み取り専用です。
- 接続された GitHub リポジトリから。Lovable はアクティブなブランチにプッシュされた変更をプロジェクトに同期します。github.com への接続はすべての Lovable プランで利用可能です。