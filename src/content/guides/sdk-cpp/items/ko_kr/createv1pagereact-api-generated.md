## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| options | const CreateV1PageReactOptions& | 예 |  |

## 응답

반환값: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## 예제

[inline-code-attrs-start title = 'createV1PageReact 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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