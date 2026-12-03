```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

该软件包中包含 SSO 辅助工具（`package:fastcomments_dart/sso/...`）。

该客户端提供三个 API 类：

- `DefaultApi` - 基于 API 密钥认证的方法，适用于服务器端使用。
- `PublicApi` - 无需 API 密钥的公开方法，可安全用于浏览器和移动客户端。
- `ModerationApi` - 一套全面的实时和快速审核 API。每个 `ModerationApi` 方法都接受一个 `sso` 参数，并可通过 SSO 或 FastComments.com 会话 cookie 进行认证。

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