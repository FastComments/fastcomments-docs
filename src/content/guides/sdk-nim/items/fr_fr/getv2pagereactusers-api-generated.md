## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| urlId | string | Oui |  |
| id | string | Non |  |
| sso | string = "" | Non |  |

## Réponse

Retourne : [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple getV2PageReactUsers'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "Utilisateurs des réactions de la page récupérés avec succès"
else:
  echo "Échec de la récupération des utilisateurs des réactions de la page : ", httpResponse.status
[inline-code-end]