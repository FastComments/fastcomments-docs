在主题 HTML 中，找到闭合的 `{/block:Posts}` 标签。Tumblr 会为每篇文章渲染一次 `{block:Posts}` 和 `{/block:Posts}` 之间的所有内容。将以下代码直接粘贴到 `{/block:Posts}` 之前：

[inline-code-attrs-start title = 'Tumblr FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

当你登录 FastComments 后，该代码片段中的 `demo` 会被替换为你的租户 ID。如果它仍然显示 `tenantId: 'demo'`，请登录并重新加载此页面，或者将 `demo` 替换为你的租户 ID。

要查看结果，请点击 `Update Preview`。完成后，点击返回箭头，然后点击 `Save`。

这段代码的工作原理如下：

- `{block:PermalinkPage}` 仅在文章永久链接页面上渲染其内容，因此该组件不会被添加到列出多篇文章的页面上。
- `{PostID}` 是文章的数字 ID，并被用作 `urlId`。即使文章的永久链接发生变化，评论线程仍会保持与该文章的关联。
- `{JSPermalink}` 以 JavaScript 字符串的形式输出文章的永久链接，包括引号。它被存储为通知和管理工具中指向该文章的链接。

要将组件放置在永久链接页面的其他位置，请将代码移动到 `{block:Posts}` 块内的其他位置。