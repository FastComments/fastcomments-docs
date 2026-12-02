視覺編輯器會在 iframe 中載入前端預覽 URL，該 URL 在 Settings > Visual Editor 下設定。Storyblok 要求預覽必須透過 HTTPS 提供。FastComments 留言組件在該頁面中的運作方式與在公開網站上相同，因此同樣受到網域檢查的限制。

在視覺編輯器中處理留言組件有兩種方式。

#### 在視覺編輯器中顯示留言組件

將預覽 URL 的網域加入您 FastComments 帳戶的[網域設定頁面](https://fastcomments.com/auth/my-account/configure-domains)。預覽中的留言組件會載入與公開頁面相同的討論串，因為兩處的 `urlId` 都是該故事的 UUID。從預覽發布的留言會成為該討論串上的真實留言。

#### 在視覺編輯器中隱藏留言組件

視覺編輯器會在預覽 URL 後附加查詢參數，包括 `_storyblok`，其中包含正在編輯的故事的數字 ID。前端可以檢查此參數並跳過留言組件。在[為編輯者新增 FastComments Block](#storyblok-fastcomments-block) 的路由中，省略 `storyUuid` 即可讓該區塊不渲染任何內容：

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

讀取 `searchParams` 會使 Next.js 在請求時而非建置時渲染頁面。如果預覽以獨立部署的方式執行，也可以改為檢查僅在該部署上設定的環境變數，這樣可保持公開頁面為靜態。

此範例僅展示留言的處理方式。在視覺編輯器中載入草稿內容與即時更新的內容，請參閱 [Storyblok 的 Next.js 視覺預覽指南](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview)。