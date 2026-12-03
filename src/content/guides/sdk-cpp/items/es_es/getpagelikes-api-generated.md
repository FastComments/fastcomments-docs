Recuento de "me gusta" de una página, opcionalmente con los usuarios que le dieron "me gusta".

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| urlId | string | Sí |  |
| includeUserInfo | PageReactIncludeUserInfo | No |  |

## Respuesta

Devuelve: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPageLikesAPIResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getPageLikes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("https://example.com/blog/my-post");

api->getPageLikes(tenantId, urlId, boost::optional<PageReactIncludeUserInfo>(PageReactIncludeUserInfo::ALL))
    .then([](std::shared_ptr<GetPageLikesAPIResponse> response) {
        if (response->status == U("success")) {
            std::wcout << U("Me gusta de la página obtenidos:") << std::endl;
            for (const auto& like : response->likes) {
                std::wcout << U("Usuario: ") << (like.user ? like.user->name : U("Anónimo")) << std::endl;
            }
        } else {
            std::wcout << U("Error al obtener los me gusta de la página") << std::endl;
        }
    })
    .wait();
[inline-code-end]