租户的批量任务（导入、导出、页面迁移等），按最新优先排列。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 仅返回此类型的任务，例如 migrate-pages。 |
| status | string | query | 否 | 仅返回处于此状态的任务：requested、running、success 或 failed。 |
| skip | integer | query | 否 | 跳过多少个任务，用于分页。 |

## 响应

返回：`GetBatchJobsAPIResponse`

## 示例

[inline-code-attrs-start title = 'getBatchJobs 示例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO 配置 API 密钥授权：api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 如有需要，取消下面的注释以设置 API 密钥的前缀（例如 Bearer）
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | 仅返回此类型的任务，例如 migrate-pages。
final status = status_example; // String | 仅返回处于此状态的任务：requested、running、success 或 failed。
final skip = 56; // int | 跳过多少个任务，用于分页。

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]