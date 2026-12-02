要让编辑能够为单个条目开启或关闭评论，请在内容类型中添加一个布尔字段，并在前端渲染组件之前检查该字段。

#### 在内容模型中添加字段

1. 在 Contentful Web 应用中，进入 Content model 标签页并打开内容类型，例如 Blog Post。
2. 点击 Add field 并选择 Boolean。
3. 输入 `Comments Enabled` 作为名称，并确认字段 ID 为 `commentsEnabled`。
4. 点击 Add and configure。可选：在 Default value 标签页中设置默认值。Contentful 会在条目创建时应用默认值。
5. 点击 Confirm，然后点击 Save 保存内容类型。

#### 在前端检查该字段

以下版本的 Next.js 页面会渲染评论组件，除非该条目的 `commentsEnabled` 字段为 `false`。在该字段存在之前创建的、且没有该字段值的条目，仍然会显示评论。

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

如果只想在编辑将字段设置为 `true` 的条目上显示评论，请改用 `post.fields.commentsEnabled === true`。

隐藏组件不会删除该条目的评论。当字段改回原值时，现有的评论串会再次显示，因为它仍然存储在该条目 ID 下。

如果希望在允许阅读现有评论的同时禁止发表新评论，请保留组件并传递 `readonly={true}` 给组件，而不是将其隐藏。参见 [禁止新回复并禁用投票](/guide-customizations-and-configuration.html#readonly)。