Who voted for which option. Anonymous polls never answer, admins-only polls answer only for an admin or moderator.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| options | const GetPollVotersOptions& | Yes |  |

## Response

Returns: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoterNamesSuccessResponse.h)

## Example

[inline-code-attrs-start title = 'getPollVoters Example'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotersOptions options;
options.page = 0;
options.limit = 25;

api->getPollVoters(U("my-tenant-123"), U("comment-9f8a7b6c"), options)
    .then([](std::shared_ptr<GetPollVoterNamesSuccessResponse> response) {
        if (response) {
            auto voters = response->voters;
            for (const auto& voter : voters) {
                std::wcout << U("Voter: ") << voter.name << std::endl;
            }
        } else {
            std::wcerr << U("Failed to retrieve poll voters") << std::endl;
        }
    })
    .wait();
[inline-code-end]
