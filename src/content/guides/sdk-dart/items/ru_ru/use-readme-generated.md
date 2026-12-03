```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

В пакет включены вспомогательные функции SSO (`package:fastcomments_dart/sso/...`).

Клиент предоставляет три класса API:

- `DefaultApi` - методы с аутентификацией по API-ключу для использования на стороне сервера.
- `PublicApi` - публичные методы, не требующие API-ключа, безопасные для браузерных и мобильных клиентов.
- `ModerationApi` - обширный набор API для живой и быстрой модерации. Каждый метод `ModerationApi` принимает параметр `sso` и может аутентифицироваться через SSO или cookie сессии FastComments.com.

```dart
import 'package:fastcomments_dart/api.dart';

final api = PublicApi(ApiClient(basePath: 'https://fastcomments.com'));
final comments = await api.getCommentsPublic('YOUR_TENANT_ID', 'YOUR_URL_ID');
```

```dart
import 'package:fastcomments_dart/api.dart';

final publicApi = PublicApi(ApiClient(basePath: 'https://fastcomments.com'));
final feedPosts = await publicApi.getFeedPostsPublic('YOUR_TENANT_ID');
```

```dart
import 'package:fastcomments_dart/api.dart';

final moderation = ModerationApi(ApiClient(basePath: 'https://fastcomments.com'));
final result = await moderation.getApiComments(
  GetApiCommentsOptions(sso: 'SSO_TOKEN'),
);
```