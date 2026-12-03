```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO помоћници су укључени у пакет (`package:fastcomments_dart/sso/...`).

Клијент излаже три API класе:

- `DefaultApi` - методи аутентификовани API кључем за употребу на серверу.
- `PublicApi` - јавни методи којима није потребан API кључ, безбедни за прегледач и
  мобилне клијенте.
- `ModerationApi` - опсежан скуп API-ја за живу и брзу модерацију. Сваки метод класе `ModerationApi` прихвата параметар `sso` и може се аутентификовати путем SSO-а или колачића сесије FastComments.com.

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