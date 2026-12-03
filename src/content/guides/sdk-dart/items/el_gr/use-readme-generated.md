```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

Οι βοηθητικές συναρτήσεις SSO περιλαμβάνονται στο πακέτο (`package:fastcomments_dart/sso/...`).

Ο client εκθέτει τρεις κλάσεις API:

- `DefaultApi` - μέθοδοι με αυθεντικοποίηση μέσω API key για χρήση από τον server.
- `PublicApi` - δημόσιες μέθοδοι που δεν απαιτούν API key, ασφαλείς για browser και mobile clients.
- `ModerationApi` - ένα εκτενές σύνολο live και fast moderation APIs. Κάθε μέθοδος του `ModerationApi` δέχεται μια παράμετρο `sso` και μπορεί να αυθεντικοποιηθεί μέσω SSO ή μέσω session cookie του FastComments.com.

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