Contagem de curtidas de uma página, opcionalmente com os usuários que curtiram.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| urlId | string | Sim |  |
| includeUserInfo | PageReactIncludeUserInfo | Não |  |

## Resposta

Retorna: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Curtidas da página recuperadas:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Usuário: ") << (like.user ? like.user->name : U("Anônimo")) << std::endl;
            }
        } else {
            std::wcout << U("Falha ao recuperar as curtidas da página") << std::endl;
        }
    })
    .wait();
[inline-code-end]