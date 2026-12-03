מתור עבודת אצווה שמבטלת כל העברה (migration) מתוך עבודת migrate-pages אחת, מהחדשה לישנה. זמין למשך 90 יום.
רשומות שהשתנו מאז ההעברה נשארות ללא שינוי, כך שעריכה מאוחרת לעולם לא נדרסת.
בדקו את GET /api/v1/batch-jobs/{batchJobId} כדי לקבל את מספרי השחזורים והדילוגים.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| undoId | string | path | Yes |  |

## תשובה

מחזיר: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-UndoPageMigrations'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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