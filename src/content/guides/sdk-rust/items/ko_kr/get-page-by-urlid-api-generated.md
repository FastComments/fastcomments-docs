## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 예 |  |

## 응답

반환값: [`GetPageByUrlidApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_by_urlid_api_response.rs)

## 예제

[inline-code-attrs-start title = 'get_page_by_urlid 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_page_example() -> Result<(), Error> {
    let params = GetPageByUrlidParams {
        tenant_id: String::from("acme-corp-tenant"),
        url_id: String::from("news/fastcomments-integration-guide"),
    };

    let response: GetPageByUrlidApiResponse =
        get_page_by_urlid(&configuration, params).await?;

    let page: &ApiPage = &response.page;
    println!(
        "Page {} has {} comments",
        page.url,
        page.comment_count.unwrap_or(0)
    );

    Ok(())
}
[inline-code-end]