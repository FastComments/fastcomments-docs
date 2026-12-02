ドキュメントタイプにブール型フィールドを持たせることで、編集者は個々のドキュメントごとにコメントをオフにできます。フロントエンドはこのフィールドを読み取り、コメントが有効な場合にのみウィジェットをレンダリングします。

#### スキーマにフィールドを追加する

Studio プロジェクトのドキュメントタイプのスキーマに `commentsEnabled` フィールドを追加します:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // title や slug などの既存フィールド
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` は、フィールド追加後に Studio で作成されたドキュメントに対して、このフィールドを `true` に設定します。既存のドキュメントには、編集者がフィールドを設定するまで `commentsEnabled` キーが含まれず、GROQ は欠落しているキーに対して `null` を返します。

#### フロントエンドでフィールドを確認する

GROQ プロジェクションにフィールドを追加します:

[inline-code-attrs-start title = 'GROQ クエリ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

ステップ 2 の Next.js ページで、フィールドが `false` でない場合にのみ `FastComments` コンポーネントをレンダリングします:

[inline-code-attrs-start title = '条件付きレンダリング'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。ログインしていない場合は、`demo` をあなたのテナント ID に置き換えてください。

このチェックは `!== false` を使用しているため、フィールドに値がないドキュメントでもコメントが表示されます。代わりに、値がないドキュメントでコメントを非表示にするには、`post.commentsEnabled === true` を使用してください。

ウィジェットを非表示にしても、ドキュメントの既存のコメントは削除されません。フィールドを再び `true` に設定すると、コメントは再び表示されます。