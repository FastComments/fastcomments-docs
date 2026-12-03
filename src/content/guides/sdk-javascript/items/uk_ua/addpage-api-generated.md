## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| createAPIPageData | CreateAPIPageData | Так |  |

## Відповідь

Повертає: [`AddPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/AddPageAPIResponse.ts)

## Приклад

[inline-code-attrs-start title = 'Приклад addPage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123productdemo';

const createAPIPageData: CreateAPIPageData = {
  url: 'https://example-blog.com/posts/understanding-typescript-generics',
  title: 'Understanding TypeScript Generics',
  description: 'A deep dive into generics in TypeScript',
  urlId: 'understanding-typescript-generics',
  breadcrumb: 'Blog > TypeScript > Generics',
  htmlSafeTitle: 'understanding-typescript-generics'
};

const response: AddPageAPIAPIResponse = await addPage(tenantId, createAPIPageData);
const page: APIPage = response.page;
console.log(`Created page ${page.urlId} with status ${response.status}`);
[inline-code-end]