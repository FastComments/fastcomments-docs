## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| urlId | string | Sim |  |
| id | string | Sim |  |
| sso | string | Não |  |

## Resposta

Retorna: [`GetV2PageReactUsersResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetV2PageReactUsersResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getV2PageReactUsers'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
                    std::wcout << U("User ID: ") << user.getId() << std::endl;
                    std::wcout << U("Username: ") << user.getUsername() << std::endl;
                }
            }
        } catch (const std::exception& e) {
            std::cerr << U("Error: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]