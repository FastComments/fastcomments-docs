Paketna opravila najemnika (uvozi, izvozi, migracije strani ...), najnovejša najprej.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| type | string | query | Ne | Samo opravila te vrste, npr. migrate-pages. |
| status | string | query | Ne | Samo opravila s tem statusom: requested, running, success ali failed. |
| skip | integer | query | Ne | Koliko opravil preskočiti, za straničenje. |

## Odgovor

Vrne: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_batch_jobs_api_response.go)

## Primer

[inline-code-attrs-start title = 'Primer GetBatchJobs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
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
	type_ := "type__example" // string | Samo opravila te vrste, npr. migrate-pages. (neobvezno)
	status := "status_example" // string | Samo opravila s tem statusom: requested, running, success ali failed. (neobvezno)
	skip := int32(56) // int32 | Koliko opravil preskočiti, za straničenje. (neobvezno)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetBatchJobs(context.Background()).TenantId(tenantId).Type_(type_).Status(status).Skip(skip).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Napaka pri klicu `DefaultAPI.GetBatchJobs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Poln HTTP odgovor: %v\n", r)
	}
	// response from `GetBatchJobs`: GetBatchJobsAPIResponse
	fmt.Fprintf(os.Stdout, "Odgovor od `DefaultAPI.GetBatchJobs`: %v\n", resp)
}
[inline-code-end]