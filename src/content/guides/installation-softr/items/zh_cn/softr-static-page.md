这些步骤适用于 Softr Classic 应用。

1. 在 Softr Studio 中打开应用，并进入需要添加评论的页面。
2. 添加一个块，选择 `Static`，然后选择 `Custom code`。
3. 打开该块的设置并粘贴以下代码：

[code-example-start config = {}; title = 'FastComments Softr 代码'; code-example-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。如果代码片段中的租户 ID 是 `demo`，请先登录并重新加载此页面，或者将 `demo` 替换为您的租户 ID。

点击 `Preview` 检查页面，然后发布应用。

该组件通过页面 URL 来识别评论线程，因此可以将相同的代码添加到多个静态页面，每个页面都会有自己的评论线程。对于包含 Item Details 块的页面，请改用[item详情](#softr-item-details)代码。