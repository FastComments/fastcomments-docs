## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| page | number | Не |  |

## Одговор

Враћа: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Пример

[inline-code-attrs-start title = 'getHashTags пример'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Позив без опционог page параметра
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Позив са опционим page параметром
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Приступ подацима одговора са одговарајућим типовима
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]