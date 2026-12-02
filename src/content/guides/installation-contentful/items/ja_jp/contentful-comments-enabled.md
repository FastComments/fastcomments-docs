エントリーごとにコメントのオン/オフを編集者が切り替えられるようにするには、コンテンツタイプに Boolean フィールドを追加し、フロントエンドでウィジェットをレンダリングする前にその値をチェックします。

#### コンテンツモデルにフィールドを追加する

1. Contentful の Web アプリで、Content model タブに移動し、コンテンツタイプ(例: Blog Post)を開きます。
2. Add field をクリックし、Boolean を選択します。
3. 名前に `Comments Enabled` を入力し、フィールド ID が `commentsEnabled` であることを確認します。
4. Add and configure をクリックします。必要に応じて、Default value タブでデフォルト値を設定します。Contentful は、エントリーの作成時にデフォルト値を適用します。
5. Confirm をクリックし、次に Save をクリックしてコンテンツタイプを保存します。

#### フロントエンドでフィールドをチェックする

以下の Next.js ページのバージョンでは、エントリーの `commentsEnabled` フィールドが `false` でない限りウィジェットをレンダリングします。フィールドが存在する前に作成された、値を持たないエントリーでは、コメントが表示されます。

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

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。ログインしていない場合は、`demo` をあなたのテナント ID に置き換えてください。

編集者がフィールドを `true` に設定したエントリーにのみコメントを表示するには、代わりに `post.fields.commentsEnabled === true` を使用してください。

ウィジェットを非表示にしても、エントリーのコメントは削除されません。フィールドを元に戻すと、既存のスレッドはエントリー ID の下に引き続き保存されているため、再び表示されます。

既存のコメントの閲覧は許可しつつ新しいコメントを防止するには、ウィジェットを非表示にする代わりに、コンポーネントに `readonly={true}` を渡してください。詳細は [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly) を参照してください。