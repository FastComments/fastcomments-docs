Conteggi di reazioni personalizzati per una pagina, opzionalmente con gli utenti che hanno reagito.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| urlId | string | Sì |  |
| includeUserInfo | PageReactIncludeUserInfo | No |  |

## Risposta

Restituisce: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPageReacts'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

boost::optional<PageReactIncludeUserInfo> includeUserInfo = PageReactIncludeUserInfo::TRUE_;

api->getPageReacts(tenantId, urlId, includeUserInfo)
    .then([](std::shared_ptr<GetPageReactsAPIResponse> response) {
        if (response->status == U("success")) {
            auto reacts = response->getPageReactsResult;
            std::wcout << U("Reazioni della pagina caricate, conteggio: ") << reacts->reacts.size() << std::endl;
        } else {
            std::wcout << U("Impossibile caricare le reazioni della pagina") << std::endl;
        }
    })
    .wait();
[inline-code-end]