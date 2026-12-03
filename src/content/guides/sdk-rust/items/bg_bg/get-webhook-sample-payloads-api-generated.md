Скорошни коментари в точно формата, който използват доставките на уебхук, за изграждане на интеграции (например примерни данни за Zapier). Всяко събитие доставя един и същ коментарен обект, така че `event` само трябва да е валиден.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| event | models::WebhookEventName | Не |  |
| limit | f64 | Не |  |

## Отговор

Връща: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_webhook_sample_payloads_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_webhook_sample_payloads'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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