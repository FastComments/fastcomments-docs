## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| id | string | 예 |  |
| sso | string | 아니요 |  |

## 응답

반환값: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## 예제

[inline-code-attrs-start title = 'deleteV2PageReact 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("blog/understanding-cpp20-concepts");
utility::string_t id = U("00010203-0405-0607-0809-0a0b0c0d0e0f");
boost::optional<utility::string_t> sso = utility::string_t(U("eyJKV1QiOiJIUzI1NiJ9.sso-token-value"));

api->deleteV2PageReact(tenantId, urlId, id, sso)
    .then([](std::shared_ptr<CreateV1PageReact> result) {
        std::wcout << U("페이지 반응이 성공적으로 삭제되었습니다") << std::endl;
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& ex) {
            std::wcerr << U("페이지 반응 삭제 실패: ") << ex.what() << std::endl;
        }
    });
[inline-code-end]