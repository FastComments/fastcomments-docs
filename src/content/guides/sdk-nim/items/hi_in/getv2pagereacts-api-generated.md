## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| urlId | string | हाँ |  |
| options | GetV2PageReactsOptions | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`Option[GetV2PageReacts]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_reacts.nim)

## उदाहरण

[inline-code-attrs-start title = 'getV2PageReacts उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV2PageReactsOptions()
)

if response.isSome:
  let pageReacts = response.get()
  echo "Page reacts fetched successfully"
else:
  echo "Failed to fetch page reacts: ", httpResponse.status
[inline-code-end]