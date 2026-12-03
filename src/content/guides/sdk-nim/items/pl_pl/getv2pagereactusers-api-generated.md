## Parametry

| Nazwa | Typ | Wymagane | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| urlId | string | Tak |  |
| id | string | Nie |  |
| sso | string = "" | Nie |  |

## Odpowiedź

Zwraca: [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład getV2PageReactUsers'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "Pomyślnie pobrano użytkowników reakcji strony"
else:
  echo "Nie udało się pobrać użytkowników reakcji strony: ", httpResponse.status
[inline-code-end]