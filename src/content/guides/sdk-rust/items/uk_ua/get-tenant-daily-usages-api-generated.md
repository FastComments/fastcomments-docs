## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| year_number | f64 | Ні |  |
| month_number | f64 | Ні |  |
| day_number | f64 | Ні |  |
| skip | f64 | Ні |  |

## Відповідь

Повертає: [`GetTenantDailyUsagesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_daily_usages_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад get_tenant_daily_usages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetTenantDailyUsagesParams {
    tenant_id: String::from("acme-corp-tenant"),
    year_number: Some(2024.0),
    month_number: Some(6.0),
    day_number: Some(15.0),
    skip: Some(0.0),
};

let usage_response = get_tenant_daily_usages(&configuration, params).await?;

for usage in usage_response.usages.unwrap_or_default() {
    println!(
        "date: {}, views: {}, comments: {}",
        usage.date.unwrap_or_default(),
        usage.page_views.unwrap_or_default(),
        usage.comment_count.unwrap_or_default()
    );
}
[inline-code-end]