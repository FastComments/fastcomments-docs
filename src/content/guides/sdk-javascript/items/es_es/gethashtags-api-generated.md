## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|--------|------|-----------|-------------|
| tenantId | string | Sí |  |
| page | number | No |  |

## Respuesta

Devuelve: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Llamada sin el parámetro opcional page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Llamada con el parámetro opcional page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Acceso a los datos de la respuesta con los tipos adecuados
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]