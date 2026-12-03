ページのいいね数、およびオプションでそれをいいねしたユーザーを取得します。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| urlId | string | はい |  |
| includeUserInfo | PageReactIncludeUserInfo | いいえ |  |

## レスポンス

戻り値: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## 例

[inline-code-attrs-start title = 'getPageLikes の例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("ページのいいねを取得しました:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("ユーザー: ") << (like.user ? like.user->name : U("匿名")) << std::endl;
            }
        } else {
            std::wcout << U("ページのいいねの取得に失敗しました") << std::endl;
        }
    })
    .wait();
[inline-code-end]