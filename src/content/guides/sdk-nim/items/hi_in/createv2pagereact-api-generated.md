## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| urlId | string | हाँ |  |
| id | string | नहीं |  |
| options | CreateV2PageReactOptions | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## उदाहरण

[inline-code-attrs-start title = 'createV2PageReact उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageResult, httpResponse) = client.createV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  options = CreateV2PageReactOptions()
)

if pageResult.isSome:
  let reactPage = pageResult.get()
  echo "पेज रिएक्शन सफलतापूर्वक बनाया गया"
else:
  echo "पेज रिएक्शन बनाने में विफल: ", httpResponse.status
[inline-code-end]