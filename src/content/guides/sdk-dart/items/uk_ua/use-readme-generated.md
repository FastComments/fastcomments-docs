```yaml
залежності:
  fastcomments_dart: ^4.0.0
```

Помічники SSO включені до пакета (`package:fastcomments_dart/sso/...`).

Клієнт надає три класи API:

- `DefaultApi` - методи з автентифікацією за API-ключем для використання на стороні сервера.
- `PublicApi` - публічні методи, які не потребують API-ключа та є безпечними для браузерних і мобільних клієнтів.
- `ModerationApi` - розширений набір API для живої та швидкої модерації. Кожен метод `ModerationApi` приймає параметр `sso` і може автентифікуватися через SSO або cookie сесії FastComments.com.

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