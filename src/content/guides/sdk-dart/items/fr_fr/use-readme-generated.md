```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

Des assistants SSO sont inclus dans le paquet (`package:fastcomments_dart/sso/...`).

Le client expose trois classes d'API :

- `DefaultApi` - méthodes authentifiées par clé d'API pour une utilisation côté serveur.
- `PublicApi` - méthodes publiques qui ne nécessitent aucune clé d'API, sans danger pour les navigateurs et les clients mobiles.
- `ModerationApi` - une suite étendue d'API de modération en direct et rapide. Chaque méthode de `ModerationApi` prend un paramètre `sso` et peut s'authentifier via SSO ou un cookie de session FastComments.com.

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