Modifiez un sondage en place, en conservant ses décomptes de voix : changez la question, renommez une option, fermez ou rouvrez le sondage,
ou modifiez qui peut voir les votants. Les options sont identifiées par id - pour en ajouter, supprimer ou réordonner, envoyez la liste complète via PUT.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| commentId | string | Oui |  |
| commentPollPatch | CommentPollPatch | Non |  |

## Réponse

Retourne : [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.patchPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPatch = CommentPollPatch(question = "What's your favorite language?", choices = @["Nim", "Python", "Rust"], allowMultipleChoices = false)
)

if response.isSome:
  let savedPoll = response.get()
  echo "Poll saved with id: ", savedPoll.id
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]