## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| id | string | Ja |  |
| sso | string | Nej |  |

## Svar

Returnerer: [`GetV2PageReactUsersResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV2PageReactUsersResponse.h)

## Eksempel

[inline-code-attrs-start title = 'getV2PageReactUsers Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://myblog.com/posts/react-getting-started");
utility::string_t id = U("comment-987654321");
boost::optional<utility::string_t> sso = utility::string_t(U("verified:sso:token-abc123"));

api->getV2PageReactUsers(tenantId, urlId, id, sso)
    .then([](pplx::task<std::shared_ptr<GetV2PageReactUsersResponse>> task) {
        try {
            auto response = task.get();
            if (response->getStatus() == GetV2PageReactUsersResponse::SUCCESS) {
                for (const auto& user : response->getUsers()) {
                    std::wcout << U("Bruger-ID: ") << user.getId() << std::endl;
                    std::wcout << U("Brugernavn: ") << user.getUsername() << std::endl;
                }
            }
        } catch (const std::exception& e) {
            std::cerr << U("Fejl: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]