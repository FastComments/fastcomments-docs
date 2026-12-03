Πλήθος "μου αρέσει" για μια σελίδα, προαιρετικά μαζί με τους χρήστες που έκαναν like.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| urlId | string | Ναι |  |
| includeUserInfo | PageReactIncludeUserInfo | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Page likes retrieved:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("User: ") << (like.user ? like.user->name : U("Anonymous")) << std::endl;
            }
        } else {
            std::wcout << U("Failed to retrieve page likes") << std::endl;
        }
    })
    .wait();
[inline-code-end]