Custom react counts for a page, optionally with the users who reacted.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| urlId | string | Yes |  |
| includeUserInfo | PageReactIncludeUserInfo | No |  |

## Response

Returns: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## Example

[inline-code-attrs-start title = 'getPageReacts Example'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
