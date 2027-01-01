每个页面都有自己独立的评论线程。默认情况下，评论组件通过页面 URL 来识别线程，因此同一段代码可以粘贴到多个自定义页面中。

更改页面的 slug，或将自定义域名连接到网站，都会改变页面 URL。此时页面将显示一个全新的空线程。为了在 URL 变化时保持同一个线程，请将 `urlId` 设置为一个固定值：

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = '使用固定线程 ID 的 FastComments Podpage 代码'; code-example-end]

在每个页面上使用不同的 `urlId` 值。具有相同值的页面会显示相同的评论。请在页面收到评论之前设置该值，因为在页面 URL 下留下的评论不会出现在新的 `urlId` 下。

更多信息请参阅 [urlId 文档](/guide-customizations-and-configuration.html#url-id)。