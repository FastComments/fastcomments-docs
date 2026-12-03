## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| page | number | Нет |  |

## Ответ

Возвращает: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetHashTagsResponse.ts)

## Пример

[inline-code-attrs-start title = 'Пример getHashTags'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a2a5e5d5b6f7a0001234567';

// Вызов без необязательного параметра page
const allHashTags: GetHashTagsResponse = await getHashTags(tenantId);

// Вызов с необязательным параметром page
const pageTwoHashTags: GetHashTagsResponse = await getHashTags(tenantId, 2);

// Доступ к данным ответа с правильными типами
const status: APIStatus = allHashTags.status;
const firstHashTag: APIHashTag | undefined = allHashTags.hashTags?.[0];
console.log(status, firstHashTag?.name);
[inline-code-end]