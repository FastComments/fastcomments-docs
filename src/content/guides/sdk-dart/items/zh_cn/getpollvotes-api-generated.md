单个投票背后的各项投票记录，按时间从旧到新排列。

投票属于某条评论，因此投票记录总是按单个投票读取 - 必须提供 commentId。这样可以确保每个查询都使用集合已有的索引。

遵循投票的隐私设置：匿名投票的投票记录无法读取（poll-anonymous），无论是通过此接口还是通过 id。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | query | 是 |  |
| voterId | string | query | 否 |  |
| optionId | string | query | 否 |  |
| skip | integer | query | 否 |  |

## 响应

返回：`GetPollVotesResponse`

## 示例

[inline-code-attrs-start title = 'getPollVotes 示例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO 配置 API 密钥授权：api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 如有需要，取消下方注释以设置 API 密钥的前缀（例如 Bearer）
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final voterId = voterId_example; // String | 
final optionId = optionId_example; // String | 
final skip = 56; // int | 

try {
    final result = api_instance.getPollVotes(tenantId, commentId, GetPollVotesOptions(voterId: voterId, optionId: optionId, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPollVotes: $e\n');
}
[inline-code-end]