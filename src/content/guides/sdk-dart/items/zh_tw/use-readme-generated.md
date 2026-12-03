```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO 輔助工具已包含在此套件中（`package:fastcomments_dart/sso/...`）。

此客戶端提供三個 API 類別：

- `DefaultApi` - 以 API 金鑰驗證的方法，適用於伺服器端使用。
- `PublicApi` - 無需 API 金鑰的公開方法，可安全地在瀏覽器與行動裝置客戶端使用。
- `ModerationApi` - 一套廣泛的即時與快速審核 API。每個 `ModerationApi` 方法都接受一個 `sso` 參數，並可透過 SSO 或 FastComments.com 的 session cookie 進行驗證。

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