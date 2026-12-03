```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO помощниците са включени в пакета (`package:fastcomments_dart/sso/...`).

Клиентът предоставя три API класа:

- `DefaultApi` - методи, удостоверяващи се с API ключ, за употреба от страна на сървъра.
- `PublicApi` - публични методи, които не изискват API ключ и са безопасни за браузърни и мобилни клиенти.
- `ModerationApi` - обширен набор от API за жива и бърза модерация. Всеки метод на `ModerationApi` приема параметър `sso` и може да се удостовери чрез SSO или чрез сесиен бисквитка на FastComments.com.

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