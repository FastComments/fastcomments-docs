コンテンツタイプの Boolean フィールドにより、エディターはエントリーごとにコメントをオフにできます。フロントエンドはこのフィールドを読み取り、コメントが有効な場合にのみウィジェットをレンダリングします。

#### Content-Type Builder でフィールドを追加する

Content-Type Builder は、Strapi が開発モードで実行されている場合にのみ利用できます。

1. Content-Type Builder を開き、コレクションタイプ(例: Article)を選択します。
2. Add another field をクリックし、Boolean を選択します。
3. 名前として `commentsEnabled` を入力します。詳細設定で、デフォルト値を `true` に設定します。
4. Finish をクリックし、次に Save をクリックします。

Content-Type Builder は、フィールドをコンテンツタイプの `schema.json` ファイル(例: `src/api/article/content-types/article/schema.json`)に書き込みます。この属性は、そのファイルに直接追加することもできます:

[inline-code-attrs-start title = 'schema.json の属性'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### フロントエンドでフィールドを確認する

REST API は、エントリーの他のフィールドとともにこのフィールドを返します。ステップ 2 の Next.js ページで、フィールドが `false` でない場合にのみ `FastComments` コンポーネントをレンダリングします:

[inline-code-attrs-start title = '条件付きレンダリング'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。そうでない場合は、`demo` をあなたのテナント ID に置き換えてください。

このチェックは `!== false` を使用しているため、フィールドが追加される前に作成されたエントリーなど、フィールドに値がないエントリーでもコメントが表示されます。

ウィジェットを非表示にしても、エントリーの既存のコメントは削除されません。フィールドを再び `true` に設定すると、コメントは再び表示されます。