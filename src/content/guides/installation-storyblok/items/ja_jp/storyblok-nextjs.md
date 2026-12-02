この例では、Next.js App Router と [FastComments Next.js ライブラリ](/guide-lib-nextjs.html) `fastcomments-nextjs` を使用します。これは Next.js 13 から 16、React 18 または 19 に対応しています。

[inline-code-attrs-start title = 'FastComments Next.js ライブラリのインストール'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

以下のページは、ルート `/blog/[slug]` のサーバーコンポーネントです。ブログ記事がスラッグ `blog` のフォルダー内のストーリーであると仮定しているため、記事の完全なスラッグは `blog/<slug>` になります。`StoryblokBlock` でストーリーのコンテンツをレンダリングし、その後コメントウィジェットをストーリーの UUID を `urlId` としてレンダリングします:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。そうでない場合は、`demo` をあなたのテナント ID に置き換えてください。

この例に関する注意点:

- `FastComments` コンポーネントは自身で `'use client'` を宣言しているため、ラッパーなしでサーバーコンポーネントからレンダリングできます。
- このページでは Storyblok API クライアントはサーバー上でのみ実行されるため、アクセストークンはブラウザーに送信されず、`STORYBLOK_DELIVERY_API_TOKEN` に `NEXT_PUBLIC_` プレフィックスは不要です。
- `key` プロップにより、読者がストーリー間を移動したときに React が新しいウィジェットをマウントします。
- Next.js 15 以降では `params` は Promise です。Next.js 13 および 14 ではプレーンなオブジェクトであり、`await` を付けても同じオブジェクトが返されます。
- EU リージョンのアカウントの場合は、`FastComments` コンポーネントに `region="eu"` を追加してください。この設定は Storyblok スペースのリージョンとは独立しています。

コメントウィジェットは、通知メールやモデレーションページのリンクとして現在のページ URL を使用します。コメントを別の URL に紐付けるには、`url` プロップを渡してください。詳細は [コメントとページ・記事の紐付け方法](/guide-customizations-and-configuration.html#url-id) を参照してください。

Next.js を使用しない React アプリケーションの場合、[React ライブラリ](/guide-lib-react.html) が `FastCommentsCommentWidget` コンポーネントを提供しており、同じ `tenantId` と `urlId` プロップを受け取ります。

編集者がコメントを有効にするストーリーやウィジェットの表示位置を選択できるようにするには、[編集者向け FastComments ブロックの追加](#storyblok-fastcomments-block) で説明されているように、ブロックからウィジェットをレンダリングしてください。