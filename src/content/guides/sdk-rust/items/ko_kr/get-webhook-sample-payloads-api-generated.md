웹훅 전달에서 사용되는 정확한 형태의 최근 댓글로, 통합 기능 구축용(예: Zapier 샘플 데이터)입니다. 모든 이벤트는 동일한 댓글 객체를 전달하므로 `event`는 유효하기만 하면 됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| event | models::WebhookEventName | 아니요 |  |
| limit | f64 | 아니요 |  |

## 응답

반환값: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## 예제

[inline-code-attrs-start title = 'get_webhook_sample_payloads 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_webhook_sample_payloads(
    configuration: &configuration::Configuration,
) -> Result<GetWebhookSamplePayloadsResponse, Error> {
    let params = GetWebhookSamplePayloadsParams {
        tenant_id: "acme-corp-tenant".to_string(),
        event: Some(models::WebhookEventName::CommentCreated),
        limit: Some(10.0),
    };

    let response = get_webhook_sample_payloads(configuration, params).await?;
    println!("Fetched {} sample payloads", response.status);

    Ok(response)
}
[inline-code-end]