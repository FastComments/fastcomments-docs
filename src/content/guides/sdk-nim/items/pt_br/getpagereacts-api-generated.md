Contagens de reações personalizadas para uma página, opcionalmente com os usuários que reagiram.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| urlId | string | Sim |  |
| includeUserInfo | PageReactIncludeUserInfo | Não |  |

## Resposta

Retorna: [`Option[GetPageReactsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_reacts_api_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getPageReacts'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let pageReacts = response.get()
  echo "Page reacts retrieved successfully"
  echo httpResponse.status
else:
  echo "Failed to retrieve page reacts: ", httpResponse.status
[inline-code-end]