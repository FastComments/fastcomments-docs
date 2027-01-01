WordPress 会为每篇文章和页面存储是否允许评论。Elementor 的文档说明，Post Comments 小部件仅在允许评论时才能正常工作（[Post Comments 小部件](https://elementor.com/help/post-comments-widget/)）。某些主题在评论不被允许且文章没有评论时，也会省略评论部分。

在以下位置可以允许评论：

- 单篇文章或页面，在 Elementor 中：打开页面设置并开启 `Allow Comments`。
- 单篇文章或页面，在 WordPress 中：在 `Posts` 或 `Pages` 屏幕上，点击 `Quick Edit`，勾选 `Allow Comments`，然后点击 `Update`。
- 多篇文章或页面：在 `Posts` 或 `Pages` 屏幕上，选择相应项目，在批量操作下拉菜单中选择 `Edit`，然后点击 `Apply`。将 `Comments` 设置为 `Allow` 并点击 `Update`。
- 新文章：前往 `Settings > Discussion` 并勾选允许人们对新文章发表评论的选项。现有文章保留各自的设置。

当某篇文章的评论被关闭而其模板仍然输出评论部分时，FastComments 小部件会以只读方式显示现有评论。