투표(poll)에 새 투표를 기록하거나, 기존 투표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 하나의 투표만 가질 수 있으므로, 동일한 투표자에 대해 이 API를 다시 호출하면 투표가 추가되는 것이 아니라 기존 투표가 이동됩니다.

이 API는 사이트의 투표 설정을 따릅니다: 로그인한 사용자만 투표할 수 있도록 설정된 경우 anonUserId만 포함된 투표는 거부되며, 익명 투표는 IP별 투표별로 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| create_poll_vote_body | models::CreatePollVoteBody | 예 |  |

## 응답

반환값: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## 예제

[inline-code-attrs-start title = 'create_poll_vote 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreatePollVoteParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_poll_vote_body: models::CreatePollVoteBody {
        poll_id: "poll_8f2b7c9d".to_string(),
        option_id: "option_blue_theme".to_string(),
        comment_id: Some("comment_1a2b3c4d".to_string()),
        url: Some("news/article".to_string()),
        user_id: Some("user_9d8e7f".to_string()),
    },
};

let response = create_poll_vote(&configuration, params).await?;
println!("Vote recorded: {:?}", response);
[inline-code-end]