## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| page | number | Ні |  |

## Відповідь

Повертає: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Виклик без необов'язкового параметра page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Виклик з необов'язковим параметром page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Доступ до даних відповіді з правильними типами
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]