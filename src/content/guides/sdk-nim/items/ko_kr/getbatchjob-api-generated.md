하나의 배치 작업에 대한 상태, 진행률, 그리고 완료된 경우 그 결과입니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 아니요 |  |

## 응답

반환값: [`Option[GetBatchJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_job_api_response.nim)

## 예제

[inline-code-attrs-start title = 'getBatchJob 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getBatchJob(
  tenantId = "my-tenant-123",
  id = "batch-job-abc456"
)

if response.isSome:
  let batchJob = response.get()
  echo "배치 작업이 성공적으로 조회되었습니다"
else:
  echo "배치 작업을 찾을 수 없습니다, 상태: ", httpResponse.status
[inline-code-end]