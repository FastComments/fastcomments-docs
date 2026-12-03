## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| urlId | string | Sì |  |
| sso | string | No |  |

## Risposta

Restituisce: [`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di deleteV1PageReact'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("my-blog-post");
boost::optional<utility::string_t> sso = utility::string_t(U("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.example-token"));

api->deleteV1PageReact(tenantId, urlId, sso)
    .then([](std::shared_ptr<CreateV1PageReact> result) {
        if (result) {
            std::wcout << U("Reazione alla pagina eliminata con successo") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            std::cerr << "Errore durante l'eliminazione della reazione alla pagina: " << e.what() << std::endl;
        }
    });
[inline-code-end]