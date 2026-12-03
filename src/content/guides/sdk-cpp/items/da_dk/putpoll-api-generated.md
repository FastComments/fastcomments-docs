Vedhæft en afstemning til en kommentar, eller angiv den fulde tilstand for den afstemning, den allerede har.

Svar matches via id: et svar sendt med id'et for et eksisterende svar beholder sine stemmer (og får den
nye label og position), et svar sendt uden id tilføjes, og eksisterende svar, der er udeladt af listen,
fjernes sammen med de afgivne stemmer på dem.

Hvis man beholder ingen eksisterende svar-id'er på en afstemning med stemmer, slettes alle stemmerne, så det kræver replaceVotes=true.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| commentPollPutInput | CommentPollPutInput | Ja |  |
| replaceVotes | bool | Nej |  |

## Svar

Returnerer: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Eksempel

[inline-code-attrs-start title = 'putPoll Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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
            ucout << U("Afstemningsstemme gemt med succes") << std::endl;
        }
    } catch (const std::exception& e) {
        ucout << U("Fejl: ") << e.what() << std::endl;
    }
});
[inline-code-end]