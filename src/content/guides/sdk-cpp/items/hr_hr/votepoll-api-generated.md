## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |
| votePollBody | VotePollBody | Da |  |
| options | const VotePollOptions& | Da |  |

## Odgovor

Vraća: [`VotePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/VotePollResponse.h)

## Primjer

[inline-code-attrs-start title = 'votePoll primjer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
VotePollBody votePollBody;
votePollBody.setVote(1);

VotePollOptions options;
options.setIpHash(L"a1b2c3d4e5f6");

api->votePoll(
    utility::string_t(UT("my-tenant-123")),
    utility::string_t(UT("comment-8f3a2b1c")),
    votePollBody,
    options
).then([](std::shared_ptr<VotePollResponse> response) {
    ucout << UT("Poll vote recorded, new totals: ") << response->toString() << std::endl;
});
[inline-code-end]