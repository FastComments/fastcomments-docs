若要讓編輯者能針對個別內容條目開啟或關閉留言功能，請在內容類型中新增一個布林（Boolean）欄位，並在前端渲染小工具之前檢查該欄位。

#### 在內容模型中新增欄位

1. 在 Contentful 網頁應用程式中，前往 Content model 分頁並開啟內容類型，例如 Blog Post。
2. 點擊 Add field 並選擇 Boolean。
3. 輸入 `Comments Enabled` 作為名稱，並確認欄位 ID 為 `commentsEnabled`。
4. 點擊 Add and configure。您可以在 Default value 分頁中選擇性設定預設值。Contentful 會在條目建立時套用預設值。
5. 點擊 Confirm，然後點擊 Save 以儲存內容類型。

#### 在前端檢查該欄位

以下版本的 Next.js 頁面會渲染小工具，除非該條目的 `commentsEnabled` 欄位為 `false`。在該欄位存在之前建立的條目（即沒有該欄位值的條目）則會顯示留言。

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

如果您已登入 FastComments，上述程式碼片段會包含您的租戶 ID。否則，請將 `demo` 替換為您的租戶 ID。

若只想在編輯者將欄位設為 `true` 的條目上顯示留言，請改用 `post.fields.commentsEnabled === true`。

隱藏小工具並不會刪除該條目的留言。當欄位改回原設定時，現有的留言串會再次顯示，因為它仍儲存在該條目 ID 之下。

若要允許閱讀現有留言但防止新增留言，請保留小工具並向元件傳遞 `readonly={true}`，而不是將其隱藏。請參閱 [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly)。