## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| sso | String | 아니요 |  |

## 응답

반환값: [`GetTenantManualBadgesResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_tenant_manual_badges_response.rs)

## 예제

[inline-code-attrs-start title = 'get_manual_badges 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetManualBadgesParams {
    tenant_id: String::from("acme-corp-tenant"),
    sso: Some(String::from("abc123def456")),
};

let badges_response: GetTenantManualBadgesResponse =
    get_manual_badges(&configuration, params).await?;

for badge in &badges_response.badges {
    println!("Badge: {} (awarded to {})", badge.name, badge.user_id);
}
[inline-code-end]