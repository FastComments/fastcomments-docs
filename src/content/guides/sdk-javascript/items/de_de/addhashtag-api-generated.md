## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createHashTagBody | CreateHashTagBody | Nein |  |

## Antwort

Gibt zurück: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## Beispiel

[inline-code-attrs-start title = 'addHashTag Beispiel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Einen Hashtag für einen Tenant erstellen
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// Den resultierenden Status prüfen
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// Optional: Aufruf ohne den Create-Body, um Standardwerte zu verwenden
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]