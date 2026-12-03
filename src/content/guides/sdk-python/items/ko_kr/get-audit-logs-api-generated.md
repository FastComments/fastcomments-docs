## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 | 감사 로그를 읽어올 테넌트입니다. |
| limit | integer | query | 아니오 | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. |
| skip | integer | query | 아니오 | 페이징을 위해 건너뛸 로그 수입니다. |
| order | string | query | 아니오 | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. |
| after | integer | query | 아니오 |  |
| before | integer | query | 아니오 |  |
| username | string | query | 아니오 | 이 사용자 이름으로 수행된 이벤트만 반환합니다. |
| ip | string | query | 아니오 | 이 IP 주소에서 발생한 이벤트만 반환합니다. |
| crudType | string | query | 아니오 | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. |
| resourceName | string | query | 아니오 | 이 리소스에 대한 이벤트만 반환합니다. 예: User 또는 Moderator. |
| targetId | string | query | 아니오 | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다. |
| target | string | query | 아니오 | 영향을 받은 객체의 레이블(예: 사용자 이름 또는 이메일)에 대한 대소문자 구분 없는 부분 문자열 일치입니다. |
| includeManagedTenants | boolean | query | 아니오 | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. |

## 응답

반환값: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## 예제

[inline-code-attrs-start title = 'get_audit_logs 예제'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# 호스트 정의는 선택 사항이며 기본값은 https://fastcomments.com 입니다.
# 지원되는 모든 구성 매개변수 목록은 configuration.py를 참조하세요.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 클라이언트는 API 서버 보안 정책에 따라
# 인증 및 권한 부여 매개변수를 구성해야 합니다.
# 각 인증 방법에 대한 예제가 아래에 제공되어 있으므로,
# 사용 사례에 맞는 예제를 사용하세요.

# API 키 인증 구성: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 필요한 경우 API 키에 접두사(예: Bearer)를 설정하려면 아래 주석을 해제하세요
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API 클라이언트 인스턴스가 있는 컨텍스트에 진입합니다
with client.ApiClient(configuration) as api_client:
    # API 클래스의 인스턴스를 생성합니다
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 감사 로그를 읽어올 테넌트입니다.
    limit = 56 # int | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. (optional)
    skip = 56 # int | 페이징을 위해 건너뛸 로그 수입니다. (optional)
    order = client.SORTDIR() # SORTDIR | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | 이 사용자 이름으로 수행된 이벤트만 반환합니다. (optional)
    ip = 'ip_example' # str | 이 IP 주소에서 발생한 이벤트만 반환합니다. (optional)
    crud_type = 'crud_type_example' # str | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. (optional)
    resource_name = 'resource_name_example' # str | 이 리소스에 대한 이벤트만 반환합니다. 예: User 또는 Moderator. (optional)
    target_id = 'target_id_example' # str | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다. (optional)
    target = 'target_example' # str | 영향을 받은 객체의 레이블(예: 사용자 이름 또는 이메일)에 대한 대소문자 구분 없는 부분 문자열 일치입니다. (optional)
    include_managed_tenants = True # bool | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]