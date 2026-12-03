Modifica un sondaggio sul posto, mantenendo i suoi conteggi: cambia la domanda, rinomina un'opzione, chiudilo o riaprilo,
o cambia chi può vedere gli elettori. Le opzioni sono identificate tramite id - per aggiungerle, rimuoverle o riordinarle, esegui una PUT dell'intero elenco.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | Sì |  |
| commentPollPatch | CommentPollPatch | Sì |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Poll updated successfully") << std::endl;
    } else {
        ucout << U("Failed to update poll") << std::endl;
    }
});
[inline-code-end]