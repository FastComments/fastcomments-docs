Uredite anketo na mestu, pri čemer ohranite njenih števec: spremenite vprašanje, preimenujte možnost, jo zaprite ali ponovno odprite,
ali spremenite, kdo lahko vidi volivce. Možnosti so naslovljene z id - za dodajanje, odstranjevanje ali preurejanje jih PUT s celotnim seznamom.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| commentPollPatch | CommentPollPatch | Da |  |

## Odgovor

Vrne: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Anketa je bila uspešno posodobljena") << std::endl;
    } else {
        ucout << U("Posodobitev ankete ni uspela") << std::endl;
    }
});
[inline-code-end]