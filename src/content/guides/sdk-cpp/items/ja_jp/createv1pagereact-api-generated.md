## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| urlId | string | はい |  |
| options | const CreateV1PageReactOptions& | はい |  |

## レスポンス

戻り値: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## 例

[inline-code-attrs-start title = 'createV1PageReact の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

CreateV1PageReactOptions options;
options.reactionId = utility::string_t(U("thumbs-up"));
options.userDisplayName = utility::string_t(U("Jane Doe"));

api->createV1PageReact(tenantId, urlId, options)
    .then([](std::shared_ptr<CreateV1PageReact> result) {
        if (result->status == U("success")) {
            std::wcout << U("Reaction recorded: ") << result->reactionId->c_str() << std::endl;
        }
    })
    .wait();
[inline-code-end]