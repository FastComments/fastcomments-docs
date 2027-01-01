创建一个只包含小部件代码的模板，以便多种页面类型都能使用它。在使用 `wagtail start mysite` 创建的项目中，项目级模板位于 `mysite/templates/`。创建 `mysite/templates/includes/fastcomments.html`，内容如下：

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在[您的 FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code)里。

如果您的 FastComments 账户位于欧盟区域，请从 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 加载脚本，并在配置对象中添加 `region: 'eu'`。

#### 模板中的值

- `page.pk` 是页面的 ID。它被用作 [urlId](/guide-customizations-and-configuration.html#url-id)，用于标识评论线程。当页面的 slug 发生变化时，线程仍保持与页面的关联。
- `fullpageurl` 输出页面的绝对 URL。FastComments 在通知邮件和审核链接中使用它。
- `page.title` 会与线程一起存储，供审核工具使用。

`stringformat:"s"` 过滤器输出不带数字格式化的 ID。如果启用了 Django 的 `USE_THOUSAND_SEPARATOR` 设置，`{{ page.pk }}` 可能会渲染为 `1,234`，这会改变线程的标识。`escapejs` 过滤器会转义引号和其他字符，以防止标题或 URL 破坏 JavaScript 字符串。

#### 站点主机名

Wagtail 根据站点记录的 `Hostname` 和 `Port` 构建绝对 URL，站点记录在 Wagtail 管理后台的 `Settings` → `Sites` 中编辑。新建的 Wagtail 项目有一个主机名为 `localhost` 的站点记录。将主机名设置为您的域名，如果站点使用 HTTPS，则将端口设置为 `443`。使用任何其他端口时，Wagtail 生成的 URL 都会以 `http://` 开头。

对于不属于任何站点记录的页面，Wagtail 不会返回 URL。在这种情况下，模板会省略 `url`。

#### 预览

当编辑者预览页面时，Wagtail 会将 `request.is_preview` 设置为 true，因此模板在预览中不会输出小部件。尚未保存的新页面还没有 ID，因此其预览中没有可加载的线程。请使用已发布的页面来检查小部件。