从模板渲染 HTML 的前端，或不使用 FastComments 框架库的前端，可以通过 FastComments VanillaJS 脚本加载评论组件。模板将条目的 `sys.id` 写入评论组件容器上的 `data-entry-id` 属性，脚本将其作为 `urlId` 传递给评论组件。

将以下内容添加到渲染条目的模板中，位置为评论应出现的地方。将 `ENTRY_ID` 替换为输出条目 `sys.id` 的模板表达式。

[inline-code-attrs-start title = 'Contentful FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

如果您已登录 FastComments，上面的代码片段已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

对于 EU 区域的账户，请从 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 加载脚本，并在配置对象中添加 `region: 'eu'`。

在使用 `contentful` 库在浏览器中获取条目的单页应用中，直接将 `entry.sys.id` 传递给 `urlId`，而不是从属性中读取。

FastComments 还为其他前端框架提供了库。每个库都接受一个 `urlId` 选项，以相同的方式接收条目 ID：

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)