```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

Gli helper SSO sono inclusi nel pacchetto (`package:fastcomments_dart/sso/...`).

Il client espone tre classi API:

- `DefaultApi` - metodi autenticati tramite API key per l'uso lato server.
- `PublicApi` - metodi pubblici che non richiedono API key, sicuri per client browser e mobile.
- `ModerationApi` - un'ampia suite di API di moderazione live e veloce. Ogni metodo di `ModerationApi` accetta un parametro `sso` e può autenticarsi tramite SSO o un cookie di sessione FastComments.com.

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