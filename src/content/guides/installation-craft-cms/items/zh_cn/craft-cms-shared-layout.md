当多个区块共享同一个布局模板时，可以将评论组件添加到布局中一次，而不是分别添加到每个条目模板中。布局也会为不属于任何条目的模板进行渲染，因此请将代码包裹在 `entry` 变量的检查中：

[inline-code-attrs-start title = 'Craft CMS 布局代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

当 Craft 渲染条目 URL 的请求时，会提供 `entry` 变量。这包括单一区块中的条目，例如作为单一区块构建的首页，因此这些页面也会显示评论组件。要将评论限制在特定区块，请按照[将组件添加到条目模板](#craft-cms-add-widget)中的说明，将组件添加到这些区块的模板中。

使用 `{% set %}` 自行定义名为 `entry` 变量的模板也会通过此检查。

请使用本方法或按区块方法中的一种，不要同时使用两者，以免评论组件在同一页面上输出两次。