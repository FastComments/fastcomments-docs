하나의 투표 집계 뒤에 있는 개별 투표들로, 오래된 순서부터 정렬됩니다.

투표는 댓글에 속하므로, 투표들은 항상 한 번에 하나의 투표(poll) 단위로만 읽을 수 있습니다 - commentId가 필수입니다. 이를 통해 모든 쿼리가 컬렉션이 이미 가지고 있는 인덱스를 사용하게 됩니다.

투표의 개인정보 설정을 따릅니다: 익명 투표의 투표 기록은 여기서나 id로 읽을 수 없습니다 (poll-anonymous).

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| commentId | string | 예 |  |
| options | const GetPollVotesOptions& | 예 |  |

## 응답

반환값: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## 예제

[inline-code-attrs-start title = 'getPollVotes 예제'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotesOptions options;
options.limit = 25;

api->getPollVotes(U("my-tenant-123"), U("comment-a1b2c3"), options)
    .then([](std::shared_ptr<GetPollVotesResponse> response) {
        if (response && response->status == U("success")) {
            for (const auto& vote : response->votes) {
                ucout << U("Answer: ") << vote.answer << U(", Count: ") << vote.count << std::endl;
            }
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Failed to get poll votes: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    })
    .wait();
[inline-code-end]