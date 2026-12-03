識別正在使用的憑證：其所属的租戶，以及對於 OAuth 權杖而言，授權該權杖的使用者。
整合功能使用此來測試連線並為其加上標籤。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |

## 回應

回傳：[`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## 範例

[inline-code-attrs-start title = 'get_me 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn demo() -> Result<(), Error> {
    let params = GetMeParams {
        tenant_id: String::from("acme-corp-tenant"),
    };

    let me_response: GetMeResponse = get_me(&configuration, params).await?;

    println!("{:?}", me_response);

    Ok(())
}
[inline-code-end]