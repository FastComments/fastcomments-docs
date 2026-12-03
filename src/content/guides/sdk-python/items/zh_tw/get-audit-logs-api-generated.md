## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要讀取稽核日誌的租戶。 |
| limit | integer | query | 否 | 要返回的日誌數量。最大 10000,預設為 1000。 |
| skip | integer | query | 否 | 要跳過的日誌數量,用於分頁。 |
| order | string | query | 否 | 事件時間的排序方向。預設為 DESC(最新的在前)。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 僅返回由此使用者名稱執行的事件。 |
| ip | string | query | 否 | 僅返回來自此 IP 位址的事件。 |
| crudType | string | query | 否 | 僅返回此類型的事件:c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 僅返回此資源的事件,例如 User 或 Moderator。 |
| targetId | string | query | 否 | 僅返回受影響物件具有此 id 的事件。 |
| target | string | query | 否 | 對受影響物件的標籤進行不區分大小寫的子字串匹配,例如使用者名稱或電子郵件。 |
| includeManagedTenants | boolean | query | 否 | 同時返回此租戶所管理的租戶的事件。 |

## 回應

返回:[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## 範例

[inline-code-attrs-start title = 'get_audit_logs 範例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 要讀取稽核日誌的租戶。
    limit = 56 # int | 要返回的日誌數量。最大 10000,預設為 1000。 (optional)
    skip = 56 # int | 要跳過的日誌數量,用於分頁。 (optional)
    order = client.SORTDIR() # SORTDIR | 事件時間的排序方向。預設為 DESC(最新的在前)。 (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | 僅返回由此使用者名稱執行的事件。 (optional)
    ip = 'ip_example' # str | 僅返回來自此 IP 位址的事件。 (optional)
    crud_type = 'crud_type_example' # str | 僅返回此類型的事件:c、r、u、d 或 login。 (optional)
    resource_name = 'resource_name_example' # str | 僅返回此資源的事件,例如 User 或 Moderator。 (optional)
    target_id = 'target_id_example' # str | 僅返回受影響物件具有此 id 的事件。 (optional)
    target = 'target_example' # str | 對受影響物件的標籤進行不區分大小寫的子字串匹配,例如使用者名稱或電子郵件。 (optional)
    include_managed_tenants = True # bool | 同時返回此租戶所管理的租戶的事件。 (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]