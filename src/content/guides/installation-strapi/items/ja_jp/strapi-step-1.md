Strapi 5では、ドキュメントはすべてのロケールに対してエントリーの下書き版と公開版をまとめて管理し、REST APIは`documentId`によってドキュメントを識別します。`documentId`をFastCommentsのスレッドIDとして使用すると、エントリーのスラッグ、タイトル、URLが変更されてもコメントがエントリーに紐付いたままになります。

フロントエンドは通常、スラッグによってエントリーを読み込みます。このガイドの例では、複数形のAPI IDが`articles`のコレクションタイプと`slug`フィールドを使用しています。これらはご自身のコンテンツタイプとフィールド名に置き換えてください。

[inline-code-attrs-start title = 'スラッグでエントリーを検索'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

レスポンスには、`data`配列に一致するエントリーが含まれます。各エントリーには`documentId`が含まれています:

[inline-code-attrs-start title = 'レスポンス'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

`data[0].documentId`をスレッドIDとして使用してください。数値の`id`は使用しないでください。Strapi 5では、同じドキュメントのロケール間で`id`が異なります。

#### REST APIへのアクセス

コンテンツタイプはデフォルトで非公開です。フロントエンドにエントリーの読み取りを許可するには、以下のいずれかを行います:

- 管理パネルで、Users & Permissionsプラグイン > ロールを開き、Publicロールを編集して、コンテンツタイプの`find`アクションを有効にし、保存をクリックします。
- 設定 > グローバル設定 > APIトークンで読み取り専用トークンを作成し、`Authorization: Bearer <token>`ヘッダーで送信します。トークンはブラウザーに露出しないよう、サーバーサイドのコードからのみ送信してください。

#### 公開コンテンツとロケール

REST APIは、リクエストで`status=draft`が設定されない限り、ドキュメントの公開版を返します。`documentId`は下書き版と公開版で同じです。

ドキュメントのすべてのロケールは同じ`documentId`を共有するため、エントリーのすべてのロケールで同じコメントスレッドが表示されます。ロケールごとに別々のスレッドを維持するには、`documentId + '-' + locale`のように2つの値を組み合わせてください。

#### Strapi 4

Strapi 4では、REST APIのレスポンスに`documentId`は含まれません。各エントリーには数値の`id`があり、そのフィールドは`attributes`の下にネストされています。`data[0].id`をスレッドIDとして使用し、フィールドは`data[0].attributes`から読み取ってください。