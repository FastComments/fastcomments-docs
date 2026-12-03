하나의 migrate-pages 작업에서 발생한 모든 마이그레이션을 최신 것부터 역순으로 되돌리는 배치 작업을 큐에 추가합니다. 90일 동안 사용할 수 있습니다.
마이그레이션 이후 변경된 레코드는 그대로 유지되므로, 이후의 편집 내용이 덮어써지는 일은 없습니다.
복원/건너뛴 개수를 확인하려면 GET /api/v1/batch-jobs/{batchJobId}를 폴링하세요.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| undoId | string | path | 예 |  |

## 응답

반환값: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## 예제

[inline-code-attrs-start title = 'undo_page_migrations 예제'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# 호스트를 정의하는 것은 선택 사항이며 기본값은 https://fastcomments.com입니다.
# 지원되는 모든 구성 매개변수 목록은 configuration.py를 참조하세요.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 클라이언트는 API 서버의 보안 정책에 따라
# 인증 및 권한 부여 매개변수를 구성해야 합니다.
# 각 인증 방법에 대한 예제가 아래에 제공되어 있으니,
# 사용자의 인증 사용 사례에 맞는 예제를 사용하세요.

# API 키 인증 구성: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 필요한 경우 API 키에 접두사(예: Bearer)를 설정하려면 아래의 주석을 해제하세요.
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API 클라이언트 인스턴스가 있는 컨텍스트에 진입합니다.
with client.ApiClient(configuration) as api_client:
    # API 클래스의 인스턴스를 생성합니다.
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    undo_id = 'undo_id_example' # str | 

    try:
        api_response = api_instance.undo_page_migrations(tenant_id, undo_id)
        print("The response of DefaultApi->undo_page_migrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->undo_page_migrations: %s\n" % e)
[inline-code-end]