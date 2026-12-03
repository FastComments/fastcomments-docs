Bir ankette oy verin veya mevcut bir oyu farklı bir seçeneğe taşıyın. Bir seçmenin her anket için en fazla bir oyu vardır, bu nedenle aynı seçmen için bu çağrının tekrar yapılması yeni bir oy eklemek yerine oyunu taşır.

Bu, sitenin anket ayarlarına uyar: oylama yalnızca giriş yapmış kullanıcılarla sınırlıysa, yalnızca bir anonUserId içeren bir oy reddedilir ve anonim oylar her IP için her anket başına hız sınırına tabidir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenant_id | String | Evet |  |
| create_poll_vote_body | models::CreatePollVoteBody | Evet |  |

## Yanıt

Döndürür: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## Örnek

[inline-code-attrs-start title = 'create_poll_vote Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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