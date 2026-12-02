在主题代码中，找到 `<data:post.body/>` 标签。Blogger 会用每篇文章的内容替换此标签。将以下代码直接粘贴在其后面：

[inline-code-attrs-start title = 'Blogger FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

当您登录 FastComments 后，代码片段中的 `demo` 会被替换为您的租户 ID。如果它仍然显示 `tenantId: 'demo'`，请登录并重新加载此页面，或者将 `demo` 替换为您的租户 ID。

点击 `Save` 保存主题。

该代码的工作原理如下：

- `<b:if cond='data:blog.pageType == "item"'>` 将评论组件限制在单篇文章页面。Blogger 对文章页面报告的页面类型为 `item`，主页为 `index`，归档页面为 `archive`，因此该组件不会在列出多篇文章的页面上渲染。
- `expr:` 属性将文章 ID、永久链接和标题写入容器元素。`data:post.id` 是文章的数字 ID，并被用作 `urlId`，因此即使文章的永久链接发生变化，评论线程仍会保持与该文章的关联。`data:post.url` 被存储为通知和审核工具中指向该文章的链接。
- Blogger 主题是 XML 文档。`//<![CDATA[` 和 `//]]>` 这两行将脚本标记为字符数据，以防止主题解析器将其当作标记语言来读取。

如果主题中包含多个 `<data:post.body/>`，只需在其中一个后面添加代码。该组件会渲染到页面上第一个 id 为 `fastcomments-widget` 的元素中。

打开任意已发布的文章，确认评论组件出现在文章内容下方。