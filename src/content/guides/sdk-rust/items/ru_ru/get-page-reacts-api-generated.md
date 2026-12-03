Пользовательские счётчики реакций для страницы, опционально с информацией о пользователях, которые отреагировали.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| url_id | String | Да |  |
| include_user_info | models::PageReactIncludeUserInfo | Нет |  |

## Ответ

Возвращает: [`GetPageReactsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_reacts_api_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_page_reacts'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPageReactsParams {
    tenant_id: String::from("acme-corp-tenant"),
    url_id: String::from("news/announcements"),
    include_user_info: Some(models::PageReactIncludeUserInfo::True),
};

let response = get_page_reacts(&configuration, params).await?;

println!(
    "Total reacts: {}",
    response
        .page_reacts
        .as_ref()
        .map(|r| r.total_count.unwrap_or(0))
        .unwrap_or(0)
);
[inline-code-end]