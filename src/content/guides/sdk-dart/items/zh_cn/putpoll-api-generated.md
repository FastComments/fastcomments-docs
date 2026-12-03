将投票附加到评论，或设置其已有投票的完整状态。

选项通过 id 进行匹配：发送带有现有选项 id 的选项会保留其投票数（并采用新的标签和位置），发送不带 id 的选项会被添加，而列表中未包含的现有选项将连同其投票数一起被删除。

如果已投票的投票中不保留任何现有选项 id，则会删除所有投票，因此需要设置 replaceVotes=true。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |
| replaceVotes | boolean | query | 否 |  |

## 响应

返回：`SavePollResponse`

## 示例

[inline-code-attrs-start title = 'putPoll 示例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO 配置 API 密钥授权：api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 如有需要，取消下方注释以设置 API 密钥的前缀（例如 Bearer）
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPutInput = CommentPollPutInput(); // CommentPollPutInput | 
final replaceVotes = true; // bool | 

try {
    final result = api_instance.putPoll(tenantId, commentId, commentPollPutInput, replaceVotes);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->putPoll: $e\n');
}
[inline-code-end]