Podpage 的可视化编辑器在页面保存时可能会重写手写的 HTML。Podpage 将 `<>` 源码视图描述为适合嵌入内容和小片段，并为 HTML 必须保持原样的页面提供了代码编辑器。

如果小部件在页面编辑后不再显示，可能是可视化编辑器修改了 FastComments 代码。为防止这种情况，请将页面切换到代码编辑器：

1. 在 Podpage 仪表板中，进入 `Pages`，打开自定义页面，然后点击 `Edit Page`。
2. 点击编辑器顶部的 `Switch to the code editor`。Podpage 会保存页面并在代码编辑器中重新打开它。
3. 检查 FastComments 代码是否完整，如果不完整请重新粘贴。
4. 点击 `Save`。

切换回可视化编辑器可能会导致它在页面首次保存时重写或删除页面 HTML 的部分内容。

#### Canvas 页面

将 `Page Style` 设置为 `Canvas` 的自定义页面没有内容列，因此小部件会填满页面的整个宽度。Podpage 页面加载 Bootstrap 4，因此可以通过将 FastComments 代码放置在带有 `container` 类的元素内，使小部件具有标准的内容宽度：

[inline-code-attrs-start title = 'Canvas 页面的容器'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Paste the FastComments code here -->
</div>
[inline-code-end]