仍在运行 Joomla 3.9 或 3.10 的网站使用单独的软件包，即 FastComments for Joomla 3。它与适用于 Joomla 4.4 及更高版本的软件包具有相同的功能、设置和评论线程标识符，并且同样会替换 K2 项目上 K2 自带的评论功能。

它需要 Joomla 3.9 或 3.10 以及 PHP 5.6 或更高版本。K2 是可选的。

## 安装 Joomla 3 软件包

1. 从[最新的 Joomla 3 发布版本](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest)下载 `pkg_fastcomments-joomla3-<version>.zip`。
2. 在 Joomla 管理后台，进入 `Extensions > Manage > Install` 并上传该 ZIP 文件。
3. 按照确认消息中的链接进入 **Content - FastComments** 的设置页面，输入您的 Tenant ID 并保存。

该软件包会安装 **Content - FastComments** 插件、一个 **K2 - FastComments** 插件以及相同的四个模块。两个插件在安装时均已启用。新版本会显示在 `Extensions > Manage > Update` 下。

## K2 项目

安装 K2 后，FastComments 会在每个 K2 项目上替代 K2 自带的评论功能显示，并且评论数会显示在 K2 列表中。K2 插件使用 **Content - FastComments** 的设置，并遵循 K2 中每个分类和项目各自的 **Comments** 选项：关闭评论的项目将不会显示评论组件和评论数。页面同步和作者邮箱功能对 K2 项目的作用与对文章的作用相同。

**Content - FastComments** 的 **K2** 标签页用于设置每个项目的评论线程标识符。默认选项 **Item ID** 使用纯粹的 K2 项目 ID 作为线程名称，例如 `9263`。Disqus 和 JComments 的 K2 插件使用相同的标识符。而 **k2-item-ID** 则将其命名为 `k2-item-9263`。

## 从 Disqus 迁移 K2 评论

如果您的 K2 项目之前使用的是 Disqus 插件，请将 **K2 Thread Identifier** 保持为 **Item ID**。然后在您的 FastComments 账户中的 [Import](https://fastcomments.com/auth/my-account/manage-data/import) 页面导入您的 Disqus 导出文件，并勾选 **Use Disqus Identifiers instead of page URLs**。这样每个 K2 项目就会显示其原有的 Disqus 评论。

## 升级到 Joomla 4.4 或更高版本

在网站核心升级到 Joomla 4.4 之后，Joomla 3 软件包仍可继续使用，并且 Joomla 会在 `System > Update > Extensions` 下提供适用于 Joomla 4.4 及更高版本的软件包。您也可以[下载该软件包](https://github.com/FastComments/fastcomments-joomla/releases/latest)并直接覆盖安装 Joomla 3 软件包。它会保留插件设置，文章也会保留其评论线程标识符和评论。

<sup>注意！</sup>K2 仅能在 Joomla 3 上运行，因此在升级之前，K2 项目需要迁移到新的位置，例如 Joomla 文章。若要在迁移后保留项目的评论，请将新文章的 **Thread Identifier** 设置为该项目的原有标识符。

源代码和发布版本位于 [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy)。