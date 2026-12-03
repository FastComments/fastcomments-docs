Contagens de reações personalizadas para uma página, opcionalmente com os usuários que reagiram.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| urlId | string | Sim |  |
| includeUserInfo | PageReactIncludeUserInfo | Não |  |

## Resposta

Retorna: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageReactsAPIResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPageReacts'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

boost::optional<PageReactIncludeUserInfo> includeUserInfo = PageReactIncludeUserInfo::TRUE_;

api->getPageReacts(tenantId, urlId, includeUserInfo)
    .then([](std::shared_ptr<GetPageReactsAPIResponse> response) {
        if (response->status == U("success")) {
            auto reacts = response->getPageReactsResult;
            std::wcout << U("Reações da página carregadas, contagem: ") << reacts->reacts.size() << std::endl;
        } else {
            std::wcout << U("Falha ao carregar as reações da página") << std::endl;
        }
    })
    .wait();
[inline-code-end]