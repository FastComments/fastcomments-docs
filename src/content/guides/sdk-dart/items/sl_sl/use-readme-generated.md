```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

Pomožne funkcije za SSO so vključene v paket (`package:fastcomments_dart/sso/...`).

Odjemalec izpostavlja tri razrede API:

- `DefaultApi` - metode, overjene z API ključem, za uporabo na strežniški strani.
- `PublicApi` - javne metode, ki ne potrebujejo API ključa in so varne za brskalniške in mobilne odjemalce.
- `ModerationApi` - obsežen nabor API-jev za živerno in hitro moderiranje. Vsaka metoda `ModerationApi` sprejme parameter `sso` in se lahko overi prek SSO ali piškotka seje FastComments.com.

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