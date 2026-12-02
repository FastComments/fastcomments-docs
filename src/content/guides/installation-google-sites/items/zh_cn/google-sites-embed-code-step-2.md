将以下代码粘贴到嵌入代码框中，然后点击 **Next** 和 **Insert**。

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments 代码'; code-example-end]

为每个页面更改两个高亮的值：

- `urlId` 标识评论线程。在每个页面上使用不同的值，例如 `'about-page'` 或 `'contact-page'`。使用相同 `urlId` 的页面会显示相同的线程。
- `url` 是页面发布后的地址。它用于指向该页面的链接，例如在通知邮件中。

Google Sites 在由 Google 域名提供的独立框架中运行嵌入代码，而不是在您站点的页面地址上。如果没有 `urlId`，小部件将使用该框架的地址，而该地址在每次页面加载时都会变化，因此将无法再次找到该线程。请在每个嵌入中都设置 `urlId`。