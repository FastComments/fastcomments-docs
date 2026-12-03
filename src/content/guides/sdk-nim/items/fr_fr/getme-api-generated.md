Identifie les identifiants utilisés : le tenant auquel ils appartiennent et, pour les jetons OAuth, l'utilisateur qui les a autorisés.
Les intégrations utilisent cela pour tester une connexion et l'étiqueter.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |

## Réponse

Retourne : [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple getMe'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getMe(
  tenantId = "my-tenant-123"
)

if response.isSome:
  let me = response.get()
  echo "Current user: ", me
else:
  echo "Failed to fetch user info: ", httpResponse.status
[inline-code-end]