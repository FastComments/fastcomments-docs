博客设置的 `Templates`（模板）选项卡中有 `Header HTML` 和 `Footer HTML` 部分。HubSpot 通过 `standard_footer_includes` HubL 变量输出 Footer HTML，页面模板和博客模板必须将该变量放置在闭合的 `</body>` 标签之前。添加到那里的代码会在每篇文章上运行，无需编辑博客文章模板。

1. 在您的 HubSpot 账户中，点击顶部导航栏中的设置图标。
2. 在左侧边栏中，前往 `Content`（内容）> `Blog`（博客）。
3. 如果账户中有多个博客，请在 `Current view`（当前视图）下拉菜单中选择该博客。
4. 点击 `Templates`（模板）选项卡。
5. 选择 `Use custom header/footer HTML for blog posts`（为博客文章使用自定义页眉/页脚 HTML）。如果不选择此选项，Footer HTML 也会应用于博客列表页面，该页面随后会显示自己的评论线程。
6. 将下面的代码片段粘贴到博客文章的页脚 HTML 中。
7. 点击左下角的 `Save`（保存）。

[inline-code-attrs-start title = 'HubSpot 博客页脚 HTML 代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // 该组件会被插入到匹配此选择器的第一个元素之后。
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在 [FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code)里。

该脚本会将组件放置在页面上第一个 `<article>` 元素之后。如果您的博客文章模板没有将文章包裹在 `<article>` 元素中，请将 `afterSelector` 设置为一个匹配评论应跟随的元素的 CSS 选择器，例如文章正文容器。如果没有元素匹配，组件将被追加到 `<main>` 元素的末尾，或者在没有 `<main>` 元素时追加到页面末尾。

如果页面上已存在 ID 为 `fastcomments-widget` 的元素，脚本会将组件渲染到该元素中。

`urlId` 被设置为页面路径，因此每篇文章都有自己的评论线程，查询参数或不同域名不会创建单独的线程。更改文章的 URL slug 会改变其路径，从而为该文章开启一个新的空线程。[编码的博客文章模板](#hubspot-blog-post-template)方法则改为通过文章 ID 来标识线程。