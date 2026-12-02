此示例使用 Next.js App Router 和 [FastComments Next.js 库](/guide-lib-nextjs.html) `fastcomments-nextjs`，它支持 Next.js 13 到 16 以及 React 18 或 19。

[inline-code-attrs-start title = '安装 FastComments Next.js 库'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

下面的页面是路由 `/blog/[slug]` 的服务器组件。它假设博客文章是 slug 为 `blog` 的文件夹中的故事（story），因此文章的完整 slug 为 `blog/<slug>`。它使用 `StoryblokBlock` 渲染故事内容，然后渲染评论组件，并将故事的 UUID 作为 `urlId`：

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID（tenant ID）。否则，请将 `demo` 替换为您的租户 ID。

关于此示例的说明：

- `FastComments` 组件自身声明了 `'use client'`，因此可以直接从服务器组件渲染，无需包装器。
- 在此页面中，Storyblok API 客户端仅在服务器端运行，因此访问令牌不会发送到浏览器，`STORYBLOK_DELIVERY_API_TOKEN` 不需要 `NEXT_PUBLIC_` 前缀。
- `key` 属性使 React 在读者从一个故事导航到另一个故事时挂载一个新组件。
- 在 Next.js 15 及更高版本中，`params` 是一个 Promise。在 Next.js 13 和 14 中，它是一个普通对象，对其使用 `await` 会返回同一个对象。
- 对于欧盟地区的账户，请在 `FastComments` 组件上添加 `region="eu"`。此设置与 Storyblok 空间（space）所在的地区无关。

评论组件使用当前页面的 URL 作为通知邮件和审核页面的链接。要将评论关联到不同的 URL，请传入 `url` 属性。参见[评论如何与页面和文章关联](/guide-customizations-and-configuration.html#url-id)。

对于不使用 Next.js 的 React 应用程序，[React 库](/guide-lib-react.html)提供了 `FastCommentsCommentWidget` 组件，它接受相同的 `tenantId` 和 `urlId` 属性。

要让编辑选择哪些故事有评论以及组件在故事中出现的位置，可以改为从块（block）中渲染组件，如[为编辑添加 FastComments 块](#storyblok-fastcomments-block)中所述。