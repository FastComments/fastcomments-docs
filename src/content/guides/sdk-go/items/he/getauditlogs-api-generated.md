## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן | הטננט שעבורו יש לקרוא יומני ביקורת. |
| limit | integer | query | לא | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000. |
| skip | integer | query | לא | כמה יומנים לדלג, לצורך עימוד. |
| order | string | query | לא | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון). |
| after | integer | query | לא |  |
| before | integer | query | לא |  |
| username | string | query | לא | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה. |
| ip | string | query | לא | להחזיר רק אירועים מכתובת IP זו. |
| crudType | string | query | לא | להחזיר רק אירועים מהסוג הזה: c, r, u, d, או login. |
| resourceName | string | query | לא | להחזיר רק אירועים עבור המשאב הזה, למשל User או Moderator. |
| targetId | string | query | לא | להחזיר רק אירועים שהאובייקט המושפע שלהם בעל מזהה זה. |
| target | string | query | לא | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או דוא"ל. |
| includeManagedTenants | boolean | query | לא | להחזיר גם אירועים מטננטים שטננט זה מנהל. |

## תגובה

מחזיר: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-GetAuditLogs'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | הטננט שעבורו יש לקרוא יומני ביקורת.
	limit := int32(56) // int32 | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000. (optional)
	skip := int32(56) // int32 | כמה יומנים לדלג, לצורך עימוד. (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון). (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה. (optional)
	ip := "ip_example" // string | להחזיר רק אירועים מכתובת IP זו. (optional)
	crudType := "crudType_example" // string | להחזיר רק אירועים מהסוג הזה: c, r, u, d, או login. (optional)
	resourceName := "resourceName_example" // string | להחזיר רק אירועים עבור המשאב הזה, למשל User או Moderator. (optional)
	targetId := "targetId_example" // string | להחזיר רק אירועים שהאובייקט המושפע שלהם בעל מזהה זה. (optional)
	target := "target_example" // string | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או דוא"ל. (optional)
	includeManagedTenants := true // bool | להחזיר גם אירועים מטננטים שטננט זה מנהל. (optional)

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