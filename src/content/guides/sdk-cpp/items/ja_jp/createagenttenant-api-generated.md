人間のサインアップなしで、AIエージェント用の新しいトライアルアカウントを作成します。この呼び出しにAPIキーは不要です。

レスポンスには、テナントID、REST APIおよびMCPサーバーに対して即座に使用可能なAPIキー、そしてクレームURLが含まれます。クレームURLは、あなたが作業している人間に渡してください:FastCommentsにログインした状態でそのURLを開くと、アカウントがその人に紐付けられます。未クレームのアカウントとそのキーは、作成から72時間後に削除されます。クレームされるまで、アカウントには標準のトライアル制限が適用されます。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | はい |  |

## レスポンス

戻り値: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## 例

[inline-code-attrs-start title = 'createAgentTenant の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **注意:** 上記のレスポンスのミューテーター/アクセッサー名(例: `getTenantId`)は、生成されたSDKによって異なる場合があります。お手元の `CreateAgentTenantResponse` クラス定義でご確認ください。
[inline-code-end]