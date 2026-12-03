将投票附加到评论，或设置其已有投票的完整状态。

选项通过 id 进行匹配：发送带有现有选项 id 的选项会保留其投票（并采用新的标签和位置），发送不带 id 的选项会被添加，而列表中未包含的现有选项将连同其投票一起被删除。

在有投票的投票中不保留任何现有选项 id 会删除所有投票，因此需要 replaceVotes=true。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| commentId | string | 是 |  |
| commentPollPutInput | CommentPollPutInput | 否 |  |
| replaceVotes | bool | 否 |  |

## 响应

返回：[`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## 示例

[inline-code-attrs-start title = 'putPoll 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]