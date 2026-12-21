[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

このAPIは、`skip`、`limit`、`before`、`after` パラメータによるページネーションを使用します。AuditLogはデフォルトで `1000` 件ずつページ単位で返され、`limit` の最大値は `10000` です。結果は `when` と `id` で並べ替えられます。このエンドポイントは通常、対話的にページをめくるのではなく履歴を一括取得するために使用されるため、ページサイズは大きくなっています。

返されるログ `100` 件ごとにクレジットコスト `1` がかかります。

デフォルトでは、**新しい項目が先頭**のリストが返されます。このため、`skip=0` からポーリングを開始し、最後に消費したレコードが見つかるまでページ送りすることができます。

あるいは、古いものから新しいもの順に並べ替えて、レコードがなくなるまでページ送りすることもできます。

並べ替えは、`order` を `ASC` または `DESC` のいずれかに設定することで行えます。デフォルトは `DESC` です。

日付による絞り込みは、ミリ秒単位のタイムスタンプを `before` と `after` に指定することで可能です。`before` と `after` は境界値を含まない(排他的)であり、どちらか一方だけを使用することもできます。

## 特定の人物に何が起きたかを調べる

すべてのイベントには、実行者(`username`、`userId`、`ip`)と、別途、対象となったオブジェクトの情報が記録されます。`targetLabel` はそのオブジェクトの人間が読めるラベル(例: `jsmith (jsmith@example.com)`)で、`targetId` はそのIDです。人物の名前やメールアドレスは分かっているがIDは分からない場合は、`target` を使用してラベルの大文字小文字を区別しない部分一致検索を行えます。

削除イベントではイベント発生時点のラベルが記録されるため、元のレコードが削除された後でも、削除されたユーザーやモデレーターを特定できます。

## 管理対象テナント

お使いのテナントが他のテナントを管理している場合、`includeManagedTenants=true` を設定すると、自分のテナントと管理下にあるすべてのテナントのイベントを1つのレスポンスで取得できます。返される各ログの `tenantId` により、どのテナントからのイベントかを判別できます。

[inline-code-attrs-start title = 'AuditLog cURL例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'AuditLogリクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** 最大10000。デフォルトは1000。 **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** このユーザー名によって実行されたイベントのみ。 **/
    username?: string
    /** このIPアドレスからのイベントのみ。 **/
    ip?: string
    /** このタイプのイベントのみ。 **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** このリソース(例: User、Moderator)のイベントのみ。 **/
    resourceName?: string
    /** 影響を受けたオブジェクトがこのIDを持つイベントのみ。 **/
    targetId?: string
    /** 影響を受けたオブジェクトのラベルに対する大文字小文字を区別しない部分一致。 **/
    target?: string
    /** このテナントが管理するテナントのイベントも返す。 **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'AuditLogレスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれる。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** 失敗時に含まれる。 **/
    reason?: string
    /** ログ本体。 **/
    auditLogs: AuditLog[]
}
[inline-code-end]