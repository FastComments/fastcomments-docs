Supprime un sondage de son commentaire, ainsi que tous les votes qui y ont été exprimés. Le commentaire lui-même reste inchangé.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| commentId | string | Oui |  |

## Réponse

Retourne : [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de deletePoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-8f3a2b"
)

if response.isSome:
  echo "Poll deleted successfully: ", response.get()
else:
  echo "Failed to delete poll, HTTP status: ", httpResponse.status
[inline-code-end]