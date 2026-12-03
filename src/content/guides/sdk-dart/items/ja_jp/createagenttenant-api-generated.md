人間のサインアップなしで、AIエージェント用の新しいトライアルアカウントを作成します。この呼び出しにAPIキーは不要です。

レスポンスには、テナントID、REST APIおよびMCPサーバーに対して即座に使用可能なAPIキー、そしてクレームURLが含まれます。クレームURLは、あなたが作業対象としている人間に渡してください。FastCommentsにログインした状態でこのURLを開くと、そのアカウントがそのユーザーに紐付けられます。クレームされていないアカウントとそのキーは、作成から72時間後に削除されます。クレームされるまで、アカウントには標準のトライアル制限が適用されます。

## レスポンス

戻り値: `CreateAgentTenantResponse`

## 例

[inline-code-attrs-start title = 'createAgentTenant の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]