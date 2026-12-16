相同的代码可以原样粘贴到每个需要评论的页面中。每个页面都会获得自己的评论线程，通过页面的地址来标识。

Neocities 在提供 HTML 文件时不带 `.html` 扩展名，并将 `/about.html` 重定向到 `/about`。因此每个页面只有一个地址和一个线程。

Neocities 没有页面模板，因此代码需要分别添加到每个 HTML 文件中。使用静态站点生成器构建并上传到 Neocities 的网站，可以将代码一次性放置在生成器的布局文件中。

## 文件重命名时保留评论线程

重命名或移动文件会改变页面的地址。此时页面会显示一个新的空线程，而现有的评论仍附着在旧地址上。

要让评论始终附着在页面上而不受文件名影响，请设置一个固定的 `urlId`：

[inline-code-attrs-start title = '带有固定 urlId 的 Neocities FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

每个页面使用不同的 `urlId`。使用相同 `urlId` 的页面会显示相同的线程。详情请参阅[评论如何与页面和文章关联](/guide-customizations-and-configuration.html#url-id)。