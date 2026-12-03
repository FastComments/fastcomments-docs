## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| options | CreateV1PageReactOptions | Nej |  |

## Svar

Returnerer: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Eksempel

[inline-code-attrs-start title = 'createV1PageReact Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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