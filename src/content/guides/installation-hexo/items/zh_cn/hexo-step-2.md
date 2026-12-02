将以下代码复制到 `scripts/fastcomments.js` 中：

[inline-code-attrs-start title = 'Hexo FastComments 脚本'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

该脚本的行为如下：

- `hexo.extend.injector.register` 会在每个生成的页面的 `</body>` 结束标签之前插入 HTML。
- 第三个参数 `post` 将注入范围限制在文章页面，即 Hexo 的 `is_post()` 辅助函数返回 `true` 的页面。首页、归档页、分类页、标签页和独立页面不会收到该评论组件。如果文章在其 front-matter 中设置了不同的 `layout`，则会按该布局名称而非 `post` 进行匹配。
- 评论组件容器会被放置在页面上第一个 `<article>` 元素之后。如果主题未使用 `<article>` 元素，则容器会被添加到页面 body 的末尾。
- `urlId` 被设置为文章的路径，例如 `/2026/01/15/hello-world/`。文章的评论线程由此路径标识，因此本地预览服务器和已部署站点上会加载相同的评论线程。如果您之后更改了 `_config.yml` 中的 `permalink` 或 `root` 设置，路径会发生变化，现有的评论线程将不再与其文章匹配。

注入的值在 Hexo 启动时只生成一次，因此代码通过 `window.location.pathname` 在浏览器中读取页面路径，而不是使用诸如 `page.path` 之类的模板变量。