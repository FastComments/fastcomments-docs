Абонира URL към събитие за коментар (REST hook subscribe). Повторното абониране на същия URL за същото
събитие и домейн връща съществуващия абонамент. Доставките са подписани с HMAC, вижте ръководството за
webhooks; legacy `token` хедърът никога не се изпраща към API абонаменти.

## Параметри

| Име | Тип | Локация | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Отговор

Връща: `CreateWebhookResponse`

## Пример

[inline-code-attrs-start title = 'Пример за createWebhook'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// разкоментирайте по-долу, за да настроите префикс (напр. Bearer) за API ключа, ако е необходимо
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