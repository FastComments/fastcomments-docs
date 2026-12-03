테넌트의 배치 작업(가져오기, 내보내기, 페이지 마이그레이션 등), 최신 항목부터 표시됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| type | string | query | 아니요 | 이 타입의 작업만 조회합니다. 예: migrate-pages. |
| status | string | query | 아니요 | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 작업 수입니다. |

## 응답

반환값: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## 예제

[inline-code-attrs-start title = 'get_batch_jobs 예제'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# 호스트를 정의하는 것은 선택 사항이며 기본값은 https://fastcomments.com입니다.
# 지원되는 모든 구성 매개변수 목록은 configuration.py를 참조하세요.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 클라이언트는 API 서버 보안 정책에 따라
# 인증 및 권한 부여 매개변수를 구성해야 합니다.
# 각 인증 방법에 대한 예제가 아래에 제공되어 있으며,
# 사용자의 인증 사용 사례에 맞는 예제를 사용하세요.

# API 키 권한 부여 구성: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 필요한 경우 API 키에 접두사(예: Bearer)를 설정하려면 아래 주석을 해제하세요.
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API 클라이언트 인스턴스가 있는 컨텍스트를 입력합니다
with client.ApiClient(configuration) as api_client:
    # API 클래스의 인스턴스를 생성합니다
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | 이 타입의 작업만 조회합니다. 예: migrate-pages. (optional)
    status = 'status_example' # str | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed. (optional)
    skip = 56 # int | 페이징을 위해 건너뛸 작업 수입니다. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]