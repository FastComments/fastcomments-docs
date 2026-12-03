Priložite anketu komentaru ili postavite kompletno stanje ankete koju već ima.

Opcije se podudaraju po id: opcija poslata sa id-jem postojeće opcije zadržava svoje glasove (i preuzima novu oznaku i poziciju), opcija poslata bez id-ja se dodaje, a postojeće opcije koje nisu uključene u listu se uklanjaju zajedno sa glasovima datim na njima.

Ako na anketi koja ima glasove ne zadržite nijedan id postojeće opcije, svi glasovi se brišu, pa tada treba replaceVotes=true.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPutInput | CommentPollPutInput | Da |  |
| replaceVotes | bool | Ne |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Primer

[inline-code-attrs-start title = 'putPoll Primer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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