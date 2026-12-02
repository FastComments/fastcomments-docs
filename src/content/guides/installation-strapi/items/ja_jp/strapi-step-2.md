このステップでは、Next.js App Routerと[FastComments Next.jsライブラリ](/guide-lib-nextjs.html)である `fastcomments-nextjs` を使用します。このライブラリは、React 18または19と組み合わせてNext.js 13から16をサポートしています。Next.jsプロジェクトにライブラリをインストールします:

[inline-code-attrs-start title = 'FastComments Next.jsライブラリのインストール'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### エントリーページにウィジェットを表示する

このページはServer Componentです。slugを使ってStrapiからエントリーを取得し、エントリーの `documentId` を `urlId` としてコメントウィジェットに渡します。`app/articles/[slug]/page.tsx` を作成します:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

FastCommentsにログインしている場合、上記のスニペットにはあなたのテナントIDが含まれています。ログインしていない場合は、`demo` をあなたのテナントIDに置き換えてください。

Next.jsアプリの環境(例えば `.env.local`)に `STRAPI_URL` と `STRAPI_API_TOKEN` を設定します。Publicロールに `find` 権限がある場合は、`headers` オプションを削除してください。`https://example.com/articles/` は、記事ページの公開URLに置き換えてください。

- `urlId` はコメントスレッドを識別します。エントリーの `documentId` が設定されます。
- `url` は、FastCommentsが通知で使用するページへのリンクです。
- `key` により、読者がエントリー間を移動した際にReactが新しいウィジェットをマウントします。
- `FastComments` コンポーネントは自身で `'use client'` を宣言しているため、ラッパーなしでServer Componentからレンダリングできます。

Next.js 14以前では、`params` はPromiseではなくプレーンなオブジェクトであり、それに対する `await` は同じオブジェクトを返します。

#### EUアカウント

FastCommentsアカウントがEUリージョンにある場合は、`FastComments` コンポーネントに `region="eu"` を追加してください。