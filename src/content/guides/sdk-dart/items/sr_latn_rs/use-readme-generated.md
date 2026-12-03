```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO pomoćne funkcije su uključene u paket (`package:fastcomments_dart/sso/...`).

Klijent izlaže tri API klase:

- `DefaultApi` - metode autentifikovane API ključem za upotrebu na serverskoj strani.
- `PublicApi` - javne metode kojima nije potreban API ključ, bezbedne za pregledač i
  mobilne klijente.
- `ModerationApi` - opsežan skup API-ja za live i brzu moderaciju. Svaka metoda klase `ModerationApi` prima `sso` parametar i može se autentifikovati putem SSO-a ili FastComments.com session kolačića.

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