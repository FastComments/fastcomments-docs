放置在 Duda 网站页眉或页脚中的 HTML 小部件会显示在网站的所有页面上。

在 Duda 编辑器中打开网站。在侧边栏中，点击 `Add`，然后点击 `Elements`。搜索 `HTML`，然后将 HTML 小部件拖动到网站页脚的行或列中。

右键点击该小部件并选择 `Edit Content`。在 flex 模式或 Editor 2.0 中，从小部件的浮动菜单打开内容编辑器。将以下代码粘贴到内容编辑器中：

[code-example-start config = {}; title = 'FastComments Duda 全页面代码'; code-example-end]

发布网站。每个页面都有自己独立的评论线程，因为该小部件通过页面 URL 来识别线程。

该小部件也会出现在不需要评论的页面上，例如联系页面。若要仅在选定的页面上显示评论，请改用[特定页面](#duda-page-step-1)方法。