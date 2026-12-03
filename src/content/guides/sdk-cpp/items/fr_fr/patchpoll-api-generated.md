Modifiez un sondage en place, en conservant ses décomptes de voix : changez la question, renommez une option, fermez ou rouvrez le sondage,
ou changez qui peut voir les votants. Les options sont adressées par id - pour les ajouter, supprimer ou réordonner, envoyez la liste complète via PUT.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| commentId | string | Oui |  |
| commentPollPatch | CommentPollPatch | Oui |  |

## Réponse

Retourne : [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple de patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Sondage mis à jour avec succès") << std::endl;
    } else {
        ucout << U("Échec de la mise à jour du sondage") << std::endl;
    }
});
[inline-code-end]