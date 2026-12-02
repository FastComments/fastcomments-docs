打开条目模板，并在评论应出现的位置（通常在条目正文之后）添加以下代码。

[inline-code-attrs-start title = 'Craft CMS 条目模板代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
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
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在 [FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code) 中。

如果模板通过 `{% extends %}` 继承了布局，请将代码放在输出页面内容的 `{% block %}` 内。Twig 不允许继承其他模板的模板在块之外输出内容。

该代码片段使用了以下条目属性：

- `entry.id`：条目的元素 ID。它被用作 [urlId](/guide-customizations-and-configuration.html#url-id)，因此即使条目的 slug 或所属区块的 `Entry URI Format` 发生变化，评论线程仍会与该条目保持关联。
- `entry.url`：条目的完整 URL。FastComments 使用它在通知邮件和审核页面中链接到该条目。
- `entry.title`：条目的标题，会与评论线程一起存储，供审核工具使用。

`e('js')` 过滤器会对值进行转义，以防止标题或 URL 中的引号破坏 JavaScript 字符串。

保存模板并加载该区块中的一个条目，评论组件将出现在添加代码的位置。