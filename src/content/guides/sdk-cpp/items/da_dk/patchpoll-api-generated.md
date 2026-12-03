Rediger en afstemning på stedet, og bevar dens stemmetællinger: ændr spørgsmålet, omdøb en mulighed, luk eller genåbn den,
eller ændr, hvem der kan se vælgerne. Muligheder adresseres via id - for at tilføje, fjerne eller omstille dem, PUT den fulde liste.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |
| commentPollPatch | CommentPollPatch | Ja |  |

## Svar

Returnerer: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Eksempel

[inline-code-attrs-start title = 'patchPoll Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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