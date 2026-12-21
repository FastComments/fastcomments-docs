[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIは、ユーザーに表示するためのコメントを取得するために使用されます。例えば、承認されていないコメントやスパムコメントを自動的にフィルタリングします。

コストは返されるコメントの数に基づいており、返されるコメント`30件ごとに1クレジット`、最低`1`クレジットです。`urlId`、`userId`、または`hashTag`なしのリクエストはテナント全体を検索するため、コストが`10倍`になります。例えば、150件のコメントを取得する場合、`urlId`付きでは`5`クレジット、`fromDate`のみでは`50`クレジットかかります。

### ページネーション

ページネーションは、パフォーマンス要件とユースケースに応じて、以下の2つの方法のいずれかで行うことができます:

1. 最速: **事前計算ページネーション**:
   1. これは、FastCommentsのプレビルトウィジェットやクライアントを使用する際の動作方法です。
   2. 「次へ」をクリックすると、単にページ数が増加します。
   3. キーバリューストアから取得されると考えることができます。
   4. この方法では、`0`から始まる`page`パラメータと、ソート方向として`direction`を定義するだけです。
   5. ページサイズはカスタマイズルールを通じてカスタマイズできます。
2. 最も柔軟: **フレキシブルページネーション**:
   1. この方法では、カスタムの`limit`および`skip`パラメータを定義できます。`page`は渡さないでください。
   2. ソート`direction`もサポートされています。
   3. `limit`は、`skip`適用後に返される合計数です。
      - 例: `page size = 100`、`page = 2`の場合、`skip = 200, limit = 100`を設定します。
   4. 子コメントもページネーションにカウントされます。これは`asTree`オプションを使用することで回避できます。
      - `limitChildren`と`skipChildren`を通じて子コメントをページネーションできます。
      - `maxTreeDepth`を通じて返されるスレッドの深さを制限できます。

### スレッド

1. `事前計算ページネーション`を使用する場合、コメントは*ページ*ごとにグループ化され、スレッド内のコメントはページ全体に影響します。
   1. この方法では、スレッドはクライアント側で`parentId`に基づいて判断できます。
   2. 例えば、1つのトップレベルコメントと29件の返信があるページで、APIに`page=0`を設定すると、トップレベルコメントと29件の子コメントだけが取得されます。
2. `フレキシブルページネーション`を使用する場合、`parentId`パラメータを定義できます。
   1. トップレベルコメントのみを取得するには、これをnullに設定します。
   2. その後、スレッドを表示するには、APIを再度呼び出して`parentId`を渡します。
   3. 一般的な解決策は、トップレベルコメントのAPI呼び出しを行い、その後各コメントの子のコメントを取得するために並行してAPI呼び出しを行うことです。
3. __NEW 2023年2月時点!__ `&asTree=true`を使用してツリーとして取得できます。
   1. これは`フレキシブルページネーション as a Tree`と考えることができます。
   2. ページネーションにはトップレベルコメントのみがカウントされます。
   3. ツリーをルートから開始するには`parentId=null`を設定します(`parentId`の設定は必須です)。
   4. ページネーションのために`skip`と`limit`を設定します。
   5. `asTree`を`true`に設定します。
   6. このシナリオではバックエンドがはるかに多くの作業を行う必要があるため、クレジットコストが`2倍`に増加します。
   7. `maxTreeDepth`、`limitChildren`、`skipChildren`を必要に応じて設定します。

### ツリーの説明

`asTree`を使用する場合、ページネーションについて理解するのが難しいことがあります。参考になる図を以下に示します:

<div class="screenshot white-bg">
    <div class="title">ツリーページネーション図</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="ツリーページネーション図" />
</div>

### ユーザーのコンテキストでのコメント取得

`/comments` APIは、異なるユースケースのために2つのコンテキストで使用できます:

- 独自のクライアントを構築するための情報でソート・タグ付けされたコメントを返す場合。
  - この場合、`contextUserId`クエリパラメータを定義します。
- カスタム統合のためにバックエンドからコメントを取得する場合。
  - `contextUserId`がない場合、プラットフォームはデフォルトでこちらになります。

[inline-code-attrs-start title = 'コメントの事前計算ページネーション'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'コメントのフレキシブルページネーション'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'ユーザーコンテキストでのコメントのフレキシブルページネーション'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'ユーザーコンテキストでのトップレベルコメントのみのフレキシブルページネーション'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### ツリーとしてコメントを取得

コメントをツリーとして返すことが可能で、ページネーションにはトップレベルコメントのみがカウントされます。

[inline-code-attrs-start title = 'ユーザーコンテキストでのツリーとしてのコメント'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

トップレベルコメントと直接の子コメントのみを取得したいですか? その一つの方法は以下の通りです:

[inline-code-attrs-start title = '最大深度付きツリーとしてのコメント'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

ただし、UIでは各コメントに「返信を表示」ボタンを表示するかどうかを知る必要があるかもしれません。ツリーとしてコメントを取得する際、該当する場合には`hasChildren`プロパティがコメントにタグ付けされます。

### ハッシュタグで検索してツリーとしてコメントを取得

APIを使用して、テナント全体(1ページや`urlId`に限定されない)でハッシュタグによる検索が可能です。

この例では、`urlId`を省略し、複数のハッシュタグで検索します。APIは、リクエストされたすべてのハッシュタグを持つコメントのみを返します。

[inline-code-attrs-start title = 'ユーザーコンテキストでのハッシュタグによるツリーとしてのコメント'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### すべてのリクエストパラメータ

[inline-code-attrs-start title = 'コメントリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** コメントが関連付けられているurlId(ページURLまたは記事ID)。 **/
    urlId?: string
    /** このユーザーによるコメントに返されるコメントを制限します。 **/
    userId?: string
    /** ハッシュタグで検索するために使用します。複数のハッシュタグの共通部分に絞り込むには、&hashTag=a&hashTag=bのようにします。 **/
    hashTag?: string
    /** エポックからのミリ秒で、この時刻以降の日付を持つコメントのみを返します。urlId、userId、hashTagがない場合、クレジットコストは10倍です。 **/
    fromDate?: number
    /** エポックからのミリ秒で、この時刻以前の日付を持つコメントのみを返します。urlId、userId、hashTagがない場合、クレジットコストは10倍です。 **/
    toDate?: number
    /** ソート方向。デフォルトはMR(最も関連性が高い)。その他のオプションはOF(古い順)とNF(新しい順)です。 **/
    direction?: 'MR' | 'OF' | 'NF'
    /** 事前計算ページネーション: 取得するページ。0から開始。すべてのコメント(最大250件)を取得するには-1を渡します。 **/
    page?: number
    /** フレキシブルページネーション: 何件のコメントを返すか? **/
    limit?: number
    /** フレキシブルページネーション: 各親に対して何件の子コメントを返すか? **/
    limitChildren?: number
    /** フレキシブルページネーション: 何件のコメントをスキップするか? **/
    skip?: number
    /** フレキシブルページネーション: 各親に対して何件の子コメントをスキップするか? **/
    skipChildren?: number
    /** ブロック済みおよびフラグ付きコメントを判定するため。 **/
    contextUserId?: string
    /** ブロック済みおよびフラグ付きコメントを判定するため。 **/
    anonUserId?: string
    /** 子コメントを取得するため。 **/
    parentId?: string
    /** ツリーとして取得するため。 **/
    asTree?: boolean
    /** ツリーのどこまでデータを返すか? 0は子なし。1は直接の子、など。 **/
    maxTreeDepth?: number
}
[inline-code-end]

### レスポンス

[inline-code-attrs-start title = 'コメントレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'missing-date' | 'unauthorized-page' | 'invalid-pagination-request' | 'invalid-limit' | 'invalid-limit-children' | 'invalid-skip' | 'invalid-skip-children' | 'invalid-max-tree-depth'
    /** 失敗時に含まれます。 **/
    reason?: string
    /** コメントです! **/
    comments: Comment[]
}
[inline-code-end]

### 役立つヒント

#### URL ID

おそらく`urlId`パラメータを付けて`Comment` APIを使用したいでしょう。利用可能な`urlId`値がどのようなものか確認するには、まず`Pages` APIを呼び出すことができます。

#### 匿名アクション

匿名コメントの場合、コメントの取得時、またフラグ付けやブロックの実行時に`anonUserId`を渡すことをお勧めします。

(!) 多くのアプリストアでは、ユーザーがログインしていなくても、表示できるユーザー作成コンテンツにフラグを付けられる必要があるため、これは必須です。これを行わないと、アプリが当該ストアから削除される可能性があります。

#### コメントが返されない場合

コメントが承認済みであり、スパムではないことを確認してください。