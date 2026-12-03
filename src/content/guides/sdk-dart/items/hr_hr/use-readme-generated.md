```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO pomoćne funkcije uključene su u paket (`package:fastcomments_dart/sso/...`).

Klijent izlaže tri API klase:

- `DefaultApi` - metode autentificirane API ključem za upotrebu na strani poslužitelja.
- `PublicApi` - javne metode kojima nije potreban API ključ, sigurne za preglednik i
  mobilne klijente.
- `ModerationApi` - opsežan skup API-ja za moderaciju u stvarnom vremenu i brzu moderaciju. Svaka metoda `ModerationApi` prima `sso` parametar i može se autentificirati putem SSO-a ili FastComments.com kolačića sesije.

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