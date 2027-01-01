在 Elementor 的 Theme Builder 中创建的 Single Post 模板会替换其适用文章的主题模板。主题的评论区并不属于 Elementor 模板的一部分，因此模板需要使用 Elementor 的 Post Comments 小部件。Theme Builder 和 Post Comments 小部件需要 Elementor Pro。

#### 添加 Post Comments 小部件

1. 在 WordPress 管理后台，前往 `Elementor > Theme Builder`。
2. 选择 Single Post 模板并点击 `Edit`。要创建模板，请点击 `Single Post` 旁边的加号。
3. 将 `Post Comments` 小部件从小部件面板拖动到评论应显示的位置，例如 `Post Content` 小部件下方。
4. 在小部件的 `Content` 选项卡中，保持 `Skin` 设置为 `Theme Comments`，`Source` 设置为 `Current Post`。
5. 点击 `Publish`。对于新模板，请添加一个选择其适用文章的显示条件，然后点击 `Save & Close`。

`Theme Comments` 是该小部件唯一的皮肤。它会输出 WordPress 评论模板，而 FastComments 插件会用 FastComments 小部件替换该模板。当 `Source` 设置为 `Current Post` 时，每篇文章都会显示自己的评论线程。当 `Source` 设置为 `Custom` 时，使用该模板的每篇文章都会显示你所选的那一篇文章的评论线程。

打开一篇已发布的文章以检查结果。每个模板只添加一个 Post Comments 小部件，因为插件在每页只显示一个评论小部件。

#### 如果模板未被应用

Single Post 模板仅适用于在页面设置中使用 `Default Template` 的文章。设置为 Canvas、Full Width 或其他模板的文章不会使用它，即使它们符合显示条件（[创建 Single Post 模板](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)）。