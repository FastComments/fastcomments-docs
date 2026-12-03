하나의 투표 집계 뒤에 있는 개별 투표 기록으로, 오래된 순서대로 정렬됩니다.

투표는 댓글에 속하므로, 투표 기록은 항상 한 번에 하나의 투표(poll) 단위로만 조회됩니다 - commentId는 필수입니다. 이를 통해 모든 쿼리가 컬렉션이 이미 보유한 인덱스를 사용하게 됩니다.

투표의 개인정보 보호 설정을 따릅니다: 익명 투표(poll-anonymous)의 투표 기록은 여기서나 id로 조회할 수 없습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| comment_id | String | 예 |  |
| voter_id | String | 아니요 |  |
| option_id | String | 아니요 |  |
| skip | i32 | 아니요 |  |

## 응답

반환값: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_poll_votes_response.rs)

## 예제

[inline-code-attrs-start title = 'get_poll_votes 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPollVotesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment_8f3a92b1".to_string(),
    voter_id: Some("user_4d7e21c9".to_string()),
    option_id: None,
    skip: Some(0),
};

let response: GetPollVotesResponse = get_poll_votes(&configuration, params).await?;

if response.status == "success" {
    for vote in response.votes {
        println!("Voter {} chose option {}", vote.voter_id, vote.option_id);
    }
}
[inline-code-end]