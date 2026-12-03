एक बैच जॉब कतार में जोड़ता है जो एक migrate-pages जॉब के हर माइग्रेशन को उल्टा करता है, नवीनतम पहले। 90 दिनों तक उपलब्ध।
माइग्रेशन के बाद बदली गई रिकॉर्ड्स को नहीं छेड़ा जाता, इसलिए बाद का संपादन कभी अधिलेखित नहीं होता।
पुनर्स्थापित/छोड़े गए की गिनती के लिए GET /api/v1/batch-jobs/{batchJobId} को पोल करें।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| undoId | string | path | हाँ |  |

## प्रतिक्रिया

रिटर्न: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_queue_page_migration_job_api_response.go)

## उदाहरण

[inline-code-attrs-start title = 'UndoPageMigrations उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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