## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| id | string | はい |  |
| updateAPIPageData | UpdateAPIPageData | はい |  |

## レスポンス

戻り値: [`PatchPageAPIResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/PatchPageAPIResponse.ts)

## 例

[inline-code-attrs-start title = 'patchPage の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
// テナントの既存ページのメタデータを更新する
const tenantId: string = '5a3d5e2f8f3c1a2b3c4d5e6f';
const pageId: string = 'page-blog-post-42';

const updateData: UpdateAPIPageData = {
  url: 'https://example.com/blog/typescript-generics-guide',
  title: 'TypeScript Generics Guide',
  isPrivate: false
};

const response: PatchPageAPIResponse = await patchPage(tenantId, pageId, updateData);

// 必要に応じて、APIから返された更新後のページを確認する
const updatedPage: APIPage | undefined = response.page;
if (updatedPage) {
  console.log(`Updated page "${updatedPage.title}" with ID: ${updatedPage.id}`);
}
[inline-code-end]