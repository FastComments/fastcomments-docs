```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

Pomocnicy SSO są dołączeni do pakietu (`package:fastcomments_dart/sso/...`).

Klient udostępnia trzy klasy API:

- `DefaultApi` - metody uwierzytelniane kluczem API, przeznaczone do użycia po stronie serwera.
- `PublicApi` - publiczne metody, które nie wymagają klucza API, bezpieczne dla przeglądarek i
  klientów mobilnych.
- `ModerationApi` - rozbudowany zestaw API do moderacji na żywo i szybkiej moderacji. Każda metoda `ModerationApi` przyjmuje parametr `sso` i może uwierzytelniać za pomocą SSO lub ciasteczka sesji FastComments.com.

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