带有代码的博客文章模板（带有 `templateType: blog_post` 注解的模板文件）可以通过 HubL 渲染该组件。此方法将 `urlId` 设置为文章 ID，即使文章的 URL slug 发生变化，该 ID 也保持不变。

在设计管理器中创建和编辑模板需要 HubSpot 中的 Design tools 权限。

1. 在您的 HubSpot 账户中，前往 `Content` > `Design Manager`。如果您的账户显示 `More` 菜单，请前往 `More` > `Content` > `Design Manager`。
2. 在查找器中，点击您的博客所使用的博客文章模板。该模板将显示在代码编辑器中。
3. 找到输出 HubSpot 评论模块的代码块。在 HubSpot 的 boilerplate 主题中，它看起来像这样：

[inline-code-attrs-start title = '博客文章模板中的 HubSpot 评论模块'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. 将该代码块替换为下面的代码片段。如果模板中没有评论代码块，请在输出 `content.post_body` 的元素之后添加该代码片段。

[inline-code-attrs-start title = 'HubSpot 博客文章模板代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. 使用 `Preview` 下拉菜单检查模板，然后点击 `Publish changes`。

将 `demo` 替换为您的租户 ID，该 ID 显示在 [FastComments 账户中的代码片段页面](https://fastcomments.com/auth/my-account/get-acct-code)。

该代码片段使用了以下 HubL 变量：

- `content.id`：博客文章的唯一 ID。它被用作 [urlId](/guide-customizations-and-configuration.html#url-id)，因此每篇文章都有自己的评论线程。
- `content.absolute_url`：文章的完整 URL。FastComments 使用它在通知邮件和审核页面中链接到该文章。
- `content.name`：文章标题，与评论线程一起存储，供审核工具使用。

`escape_js` 过滤器会对值进行转义，以防止标题或 URL 中的引号破坏 JavaScript 字符串。

如果博客文章模板属于无法直接编辑的主题，例如从 HubSpot 市场安装的主题，HubSpot 的[子主题文档](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes)介绍了如何创建子主题并覆盖父主题的模板。一个账户可以拥有的子主题数量取决于其 HubSpot 订阅。