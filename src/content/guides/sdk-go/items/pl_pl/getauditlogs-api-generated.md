## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak | Dzierżawa, dla której mają zostać odczytane dzienniki audytu. |
| limit | integer | query | Nie | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000. |
| skip | integer | query | Nie | Ile dzienników pominąć, dla stronicowania. |
| order | string | query | Nie | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych). |
| after | integer | query | Nie |  |
| before | integer | query | Nie |  |
| username | string | query | Nie | Zwróć tylko zdarzenia wykonane przez tę nazwę użytkownika. |
| ip | string | query | Nie | Zwróć tylko zdarzenia z tego adresu IP. |
| crudType | string | query | Nie | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login. |
| resourceName | string | query | Nie | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator. |
| targetId | string | query | Nie | Zwróć tylko zdarzenia, których dotknięty obiekt ma ten identyfikator. |
| target | string | query | Nie | Dopasowanie podciągu bez rozróżniania wielkości liter na etykiecie dotkniętego obiektu, np. nazwa użytkownika lub e-mail. |
| includeManagedTenants | boolean | query | Nie | Zwróć także zdarzenia z dzierżaw zarządzanych przez tę dzierżawę. |

## Odpowiedź

Zwraca: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Przykład

[inline-code-attrs-start title = 'Przykład GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | Dzierżawa, dla której mają zostać odczytane dzienniki audytu.
	limit := int32(56) // int32 | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000. (optional)
	skip := int32(56) // int32 | Ile dzienników pominąć, dla stronicowania. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Zwróć tylko zdarzenia wykonane przez tę nazwę użytkownika. (optional)
	ip := "ip_example" // string | Zwróć tylko zdarzenia z tego adresu IP. (optional)
	crudType := "crudType_example" // string | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login. (optional)
	resourceName := "resourceName_example" // string | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator. (optional)
	targetId := "targetId_example" // string | Zwróć tylko zdarzenia, których dotknięty obiekt ma ten identyfikator. (optional)
	target := "target_example" // string | Dopasowanie podciągu bez rozróżniania wielkości liter na etykiecie dotkniętego obiektu, np. nazwa użytkownika lub e-mail. (optional)
	includeManagedTenants := true // bool | Zwróć także zdarzenia z dzierżaw zarządzanych przez tę dzierżawę. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.DefaultAPI.GetAuditLogs(context.Background()).TenantId(tenantId).Limit(limit).Skip(skip).Order(order).After(after).Before(before).Username(username).Ip(ip).CrudType(crudType).ResourceName(resourceName).TargetId(targetId).Target(target).IncludeManagedTenants(includeManagedTenants).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `DefaultAPI.GetAuditLogs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAuditLogs`: GetAuditLogsResponse
	fmt.Fprintf(os.Stdout, "Response from `DefaultAPI.GetAuditLogs`: %v\n", resp)
}
[inline-code-end]