## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| options | const GetV1PageLikesOptions& | 예 |  |

## 응답

반환값: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV1PageLikes.h)

## 예제

[inline-code-attrs-start title = 'getV1PageLikes 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://mysite.com/blog/my-article");

GetV1PageLikesOptions options;
options.page = boost::optional<int>(1);
options.itemsPerPage = boost::optional<int>(25);

api->getV1PageLikes(tenantId, urlId, options)
    .then([](pplx::task<std::shared_ptr<GetV1PageLikes>> task) {
        try {
            auto result = task.get();
            utility::cout << U("페이지 좋아요를 성공적으로 가져왔습니다") << std::endl;
        } catch (const std::exception& e) {
            utility::cerr << U("오류: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    });
[inline-code-end]