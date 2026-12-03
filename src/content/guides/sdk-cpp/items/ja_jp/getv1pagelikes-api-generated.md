## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| urlId | string | はい |  |
| options | const GetV1PageLikesOptions& | はい |  |

## レスポンス

戻り値: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV1PageLikes.h)

## 例

[inline-code-attrs-start title = 'getV1PageLikes の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
            utility::cout << U("Page likes retrieved successfully") << std::endl;
        } catch (const std::exception& e) {
            utility::cerr << U("Error: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    });
[inline-code-end]