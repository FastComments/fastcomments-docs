투표(poll)에 새 투표를 기록하거나, 기존 투표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 하나의 표를 가질 수 있으므로, 동일한 투표자에 대해 이 API를 다시 호출하면 표가 추가되는 것이 아니라 이동합니다.

이 API는 사이트의 투표 설정을 따릅니다. 로그인한 사용자만 투표할 수 있도록 설정된 경우 anonUserId만 포함된 투표는 거부되며, 익명 투표는 투표별로 IP당 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createPollVoteBody | CreatePollVoteBody | 예 |  |

## 응답

반환값: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## 예제

[inline-code-attrs-start title = 'createPollVote 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreatePollVoteBody pollVoteBody;
pollVoteBody.setPollId(U("poll-abc123"));
pollVoteBody.setOptionId(U("option-456"));
pollVoteBody.setVisitorId(U("visitor-7890"));

api->createPollVote(U("my-tenant-123"), pollVoteBody)
    .then([](std::shared_ptr<CreatePollVoteResponse> response)
    {
        if (response->getStatus() == U("success"))
        {
            std::wcout << U("Vote recorded successfully.") << std::endl;
        }
        else
        {
            std::wcout << U("Vote failed.") << std::endl;
        }
    })
    .wait();
[inline-code-end]