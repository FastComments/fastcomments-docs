本节适用于未分配 Elementor 单篇文章模板的文章。文章内容可以在 WordPress 编辑器中撰写，也可以使用 Elementor 构建。

主题的模板会输出文章内容，其后是评论区，而 FastComments 插件会替换该评论区。无需在 Elementor 中进行任何更改。Elementor 的 Hello Elementor 主题会在文章和页面的内容下方输出评论模板。

#### 页面布局

`Page Layout` 设置决定是否使用主题的模板。要查看该设置，请在 Elementor 编辑器中打开文章，并点击顶栏中的页面设置图标。

- `Theme` 使用主题定义的布局，如果主题包含评论区，则其中也会包含评论区。
- `Default` 使用在 Elementor 站点设置中选择的布局。
- `Elementor Canvas` 和 `Elementor Full Width` 仅输出在 Elementor 中构建的内容，可包含或不包含网站的页眉和页脚。它们不会输出评论区。

如果使用 `Elementor Canvas` 或 `Elementor Full Width` 的文章或页面上缺少评论，请选择 `Theme`，或使用 [HTML 小部件](#elementor-html-widget) 添加评论。