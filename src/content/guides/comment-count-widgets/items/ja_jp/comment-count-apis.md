コメント数を取得するためのエンドポイントはいくつかあり、目的や、ブラウザー、サーバー、API SDKのどから取得するかによって使い分けます。

## 公開コメント数

上記のウィジェット、またはそれらが使用しているAPIを使って、公開コメント数を取得できます。これらのAPIは2019年以降変更されておらず、今後も変更されることはありません。

[inline-code-attrs-start title = '単一カウントエンドポイント'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

これは次のような構造を返します:

[inline-code-attrs-start title = '単一カウントエンドポイントのレスポンス'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

`postfix` プロパティは常に含まれます。

[inline-code-attrs-start title = '一括カウントエンドポイント'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

これは次のような構造を返します:

[inline-code-attrs-start title = '一括カウントエンドポイントのレスポンス'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

`counts` オブジェクトにはカウントが存在するページのみが含まれるため、`counts` に存在しない `urlId` はコメント数ゼロとして扱ってください。`counts` の各キーは、送信した `urlId` がそのまま使われます。`translations` マップはウィジェットで使用されるため、常に含まれます。

1回の呼び出しで最大2,000件の `urlIds` をリクエストできます。それ以上を含むリクエストは、コード `too-many-ids` とともに `422` を返します。より多くのページのカウントを取得するには、複数回の呼び出しに分割してください。

一括エンドポイントは、記事インデックスやカテゴリーページなど、ページのリストのカウントを表示するのに最適な方法です。1回の呼び出しでリスト全体をカバーでき、ブラウザーからでもサーバーからでも利用できます。APIキーは不要です。

### クレジット

公開カウントエンドポイントへの各呼び出しは、Small Widgetクレジットを1つ消費し、APIクレジットは消費しません。一括呼び出しは、含まれる `urlIds` の数に関係なく1クレジットの消費で済むため、50件の記事のリストのカウントを1回の一括呼び出しで取得すると、50ではなく1クレジットで済みます。

### 公開エンドポイントの挙動 / キャッシュ

公開エンドポイントには、トラフィックの急増に対応するための60秒間のキャッシュ機構があります。内部的にはサーバー上のスレッドごとのメモリ内LRUキャッシュであり、多くのコメントが投稿されている際には、カウントが一時的に増減して見えることがあります。

公開エンドポイントは常にルートコメント数ではなく*合計*コメント数を返します。

### サーバーサイドAPI / SDK

サーバーからコメントを取得するには、[Pages API](/guide-api.html#page-structure) を呼び出してページオブジェクトを取得します。ページオブジェクトには合計コメント数とルートコメント数が含まれています。APIリクエストを手動で構築せずにこのAPIを呼び出せるSDKを提供しており、型付きの戻り値が得られます。

`GET /api/v1/pages/by-url-id` は単一のページを返します。`GET /api/v1/pages` はアカウント上のすべてのページをページネーションなしで1つのレスポンスで返すため、ページ数の多いサイトではカウントの表示用ではなく、たまに行う全体同期用として使用することを想定しています。多数のページのカウントを一度に表示するには、上記の一括カウントエンドポイントを使用してください。