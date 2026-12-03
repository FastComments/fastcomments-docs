自定义页面的反应计数，可选包含做出反应的用户。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| includeUserInfo | PageReactIncludeUserInfo | 否 |  |

## 响应

返回：[`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## 示例

[inline-code-attrs-start title = 'getPageReacts 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

boost::optional<PageReactIncludeUserInfo> includeUserInfo = PageReactIncludeUserInfo::TRUE_;

api->getPageReacts(tenantId, urlId, includeUserInfo)
    .then([](std::shared_ptr<GetPageReactsAPIResponse> response) {
        if (response->status == U("success")) {
            auto reacts = response->getPageReactsResult;
            std::wcout << U("Loaded page reacts, count: ") << reacts->reacts.size() << std::endl;
        } else {
            std::wcout << U("Failed to load page reacts") << std::endl;
        }
    })
    .wait();
[inline-code-end]