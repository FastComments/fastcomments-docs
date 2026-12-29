智能代码片段适用于通过 JS 嵌入方式添加 DropInBlog 的网站，即 DropInBlog 中 `Code & Layout` 的 `Blog Script` 和 `Blog Container`。这是推荐的方法，因为 DropInBlog 会将评论区直接放置在文章内容之后。

使用 JS 嵌入的网站也可以改为将 FastComments 代码添加到自己的页面中，与 DropInBlog 代码并排放置。当评论区需要放置在博客容器之外时使用此方法，例如放置在 DropInBlog 不渲染的页面布局部分。请勿同时使用两种方法，否则评论区会被添加两次。

DropInBlog 在同一页面上显示文章列表和每篇文章，并通过在地址中添加 `?p=` 和文章的 slug 来打开文章。以下代码仅在地址包含 `?p=` 时才加载评论区，因此文章列表和分类页面不会显示评论区。如果博客使用 DropInBlog 的 SEO Supercharger 来实现简洁的文章 URL，则地址不包含 `?p=`，此时请改用智能代码片段。

将代码粘贴到博客页面的 HTML 中，直接放在 `Blog Container` 之后：

[inline-code-attrs-start title = '带有 FastComments 的 DropInBlog JS 嵌入'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

第一行是页面上已有的 `Blog Container`。请将 DropInBlog 的 `Blog Script` 保留在原处。

使用此方法时，评论区会显示在 DropInBlog 为文章渲染的所有内容之下，包括 `Back to Blog` 链接和相关文章。若要将其直接显示在文章内容之后，请使用智能代码片段。