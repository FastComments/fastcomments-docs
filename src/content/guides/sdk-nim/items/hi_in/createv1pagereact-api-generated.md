## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| urlId | string | हाँ |  |
| options | CreateV1PageReactOptions | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## उदाहरण

[inline-code-attrs-start title = 'createV1PageReact उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageReactResult, httpResponse) = client.createV1PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = CreateV1PageReactOptions()
)

if pageReactResult.isSome:
  let pageReact = pageReactResult.get()
  echo "Page react created successfully"
else:
  echo "Failed to create page react: ", httpResponse.status
[inline-code-end]