このステップでは、Next.js App Router と [FastComments Next.js ライブラリ](/guide-lib-nextjs.html)(`fastcomments-nextjs`)を使用します。これは Next.js 13 から 16、React 18 または 19 に対応しています。Next.js プロジェクトにライブラリと Sanity クライアントをインストールしてください:

[inline-code-attrs-start title = 'パッケージのインストール'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### 投稿ページにウィジェットを表示する

ページは Server Component です。slug を使って Sanity から投稿を取得し、投稿の `_id` をコメントウィジェットに `urlId` として渡します。ステップ 1 のクライアントを使用して、`app/posts/[slug]/page.tsx` を作成してください:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。ログインしていない場合は、`demo` をあなたのテナント ID に置き換えてください。

この例では、プロジェクトのルートにある `sanity/client.ts` からクライアントをインポートしています。クライアントファイルの場所に合わせてインポートパスを調整してください。`https://example.com/posts/` は投稿ページの公開 URL に置き換えてください。

- `urlId` はコメントスレッドを識別します。投稿の `_id` が設定されます。
- `url` は FastComments が通知で使用するページへのリンクです。
- `key` により、読者が別の投稿に移動した際に React が新しいウィジェットをマウントします。
- `FastComments` コンポーネントは自身で `'use client'` を宣言しているため、ラッパーなしで Server Component からレンダリングできます。

Next.js 14 以前では、`params` は Promise ではなくプレーンなオブジェクトであり、`await` を付けても同じオブジェクトが返されます。

#### EU アカウント

FastComments アカウントが EU リージョンにある場合は、`FastComments` コンポーネントに `region="eu"` を追加してください。