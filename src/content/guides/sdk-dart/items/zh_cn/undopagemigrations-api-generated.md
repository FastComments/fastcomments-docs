将一个批处理任务加入队列，该任务会以从新到旧的顺序撤销某个 migrate-pages 任务的每一次迁移。此功能可用 90 天。
迁移后发生变更的记录将保持不变，因此之后的编辑永远不会被覆盖。
轮询 GET /api/v1/batch-jobs/{batchJobId} 以获取已恢复/已跳过的计数。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| undoId | string | path | 是 |  |

## 响应

返回：`QueuePageMigrationJobAPIResponse`

## 示例

[inline-code-attrs-start title = 'undoPageMigrations 示例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO 配置 API 密钥授权：api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 如有需要，取消下方注释以设置 API 密钥的前缀（例如 Bearer）
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final undoId = undoId_example; // String | 

try {
    final result = api_instance.undoPageMigrations(tenantId, undoId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->undoPageMigrations: $e\n');
}
[inline-code-end]