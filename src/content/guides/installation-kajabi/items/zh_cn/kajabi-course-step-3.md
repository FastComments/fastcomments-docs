在模板编辑器中打开 Lesson 页面后：

1. 在左侧边栏中，选择 `Lesson Body` 部分。
2. 点击 `Add Content`，并选择 `Code` 作为内容类型。
3. 将以下代码粘贴到 Code 块中。
4. 点击 `Save`。

[code-example-start config = {}; title = 'Kajabi 评论代码'; isFunctional = false; code-example-end]

如果代码片段中包含 `tenantId: 'demo'`，说明您尚未登录 FastComments。请登录后重新复制代码片段，或者将 `demo` 替换为您的租户 ID。

该代码会在课程的每个课程页面上渲染。当未设置 `urlId` 时，组件会使用当前页面的地址作为评论线程标识符，因此每个课程都有独立的评论线程。