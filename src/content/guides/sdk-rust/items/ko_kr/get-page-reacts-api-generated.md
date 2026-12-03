페이지의 사용자 지정 리액션 카운트를 조회하며, 선택적으로 리액션한 사용자 정보를 포함할 수 있습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 예 |  |
| include_user_info | models::PageReactIncludeUserInfo | 아니요 |  |

## 응답

반환값: [`GetPageReactsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_reacts_api_response.rs)

## 예제

[inline-code-attrs-start title = 'get_page_reacts 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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