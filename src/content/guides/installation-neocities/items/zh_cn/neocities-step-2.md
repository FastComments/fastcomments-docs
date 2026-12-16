将以下代码粘贴到文件中评论区域应出现的位置，例如直接放在 `</body>` 结束标签之前：

[inline-code-attrs-start title = 'Neocities FastComments 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

当您登录 FastComments 后，该代码片段中的 `demo` 会被替换为您的租户 ID。如果它仍然显示 `tenantId: 'demo'`，请登录并重新加载此页面，或者将 `demo` 替换为您的租户 ID。

`<div>` 是组件渲染的容器。要将评论区域放置在页面的其他位置，请移动该 `<div>`，并将两个 `<script>` 标签保留在其后面。