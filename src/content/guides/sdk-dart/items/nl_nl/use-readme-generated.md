```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO-helpers zijn inbegrepen in het pakket (`package:fastcomments_dart/sso/...`).

De client biedt drie API-klassen aan:

- `DefaultApi` - met API-sleutel geauthenticeerde methoden voor gebruik aan de serverzijde.
- `PublicApi` - openbare methoden die geen API-sleutel nodig hebben, veilig voor browser- en
  mobiele clients.
- `ModerationApi` - een uitgebreide suite van live en snelle moderatie-API's. Elke `ModerationApi`-methode heeft een `sso`-parameter en kan authenticeren via SSO of een FastComments.com-sessiecookie.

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