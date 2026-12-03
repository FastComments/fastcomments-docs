自定义某个页面的 react 计数，可选地包含做出反应的用户。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| include_user_info | models::PageReactIncludeUserInfo | 否 |  |

## 响应

返回：[`GetPageReactsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_reacts_api_response.rs)

## 示例

[inline-code-attrs-start title = 'get_page_reacts 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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