两个构建器使用相同的代码，并且每个需要评论的页面都使用该代码：

[inline-code-attrs-start title = 'FastComments beehiiv 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在[账户代码页面](https://fastcomments.com/auth/my-account/get-acct-code)上。

#### 评论线程

代码使用页面路径（例如 `/community`）作为标识评论线程的 `urlId`。查询参数不属于路径的一部分。通过带有 `utm_source` 等参数的电子邮件链接访问的读者，与直接打开页面的读者看到的是同一个线程。

如果页面的 slug 发生变化，其路径也会变化，将使用新的线程。

如果一个 FastComments 账户用于多个 beehiiv 网站，请为每个网站添加不同的前缀，例如 `urlId: 'my-newsletter' + path`。否则，两个网站上路径相同的页面将共享一个线程。详情请参阅 [URL ID](/guide-customizations-and-configuration.html#url-id)。

#### 无需页面加载的导航

beehiiv 的文档没有说明已发布的网站是否为每个页面加载新文档，或者访问者在页面之间切换时脚本是否会重新运行。该代码每秒检查两次页面路径。当路径发生变化时，它会移除组件并为新路径加载线程。