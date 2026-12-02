すべてのSanityドキュメントには `_id` があり、ドキュメントの作成後にIDを変更することはできません。`_id` をFastCommentsのスレッドIDとして使用すると、スラッグ、タイトル、URLが変更されても、コメントがドキュメントに紐付いたままになります。

フロントエンドは通常、スラッグによってドキュメントを読み込みます。このガイドの例では、`slug` フィールドを持つ `post` というドキュメントタイプを使用しています。これらはご自身のドキュメントタイプとフィールド名に置き換えてください。

`@sanity/client` でクライアントを作成します。例えば `sanity/client.ts` に作成します。プロジェクトIDとデータセットを、ご自身のSanityプロジェクトの値に置き換えてください:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

GROQでスラッグによってドキュメントをクエリし、その `_id` を取得します:

[inline-code-attrs-start title = 'スラッグによる投稿の取得'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### 下書きと公開済みの `_id`

Sanityは未公開の下書きを別のドキュメントとして保存します。そのIDは公開済みIDに `drafts.` プレフィックスを付けたもので、例えば `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43` のようになります。公開済みドキュメントの `_id` にはプレフィックスがありません。フロントエンドでは公開済みの `_id` を使用する必要があります。そうすることで、下書きページと公開済みページが同じスレッドを表示できます。

- APIバージョン `2025-02-19` 以降では、クエリはデフォルトで `published` パースペクティブを使用し、公開済みドキュメントのみを返すため、`_id` にプレフィックスは付きません。
- プレビューに使用される `drafts` パースペクティブでは、`_id` は公開済みIDとなり、下書きIDは `_originalId` に格納されます。
- `2025-02-19` より前のAPIバージョンでデフォルトとなっている `raw` パースペクティブでは、認証済みクエリが下書きドキュメントを公開済みドキュメントと一緒に返すことがあります。`createClient` で `perspective: 'published'` を設定するか、FastCommentsに渡す前に `_id` から `drafts.` プレフィックスを削除してください。