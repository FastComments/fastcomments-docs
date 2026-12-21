[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

此 API 端点提供创建评论的功能。

常见用例包括自定义 UI、集成或导入。

注意事项：

- 如果需要，此 API 可以“实时”更新评论组件（这会将 `creditsCost` 从 `1` 增加到 `2`）。
- 如果提供了电子邮件，此 API 将自动在我们的系统中创建用户对象。
- 尝试保存两条电子邮件不同但用户名相同的评论时，第二条评论会报错。
- 如果您指定了 `parentId`，且子评论的 `notificationSentForParent` 为 false，**我们将为父评论发送通知**。此操作每小时执行一次（我们将通知批量处理，以减少发送的电子邮件数量）。
- 如果您希望在创建用户时发送欢迎邮件，或发送评论验证邮件，请在查询参数中将 `sendEmails` 设置为 `true`。
- 通过此 API 创建的评论会显示在管理应用的 Analytics 和 Moderation 页面中。
- 如果该设置已开启，评论者姓名和评论文本中的“敏感词”仍会被屏蔽。
- 如有需要，通过此 API 创建的评论仍可进行垃圾评论检查。
- 如果通过 Customization Rule 管理页面配置了诸如最大评论长度之类的配置，这些配置也将在此处生效。

提交后能在评论组件中显示所需的最少数据如下：

[inline-code-attrs-start title = '最少评论 POST cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

更贴近实际的请求可能如下所示：

[inline-code-attrs-start title = '评论 POST cURL 示例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = '评论 POST 请求结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** 该评论是否应对查看具有相同 urlId 的评论组件实例的用户“实时”显示。注意：信用点消耗从 1 翻倍至 2。 **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = '评论 POST 响应结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** 失败时包含。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** 失败时包含。 **/
    reason?: string
    /** 创建的评论。 **/
    comment?: Comment
    /** 关联的用户，可能已存在，也可能不存在。 **/
    user?: User
}
[inline-code-end]