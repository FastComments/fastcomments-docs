## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| urlId | string | हाँ |  |
| id | string | नहीं |  |
| sso | string = "" | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'getV2PageReactUsers उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "पेज रिएक्शन यूज़र्स सफलतापूर्वक प्राप्त किए गए"
else:
  echo "पेज रिएक्शन यूज़र्स प्राप्त करने में विफल: ", httpResponse.status
[inline-code-end]