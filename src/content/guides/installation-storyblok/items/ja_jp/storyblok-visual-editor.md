ビジュアルエディターは、Settings > Visual Editor で設定されたフロントエンドのプレビューURLをiframeで読み込みます。Storyblokでは、プレビューをHTTPSで配信する必要があります。FastCommentsウィジェットは公開サイトと同じようにそのページ内で動作するため、同じドメインチェックの対象となります。

ビジュアルエディター内でウィジェットを扱う方法は2つあります。

#### ビジュアルエディターでウィジェットを表示する

プレビューURLのドメインを、FastCommentsアカウントの[ドメイン設定ページ](https://fastcomments.com/auth/my-account/configure-domains)に追加してください。プレビュー内のウィジェットは公開ページと同じスレッドを読み込みます。これは、`urlId` がどちらでもストーリーのUUIDになっているためです。プレビューから投稿されたコメントは、そのスレッドへの実際のコメントになります。

#### ビジュアルエディターでウィジェットを非表示にする

ビジュアルエディターは、プレビューURLにクエリパラメーターを追加します。その中の `_storyblok` には、編集中のストーリーの数値IDが含まれています。フロントエンドはこのパラメーターをチェックして、ウィジェットをスキップできます。[Add a FastComments Block for Editors](#storyblok-fastcomments-block) のルートで `storyUuid` を渡さないようにすると、ブロックは何も描画しません:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

`searchParams` を読み取ると、Next.jsはビルド時ではなくリクエスト時にページをレンダリングするようになります。プレビューが別のデプロイとして実行される場合は、そのデプロイでのみ設定された環境変数をチェックする代わりに使用でき、これにより公開ページは静的なまま維持されます。

この例ではコメントの処理のみを示しています。ビジュアルエディターでの下書きコンテンツの読み込みやライブ更新については、[StoryblokのNext.jsビジュアルプレビューガイド](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview)を参照してください。