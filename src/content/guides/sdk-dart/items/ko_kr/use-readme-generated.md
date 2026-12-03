```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO 헬퍼가 패키지에 포함되어 있습니다 (`package:fastcomments_dart/sso/...`).

클라이언트는 세 가지 API 클래스를 제공합니다:

- `DefaultApi` - 서버 측 사용을 위한 API 키 인증 방식의 메서드입니다.
- `PublicApi` - API 키가 필요 없는 공개 메서드로, 브라우저 및 모바일 클라이언트에서 안전하게 사용할 수 있습니다.
- `ModerationApi` - 실시간 및 빠른 검토(moderation) API를 폭넓게 제공하는 스위트입니다. 모든 `ModerationApi` 메서드는 `sso` 매개변수를 받으며, SSO 또는 FastComments.com 세션 쿠키를 통해 인증할 수 있습니다.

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