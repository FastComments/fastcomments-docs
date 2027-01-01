这些步骤适用于高级网站构建器（Advanced Website Builder）。它们将组件添加到一个页面。

1. 前往 `Website`，然后 `Overview`，并在高级构建器中打开设计。
2. 打开需要显示评论的页面。
3. 点击左侧面板中的 `+` 图标以打开元素（Elements）模态框。
4. 在 `Advanced blocks` 下，将 `HTML` 拖动到画布上应显示评论的位置。
5. 选中该 HTML 块，并在右侧面板中点击 `Configure`。
6. 打开 `Code` 标签页并粘贴 [FastComments 代码](#beehiiv-code)。
7. 点击 `Save` 返回画布。
8. 点击 `Publish` 旁边的箭头，并选择 `Preview draft site` 以检查页面。
9. 点击 `Publish`，然后 `Publish to live site`。

beehiiv 要求 HTML 块的内容以单个容器 `div` 开头。FastComments 代码满足此要求。请勿在容器之外添加元素。

交互元素在编辑器中不会运行。请在预览或正式网站上检查该组件。