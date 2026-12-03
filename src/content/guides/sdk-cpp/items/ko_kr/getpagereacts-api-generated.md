페이지의 사용자 지정 반응 수를 조회하며, 선택적으로 반응한 사용자 정보를 포함할 수 있습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| includeUserInfo | PageReactIncludeUserInfo | 아니요 |  |

## 응답

반환값: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## 예제

[inline-code-attrs-start title = 'getPageReacts 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

boost::optional<PageReactIncludeUserInfo> includeUserInfo = PageReactIncludeUserInfo::TRUE_;

api->getPageReacts(tenantId, urlId, includeUserInfo)
    .then([](std::shared_ptr<GetPageReactsAPIResponse> response) {
        if (response->status == U("success")) {
            auto reacts = response->getPageReactsResult;
            std::wcout << U("페이지 반응을 불러왔습니다, 개수: ") << reacts->reacts.size() << std::endl;
        } else {
            std::wcout << U("페이지 반응을 불러오지 못했습니다") << std::endl;
        }
    })
    .wait();
[inline-code-end]