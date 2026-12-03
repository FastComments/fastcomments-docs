```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO-hjælpere er inkluderet i pakken (`package:fastcomments_dart/sso/...`).

Klienten eksponerer tre API-klasser:

- `DefaultApi` - API-nøgle-godkendte metoder til brug på serversiden.
- `PublicApi` - offentlige metoder, der ikke kræver en API-nøgle, sikre for browser- og mobilklienter.
- `ModerationApi` - en omfattende pakke af live- og hurtige moderations-API'er. Hver `ModerationApi`-metode tager en `sso`-parameter og kan autentificeres via SSO eller en FastComments.com-session-cookie.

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