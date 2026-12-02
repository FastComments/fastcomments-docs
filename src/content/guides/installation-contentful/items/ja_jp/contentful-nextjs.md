この例では、Next.js App Router と [FastComments Next.js ライブラリ](/guide-lib-nextjs.html) `fastcomments-nextjs` を使用します。これは Next.js 13〜16（React 18 または 19）に対応しています。

[inline-code-attrs-start title = 'FastComments Next.js ライブラリのインストール'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

以下のページは、ルート `/blog/[slug]` 用のサーバーコンポーネントです。前のステップの `getPostBySlug` 関数でエントリーを取得し、エントリー ID を `urlId` としてコメントウィジェットをレンダリングします：

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。ログインしていない場合は、`demo` をあなたのテナント ID に置き換えてください。

この例に関する注意点：

- `FastComments` コンポーネントは自身で `'use client'` を宣言しているため、ラッパーなしでサーバーコンポーネントからレンダリングできます。
- このページでは Contentful クライアントはサーバー上でのみ実行されるため、アクセストークンがブラウザーに送信されることはなく、環境変数に `NEXT_PUBLIC_` プレフィックスは不要です。
- `key` プロパティにより、読者がエントリー間を移動した際に React が新しいウィジェットをマウントします。
- `params` は Next.js 15 以降では Promise です。Next.js 13 と 14 ではプレーンなオブジェクトであり、`await` を付けても同じオブジェクトが返されます。
- EU リージョンのアカウントの場合は、コンポーネントに `region="eu"` を追加してください。

コメントウィジェットは、通知メールやモデレーションページのリンクとして現在のページ URL を使用します。コメントを別の URL に紐付けるには、`url` プロパティを渡してください。詳細は [コメントとページ・記事の紐付け方法](/guide-customizations-and-configuration.html#url-id) を参照してください。

Next.js を使用しない React アプリケーションの場合は、[React ライブラリ](/guide-lib-react.html) が `FastCommentsCommentWidget` コンポーネントを提供しており、同じ `tenantId` と `urlId` プロパティを受け取ります。