테넌트의 배치 작업(가져오기, 내보내기, 페이지 마이그레이션 등), 최신 항목부터 표시됩니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| status | String | 아니요 |  |
| skip | i32 | 아니요 |  |

## 응답

반환값: [`GetBatchJobsApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_jobs_api_response.rs)

## 예제

[inline-code-attrs-start title = 'get_batch_jobs 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_batch_jobs() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetBatchJobsParams {
        tenant_id: String::from("acme-corp-tenant"),
        status: Some(String::from("pending")),
        skip: Some(0),
    };

    let response: GetBatchJobsApiResponse = get_batch_jobs(&configuration, params).await?;

    for job in response.jobs.iter() {
        println!("job: {} ({})", job.id, job.status);
    }

    Ok(())
}
[inline-code-end]