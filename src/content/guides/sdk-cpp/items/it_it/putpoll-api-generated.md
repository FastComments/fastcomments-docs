Collega un sondaggio a un commento, o imposta lo stato completo del sondaggio che possiede già.

Le opzioni vengono abbinate per id: un'opzione inviata con l'id di un'opzione esistente conserva i suoi voti (e assume la
nuova etichetta e posizione), un'opzione inviata senza id viene aggiunta, e le opzioni esistenti omesse dall'elenco
vengono rimosse insieme ai voti espressi su di esse.

Non mantenere alcun id di opzione esistente su un sondaggio con voti li cancella tutti, quindi è necessario replaceVotes=true.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| commentId | string | Sì |  |
| commentPollPutInput | CommentPollPutInput | Sì |  |
| replaceVotes | bool | No |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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