Priložite anketu komentaru ili postavite cijelo stanje ankete koju već ima.

Opcije se usklađuju prema id-u: opcija poslana s id-em postojeće opcije zadržava svoje glasove (i preuzima novu oznaku i poziciju), opcija poslana bez id-a dodaje se, a postojeće opcije izostavljene iz popisa uklanjaju se zajedno s glasovima danima na njima.

Ako se na anketi koja ima glasove ne zadrži nijedan id postojeće opcije, svi se glasovi brišu, pa za to treba replaceVotes=true.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPutInput | CommentPollPutInput | Da |  |
| replaceVotes | bool | Ne |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Primjer

[inline-code-attrs-start title = 'putPoll primjer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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