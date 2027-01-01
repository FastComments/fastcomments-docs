Elementor 的 HTML 小部件支持 HTML、CSS 和 JavaScript，并包含在免费的 Elementor 插件中（[HTML 小部件](https://elementor.com/help/html-widget/)）。可以使用它为单个页面（例如落地页）添加评论，而无需使用 FastComments 插件。

默认情况下，只有管理员可以使用 HTML 小部件。可以在 Elementor 的角色管理器中更改此设置。

1. 在 Elementor 编辑器中打开该页面。
2. 将 `HTML` 小部件从小部件面板拖动到评论应出现的位置。
3. 将以下代码粘贴到 `HTML Code` 字段中：

[code-example-start config = {}; title = 'FastComments Elementor 代码'; code-example-end]

发布页面，如果页面已发布则进行更新。

如果您已登录 FastComments，上面的代码片段中包含您的租户 ID。如果代码片段中的租户 ID 是 `demo`，请登录并重新加载此页面，或者将 `demo` 替换为[您的租户 ID](https://fastcomments.com/auth/my-account/get-acct-code)。

#### 评论线程

该代码片段通过页面 URL 识别评论线程，因此可以将相同的代码粘贴到多个页面中，每个页面都有自己的线程。要在 URL 更改时保留线程，请在配置中设置 [URL ID](/guide-customizations-and-configuration.html#url-id)，并在每个页面上使用不同的值。

#### 每个页面只使用一种方法

HTML 小部件不会移除 WordPress 评论区域。如果页面同时显示 WordPress 评论区域，请在页面设置中关闭 `Allow Comments`。

不要将代码片段添加到通过 FastComments 插件显示评论的文章中。插件通过 WordPress 文章 ID 识别线程，而代码片段通过页面 URL 识别线程，因此两者会显示不同的线程。插件的定时同步不会将通过代码片段发布的评论复制到 WordPress 数据库中。