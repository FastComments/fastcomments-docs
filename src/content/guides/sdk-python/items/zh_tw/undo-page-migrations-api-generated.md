將批次工作排入佇列，以最新到最舊的順序還原某個 migrate-pages 工作的所有遷移。此功能可用 90 天。
遷移後有變更的記錄不會被更動，因此之後的編輯永遠不會被覆寫。
請輪詢 GET /api/v1/batch-jobs/{batchJobId} 以取得已還原/已略過的數量。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| undoId | string | path | 是 |  |

## 回應

回傳：[`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## 範例

[inline-code-attrs-start title = 'undo_page_migrations 範例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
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
    tenant_id = 'tenant_id_example' # str | 
    undo_id = 'undo_id_example' # str | 

    try:
        api_response = api_instance.undo_page_migrations(tenant_id, undo_id)
        print("The response of DefaultApi->undo_page_migrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->undo_page_migrations: %s\n" % e)
[inline-code-end]