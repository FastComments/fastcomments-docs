```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO yardımcıları pakete dahildir (`package:fastcomments_dart/sso/...`).

İstemci üç API sınıfı sunar:

- `DefaultApi` - Sunucu tarafı kullanım için API anahtarı ile kimlik doğrulayan metotlar.
- `PublicApi` - API anahtarı gerektirmeyen, tarayıcı ve mobil istemciler için güvenli genel metotlar.
- `ModerationApi` - Canlı ve hızlı moderasyon için kapsamlı bir API paketi. Her `ModerationApi` metodu bir `sso` parametresi alır ve SSO veya bir FastComments.com oturum çerezi ile kimlik doğrulayabilir.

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