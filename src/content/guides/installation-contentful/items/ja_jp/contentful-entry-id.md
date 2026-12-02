すべてのContentfulエントリーには、`sys.id` プロパティに一意のIDが割り当てられています。Contentfulの `sys` プロパティは編集できないため、編集者がエントリーのスラッグ、タイトル、その他のフィールドを変更してもIDは変わりません。`sys.id` を `urlId` としてFastCommentsに渡すことで、エントリーのスラッグやサイトのURL構造が変更されても、エントリーのコメントスレッドがエントリーに紐付いたままになります。

このガイドの例では、Node.jsとブラウザの両方で動作するContentfulのJavaScriptライブラリ `contentful` を使用します:

[inline-code-attrs-start title = 'Contentfulライブラリのインストール'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

以下のモジュールはContent Delivery APIクライアントを作成し、スラッグを指定してブログ記事のエントリーを検索します。IDが `blogPost` で `slug` フィールドを持つコンテンツタイプが存在することを前提としています。スペースIDとContent Delivery APIのアクセストークンは環境変数から読み込まれます。

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` は、マッチしたエントリーを `items` 配列に保持するコレクションを返します。各エントリーにはIDを含む `sys` オブジェクトと、コンテンツタイプのフィールドの値を持つ `fields` オブジェクトがあります。上記で返されたエントリーの場合、コメントスレッドのIDは `entry.sys.id` となり、例えば `5PeGS2SoZGSa4GuiQsigQu` のようになります。

このクエリに関係するContent Delivery APIの要件:

- `fields` でフィルタリングする場合、`content_type` は必須です。
- 等価フィルタ `'fields.slug': slug` は、長文テキストフィールド(APIタイプ `Text`)では機能しません。スラッグフィールドは短いテキストフィールド(APIタイプ `Symbol`)である必要があります。