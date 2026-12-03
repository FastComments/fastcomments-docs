Недавние комментарии в том же виде, в каком они используются при доставке вебхуков, для создания интеграций (например, пример данных для Zapier). Каждое событие доставляет один и тот же объект комментария, поэтому `event` должен быть только корректным.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| event | string | query | Нет |  |
| limit | number | query | Нет |  |

## Ответ

Возвращает: `GetWebhookSamplePayloadsResponse`

## Пример

[inline-code-attrs-start title = 'Пример getWebhookSamplePayloads'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Настройте авторизацию по API-ключу: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// раскомментируйте ниже, чтобы настроить префикс (например Bearer) для API-ключа, если необходимо
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final event = ; // WebhookEventName | 
final limit = 1.2; // double | 

try {
    final result = api_instance.getWebhookSamplePayloads(tenantId, GetWebhookSamplePayloadsOptions(event: event, limit: limit));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getWebhookSamplePayloads: $e\n');
}
[inline-code-end]