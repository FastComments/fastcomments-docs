1. 在 Podpage 仪表板中，进入 `Pages` 并打开应包含评论的自定义页面。要创建新页面，请进入 `Pages` > `Add Custom Page` 并输入 `Page Title`。
2. 在页面内容编辑器中，点击 `<>` 按钮切换到 HTML 源码视图。
3. 将以下代码粘贴到评论应出现的位置，例如页面最后一个段落之后：

[code-example-start config = {}; title = 'FastComments Podpage 代码'; code-example-end]

4. 点击 `Save`。
5. 在您的网站上查看该页面，以确认评论组件已显示。

如果您已登录 FastComments，上述代码片段中已包含您的租户 ID。如果代码片段中的租户 ID 为 `demo`，请登录并重新加载此页面，或者将 `demo` 替换为您的租户 ID。

如果页面编辑器中开启了 `Draft Mode`，对现有页面的更改将保存到草稿中。点击 `Publish` 即可让访问者看到这些更改。

该代码片段同时包含评论组件渲染到的元素以及加载它的脚本。无需在页面的 `Custom Javascript Code` 字段中添加任何内容，也无需在 `Design` > `Advanced Design` 中的全站 `Custom Code` 面板中添加任何内容。