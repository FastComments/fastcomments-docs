## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | De tenant waarvoor audit logs gelezen moeten worden. |
| limit | integer | query | Nee | Hoeveel logs er teruggegeven moeten worden. Maximaal 10000, standaard 1000. |
| skip | integer | query | Nee | Hoeveel logs er overgeslagen moeten worden, voor paginering. |
| order | string | query | Nee | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). |
| after | integer | query | Nee |  |
| before | integer | query | Nee |  |
| username | string | query | Nee | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd. |
| ip | string | query | Nee | Geef alleen gebeurtenissen terug van dit IP-adres. |
| crudType | string | query | Nee | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login. |
| resourceName | string | query | Nee | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator. |
| targetId | string | query | Nee | Geef alleen gebeurtenissen terug waarvan het betreffende object deze id heeft. |
| target | string | query | Nee | Hoofdletterongevoelige substring-match op het label van het betreffende object, bijv. een gebruikersnaam of e-mailadres. |
| includeManagedTenants | boolean | query | Nee | Geef ook gebeurtenissen terug van tenants die deze tenant beheert. |

## Response

Geeft terug: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Voorbeeld

[inline-code-attrs-start title = 'GetAuditLogs Voorbeeld'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | De tenant waarvoor audit logs gelezen moeten worden.
	limit := int32(56) // int32 | Hoeveel logs er teruggegeven moeten worden. Maximaal 10000, standaard 1000. (optional)
	skip := int32(56) // int32 | Hoeveel logs er overgeslagen moeten worden, voor paginering. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd. (optional)
	ip := "ip_example" // string | Geef alleen gebeurtenissen terug van dit IP-adres. (optional)
	crudType := "crudType_example" // string | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login. (optional)
	resourceName := "resourceName_example" // string | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator. (optional)
	targetId := "targetId_example" // string | Geef alleen gebeurtenissen terug waarvan het betreffende object deze id heeft. (optional)
	target := "target_example" // string | Hoofdletterongevoelige substring-match op het label van het betreffende object, bijv. een gebruikersnaam of e-mailadres. (optional)
	includeManagedTenants := true // bool | Geef ook gebeurtenissen terug van tenants die deze tenant beheert. (optional)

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