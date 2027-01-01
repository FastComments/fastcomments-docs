Softr Classic 应用在 `Settings`、`Advanced` 下提供单页应用（SPA）模式。该模式默认关闭。开启后，应用在页面之间切换时无需重新加载整个页面。

在 SPA 模式下，应用级页眉和页脚中的代码只在首次页面加载时运行一次。请将 FastComments 代码保留在每个页面的 Custom Code 块中，不要将其移至应用级自定义代码设置。

FastComments 脚本会在其元素从页面中移除时自动移除组件，因此本指南中的代码片段无需清理代码。