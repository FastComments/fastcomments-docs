## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createHashTagBody | CreateHashTagBody | Нет |  |

## Ответ

Возвращает: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## Пример

[inline-code-attrs-start title = 'Пример addHashTag'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Создание хэштега для тенанта
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// Проверка итогового статуса
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// Опционально: вызов без тела создания для использования значений по умолчанию
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]