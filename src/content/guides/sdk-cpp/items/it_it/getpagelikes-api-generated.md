Conteggio dei "mi piace" per una pagina, opzionalmente con gli utenti che hanno messo mi piace.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| urlId | string | Sì |  |
| includeUserInfo | PageReactIncludeUserInfo | No |  |

## Risposta

Restituisce: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Mi piace della pagina recuperati:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Utente: ") << (like.user ? like.user->name : U("Anonimo")) << std::endl;
            }
        } else {
            std::wcout << U("Impossibile recuperare i mi piace della pagina") << std::endl;
        }
    })
    .wait();
[inline-code-end]