## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| id | string | Nein |  |
| options | CreateV2PageReactOptions | Nein |  |

## Antwort

Gibt zurück: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Beispiel

[inline-code-attrs-start title = 'createV2PageReact Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageResult, httpResponse) = client.createV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  options = CreateV2PageReactOptions()
)

if pageResult.isSome:
  let reactPage = pageResult.get()
  echo "Page reaction created successfully"
else:
  echo "Failed to create page reaction: ", httpResponse.status
[inline-code-end]