Attachez un sondage à un commentaire, ou définissez l'état complet du sondage qu'il possède déjà.

Les options sont associées par id : une option envoyée avec l'id d'une option existante conserve ses votes (et prend le
nouveau libellé et la nouvelle position), une option envoyée sans id est ajoutée, et les options existantes absentes de
la liste sont supprimées avec les votes qui leur ont été exprimés.

Ne conserver aucun id d'option existante sur un sondage ayant des votes supprime tous ces votes, ce qui nécessite donc replaceVotes=true.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| commentId | string | Oui |  |
| commentPollPutInput | CommentPollPutInput | Oui |  |
| replaceVotes | bool | Non |  |

## Réponse

Retourne : [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CommentPollPutInput pollInput;
pollInput.setAnswerId(U("answer-4821"));

api->putPoll(
    utility::string_t(U("my-tenant-123")),
    utility::string_t(U("comment-987654321")),
    pollInput,
    boost::optional<bool>(false)
).then([](pplx::task<std::shared_ptr<SavePollResponse>> task) {
    try {
        auto response = task.get();
        if (response->status == U("success")) {
            ucout << U("Poll vote saved successfully") << std::endl;
        }
    } catch (const std::exception& e) {
        ucout << U("Error: ") << e.what() << std::endl;
    }
});
[inline-code-end]