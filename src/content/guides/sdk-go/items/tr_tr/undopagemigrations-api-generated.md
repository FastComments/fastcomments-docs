Tek bir migrate-pages işindeki tüm migrasyonları, en yeniden başlayarak tersine çeviren bir toplu iş (batch job) kuyruğa alır. 90 gün boyunca kullanılabilir.
Migrasyondan bu yana değişen kayıtlara dokunulmaz, böylece sonraki bir düzenleme asla üzerine yazılmaz.
Geri yüklenen/atlanan sayıları için GET /api/v1/batch-jobs/{batchJobId} uç noktasını sorgulayın.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| undoId | string | path | Evet |  |

## Yanıt

Döndürür: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## Örnek

[inline-code-attrs-start title = 'UndoPageMigrations Örneği'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | 
	undoId := "undoId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.UndoPageMigrations(context.Background(), undoId).TenantId(tenantId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.UndoPageMigrations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UndoPageMigrations`: QueuePageMigrationJobAPIResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.UndoPageMigrations`: %v\n", resp)
}
[inline-code-end]