사용 중인 자격 증명을 식별합니다: 해당 자격 증명이 속한 테넌트와, OAuth 토큰의 경우 이를 승인한 사용자를 나타냅니다.
통합 기능은 이를 사용하여 연결을 테스트하고 레이블을 지정합니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |

## 응답

반환값: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## 예제

[inline-code-attrs-start title = 'get_me 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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