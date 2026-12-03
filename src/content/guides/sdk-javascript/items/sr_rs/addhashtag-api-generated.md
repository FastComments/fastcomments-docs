## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createHashTagBody | CreateHashTagBody | Не |  |

## Одговор

Враћа: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateHashTagResponse.ts)

## Пример

[inline-code-attrs-start title = 'addHashTag пример'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// Креирање хештега за закупца (tenant)
const tenantId: string = '5a9d3d2c7b6f4e001234abcd';

const createHashTagBody: CreateHashTagBody = {
  hashTag: {
    tag: 'product-updates',
    url: 'https://www.fastcomments.com/blog/product-updates'
  }
};

const response: CreateHashTagResponse = await addHashTag(tenantId, createHashTagBody);

// Провера добијеног статуса
const createdTag: APIHashTag | undefined = response.hashTag;
if (createdTag) {
  console.log(`Created hashtag: ${createdTag.tag}`);
}

// Опционо: позовите без тела за креирање да бисте користили подразумеване вредности
const defaultResponse: CreateHashTagResponse = await addHashTag(tenantId);
[inline-code-end]