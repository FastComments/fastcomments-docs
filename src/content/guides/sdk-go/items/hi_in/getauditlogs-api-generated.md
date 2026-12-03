## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ | वह टेनेंट जिसके लिए ऑडिट लॉग पढ़ने हैं। |
| limit | integer | query | नहीं | कितने लॉग लौटाने हैं। अधिकतम 10000, डिफ़ॉल्ट 1000। |
| skip | integer | query | नहीं | पेजिंग के लिए कितने लॉग छोड़ने हैं। |
| order | string | query | नहीं | इवेंट समय पर सॉर्ट दिशा। डिफ़ॉल्ट DESC (नवीनतम पहले)। |
| after | integer | query | नहीं |  |
| before | integer | query | नहीं |  |
| username | string | query | नहीं | केवल इस यूज़रनेम द्वारा किए गए इवेंट लौटाएँ। |
| ip | string | query | नहीं | केवल इस IP पते से इवेंट लौटाएँ। |
| crudType | string | query | नहीं | केवल इस प्रकार के इवेंट लौटाएँ: c, r, u, d, या login। |
| resourceName | string | query | नहीं | केवल इस रिसोर्स के लिए इवेंट लौटाएँ, जैसे User या Moderator। |
| targetId | string | query | नहीं | केवल वे इवेंट लौटाएँ जिनकी प्रभावित वस्तु की यह id है। |
| target | string | query | नहीं | प्रभावित वस्तु के लेबल पर केस-असंवेदनशील सबस्ट्रिंग मैच, जैसे यूज़रनेम या ईमेल। |
| includeManagedTenants | boolean | query | नहीं | उन टेनेंट्स से भी इवेंट लौटाएँ जिन्हें यह टेनेंट प्रबंधित करता है। |

## प्रतिक्रिया

लौटाता है: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-go/blob/master/client/model_get_audit_logs_response.go)

## उदाहरण

[inline-code-attrs-start title = 'GetAuditLogs उदाहरण'; type = 'go'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/fastcomments/fastcomments-go/client"
)

func main() {
	tenantId := "tenantId_example" // string | वह टेनेंट जिसके लिए ऑडिट लॉग पढ़ने हैं।
	limit := int32(56) // int32 | कितने लॉग लौटाने हैं। अधिकतम 10000, डिफ़ॉल्ट 1000। (optional)
	skip := int32(56) // int32 | पेजिंग के लिए कितने लॉग छोड़ने हैं। (optional)
	order := openapiclient.SORT_DIR("ASC") // SORTDIR | इवेंट समय पर सॉर्ट दिशा। डिफ़ॉल्ट DESC (नवीनतम पहले)। (optional)
	after := int64(789) // int64 |  (optional)
	before := int64(789) // int64 |  (optional)
	username := "username_example" // string | केवल इस यूज़रनेम द्वारा किए गए इवेंट लौटाएँ। (optional)
	ip := "ip_example" // string | केवल इस IP पते से इवेंट लौटाएँ। (optional)
	crudType := "crudType_example" // string | केवल इस प्रकार के इवेंट लौटाएँ: c, r, u, d, या login। (optional)
	resourceName := "resourceName_example" // string | केवल इस रिसोर्स के लिए इवेंट लौटाएँ, जैसे User या Moderator। (optional)
	targetId := "targetId_example" // string | केवल वे इवेंट लौटाएँ जिनकी प्रभावित वस्तु की यह id है। (optional)
	target := "target_example" // string | प्रभावित वस्तु के लेबल पर केस-असंवेदनशील सबस्ट्रिंग मैच, जैसे यूज़रनेम या ईमेल। (optional)
	includeManagedTenants := true // bool | उन टेनेंट्स से भी इवेंट लौटाएँ जिन्हें यह टेनेंट प्रबंधित करता है। (optional)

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