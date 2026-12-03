Pripnite anketo k komentarju ali nastavite celotno stanje ankete, ki jo že ima.

Možnosti se ujemajo po id: možnost, poslana z id obstoječe možnosti, obdrži svoje glasove (in prevzame
novo oznako ter položaj), možnost, poslana brez id, se doda, obstoječe možnosti, ki jih ni na seznamu, pa se
odstranijo skupaj z oddanimi glasovi.

Če na anketi z glasovi ne obdržite nobenega obstoječega id-ja možnosti, se vsi glasovi izbrišejo, zato je potreben replaceVotes=true.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPutInput | CommentPollPutInput | Da |  |
| replaceVotes | bool | Ne |  |

## Odgovor

Vrne: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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