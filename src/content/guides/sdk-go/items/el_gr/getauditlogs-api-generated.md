## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι | Ο tenant για τον οποίο θα διαβαστούν τα audit logs. |
| limit | integer | query | Όχι | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000. |
| skip | integer | query | Όχι | Πόσα logs να παραλειφθούν, για σελιδοποίηση. |
| order | string | query | Όχι | Κατεύθυνση ταξινόμησης κατά τον χρόνο του συμβάντος. Προεπιλογή DESC (νεότερα πρώτα). |
| after | integer | query | Όχι |  |
| before | integer | query | Όχι |  |
| username | string | query | Όχι | Επιστρέφει μόνο συμβάντα που εκτελέστηκαν από αυτό το username. |
| ip | string | query | Όχι | Επιστρέφει μόνο συμβάντα από αυτή τη διεύθυνση IP. |
| crudType | string | query | Όχι | Επιστρέφει μόνο συμβάντα αυτού του τύπου: c, r, u, d ή login. |
| resourceName | string | query | Όχι | Επιστρέφει μόνο συμβάντα για αυτόν τον πόρο, π.χ. User ή Moderator. |
| targetId | string | query | Όχι | Επιστρέφει μόνο συμβάντα των οποίων το επηρεαζόμενο αντικείμενο έχει αυτό το id. |
| target | string | query | Όχι | Ανεξάρτητη από πεζά/κεφαλαία αντιστοίχιση υποσυμβολοσειράς στην ετικέτα του επηρεαζόμενου αντικειμένου, π.χ. username ή email. |
| includeManagedTenants | boolean | query | Όχι | Επιστρέφει επίσης συμβάντα από tenants που διαχειρίζεται αυτός ο tenant. |

## Απάντηση

Επιστρέφει: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | The tenant to read audit logs for.
	limit := int32(56) // int32 | How many logs to return. Max 10000, defaults to 1000. (optional)
	skip := int32(56) // int32 | How many logs to skip, for paging. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | Sort direction on the event time. Defaults to DESC (newest first). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | Only return events performed by this username. (optional)
	ip := "ip_example" // string | Only return events from this IP address. (optional)
	crudType := "crudType_example" // string | Only return events of this type: c, r, u, d, or login. (optional)
	resourceName := "resourceName_example" // string | Only return events for this resource, e.g. User or Moderator. (optional)
	targetId := "targetId_example" // string | Only return events whose affected object has this id. (optional)
	target := "target_example" // string | Case-insensitive substring match on the affected object's label, e.g. a username or email. (optional)
	includeManagedTenants := true // bool | Also return events from tenants this tenant manages. (optional)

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