## Parametri

| Nome | Tipo | Richiesto | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| urlId | string | Sì |  |
| id | string | Sì |  |
| sso | string | No |  |

## Risposta

Restituisce: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di deleteV2PageReact'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("blog/understanding-cpp20-concepts");
utility::string_t id = U("00010203-0405-0607-0809-0a0b0c0d0e0f");
boost::optional<utility::string_t> sso = utility::string_t(U("eyJKV1QiOiJIUzI1NiJ9.sso-token-value"));

api->deleteV2PageReact(tenantId, urlId, id, sso)
    .then([](std::shared_ptr<CreateV1PageReact> result) {
        std::wcout << U("Reazione della pagina eliminata con successo") << std::endl;
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& ex) {
            std::wcerr << U("Impossibile eliminare la reazione della pagina: ") << ex.what() << std::endl;
        }
    });
[inline-code-end]