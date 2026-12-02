可视化编辑器会在 iframe 中加载前端的预览 URL（在 Settings > Visual Editor 下设置）。Storyblok 要求预览必须通过 HTTPS 提供。FastComments 评论组件在该页面中的运行方式与在公开站点上相同，因此它同样受域名检查的约束。

在可视化编辑器中处理评论组件有两种方式。

#### 在可视化编辑器中显示评论组件

将预览 URL 的域名添加到你的 FastComments 账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)。预览中的评论组件会加载与公开页面相同的评论线程，因为两处的 `urlId` 都是故事的 UUID。从预览中发布的评论就是该线程上的真实评论。

#### 在可视化编辑器中隐藏评论组件

可视化编辑器会向预览 URL 附加查询参数，其中包括 `_storyblok`，它包含正在编辑的故事的数字 ID。前端可以检查该参数并跳过评论组件。在[为编辑者添加 FastComments 区块](#storyblok-fastcomments-block)中的路由里，省略 `storyUuid` 即可使该区块不渲染任何内容：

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

读取 `searchParams` 会使 Next.js 在请求时而非构建时渲染该页面。如果预览作为单独的部署运行，则可以改为检查仅在该部署上设置的环境变量，这样公开页面仍可保持静态。

本示例仅展示了评论处理部分。关于在可视化编辑器中加载草稿内容和实时更新，请参阅 [Storyblok 的 Next.js 可视化预览指南](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview)。