Підписує URL на подію коментаря (REST hook subscribe). Повторна підписка того самого URL на ту саму подію та домен повертає наявну підписку. Доставки підписуються HMAC, див. посібник із webhooks; застарілий заголовок `token` ніколи не надсилається до API-підписок.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |

## Відповідь

Повертає: `CreateWebhookResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад createWebhook'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createWebhookParams = CreateWebhookParams(); // CreateWebhookParams | 

try {
    final result = api_instance.createWebhook(tenantId, createWebhookParams);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createWebhook: $e\n');
}
[inline-code-end]