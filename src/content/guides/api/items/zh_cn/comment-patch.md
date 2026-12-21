[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 端点提供更新单条评论的能力。

注意事项：

- 如有需要，此 API 可以“实时”更新评论组件（这会将基础 `creditsCost` 从 `1` 增加到 `2`）。
  - 这可以使评论在页面之间的迁移“实时”进行（更改 `urlId`）。
  - 迁移会额外消耗 `2` 个积分，因为页面是预先计算的，这会占用大量 CPU 资源。
- 与创建 API 不同，即使提供了电子邮件，此 API 也不会自动在我们的系统中创建用户对象。
- 通过此 API 更新的评论仍可根据需要进行垃圾评论检查。
- 如果通过自定义规则管理页面配置了诸如最大评论长度之类的配置，这些配置也将在此处生效。
- 要允许用户更新其评论文本，您只需在请求体中指定 `comment`。我们将自动生成相应的 `commentHTML`。
  - 如果您同时定义了 `comment` 和 `commentHTML`，我们将不会自动生成 HTML。
  - 如果用户在新文本中添加了提及或话题标签，其处理方式仍与 `POST` API 相同。
- 在更新评论的 `commenterEmail` 时，最好同时指定 `userId`。否则，您必须确保拥有此电子邮件的用户属于您的租户，否则请求将失败。
- 如果目标评论已被锁定（`isLocked: true`），请求将被拒绝并返回 `code: 'locked'`。请先解锁评论，更新后再根据需要重新锁定。


[inline-code-attrs-start title = '最小评论 PATCH cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = '评论 PATCH 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** 执行更新的用户。如有需要，可用于检查其是否有权编辑该评论。  **/
    contextUserId?: string
	/** 是否检查新评论是否疑似垃圾评论？  **/
    doSpamCheck?: 'true' | 'false'
	/** 对于使用相同 urlId 查看评论组件实例的用户，该评论是否应“实时”显示。注意：积分消耗从 1 翻倍至 2。 **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = '评论 PATCH 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** 失败时包含。 **/
    reason?: string
}
[inline-code-end]