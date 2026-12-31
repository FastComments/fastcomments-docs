代码片段编辑器将打开。在内容区域上方，选择 `Code View`，然后将以下代码粘贴到内容区域中：

[inline-code-attrs-start title = 'DropInBlog FastComments 智能代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

当您登录 FastComments 后，代码片段中的 `demo` 会被替换为您的租户 ID。如果它仍然显示 `tenantId: 'demo'`，请登录并重新加载此页面，或者将 `demo` 替换为您的租户 ID。

在右侧的 `Snippet Name` 下，输入一个名称，例如 `FastComments`。该名称仅在 DropInBlog 内部显示。保持 `Active` 处于开启状态。

<div class="screenshot white-bg">
    <div class="title">代码片段编辑器中的 FastComments 代码</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="粘贴到 DropInBlog 智能代码片段编辑器 Code View 中的 FastComments 代码" />
</div>

保存代码片段后，编辑器会重新格式化代码，并在 `<div>` 内添加一个 `<br>`。这不会影响评论区。