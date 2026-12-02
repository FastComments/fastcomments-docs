从模板渲染 HTML 的前端，或未使用 FastComments 框架库的前端，可以通过 FastComments VanillaJS 脚本加载评论组件。模板将文章的 `uuid` 写入评论组件容器上的 `data-story-uuid` 属性，脚本将其作为 `urlId` 传递给评论组件。

在渲染文章的模板中，将以下内容添加到评论应出现的位置。将 `STORY_UUID` 替换为输出文章 `uuid` 的模板表达式。

[inline-code-attrs-start title = 'Storyblok FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

对于欧盟地区的账户，请从 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 加载脚本，并在配置对象中添加 `region: 'eu'`。

在浏览器中获取文章的单页应用中，直接将 `story.uuid` 传递给 `urlId`，而不是从属性中读取。`@storyblok/api-client` 支持当前版本的 Chrome、Edge、Firefox 和 Safari。

FastComments 还为其他前端框架提供了库。每个库都接受一个 `urlId` 选项，以同样的方式接收文章的 UUID：

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)