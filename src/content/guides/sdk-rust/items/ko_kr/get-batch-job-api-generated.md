하나의 배치 작업에 대한 상태, 진행률, 그리고 완료된 경우 그 결과입니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| id | String | 예 |  |

## 응답

반환값: [`GetBatchJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_batch_job_api_response.rs)

## 예제

[inline-code-attrs-start title = 'get_batch_job 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_batch_job_demo() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetBatchJobParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("batch-2024-11-15-migration-7f3a9c"),
    };

    let response: GetBatchJobApiResponse = get_batch_job(&configuration, params).await?;

    if let Some(job) = response.batch_job {
        println!("Job status: {:?}", job.status);
        if let Some(results) = job.page_migration_results {
            for result in results.iter() {
                if let Some(counts) = &result.undo_counts {
                    println!("Undone comments: {:?}", counts.comments);
                }
            }
        }
    }

    Ok(())
}
[inline-code-end]