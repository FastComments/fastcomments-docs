```yaml
dependencies:
  fastcomments_dart: ^4.0.0
```

SSO ヘルパーはパッケージに含まれています (`package:fastcomments_dart/sso/...`)。

クライアントは 3 つの API クラスを公開しています:

- `DefaultApi` - サーバーサイドで使用するための API キー認証メソッド。
- `PublicApi` - API キーが不要な公開メソッドで、ブラウザやモバイルクライアントでも安全に使用できます。
- `ModerationApi` - ライブおよび高速モデレーション API の充実したスイート。すべての `ModerationApi` メソッドは `sso` パラメーターを受け取り、SSO または FastComments.com のセッションクッキーで認証できます。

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