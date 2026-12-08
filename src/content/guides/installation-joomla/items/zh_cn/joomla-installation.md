FastComments Joomla 扩展为 Joomla 文章添加实时评论、在线聊天、协作聊天和图片聊天功能。它支持 Joomla 4.4、5 和 6。对于 Joomla 3 网站（包括 K2 项目的评论），请参阅 [Joomla 3 和 K2](#joomla-3-and-k2)。

该扩展是一个单独的安装包，包含：

- **Content - FastComments**，一个插件，用于在文章中添加评论组件，并在文章列表中显示评论数
- **FastComments - Widget**，一个模块，可将评论、在线聊天、协作聊天或图片聊天放置在任何页面上
- **FastComments - Recent Comments**、**Recent Discussions** 和 **Top Pages** 模块
- 插件和模块共用的共享库

<div class="screenshot white-bg">
    <div class="title">Joomla 文章下方的评论</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Joomla 文章下方的评论" />
</div>

## 安装安装包

1. 从[最新版本](https://github.com/FastComments/fastcomments-joomla/releases/latest)下载 `pkg_fastcomments-<version>.zip`。请使用安装包 ZIP 文件，而不是"Source code"压缩包，后者无法安装。
2. 在 Joomla 管理后台，前往 `System > Install > Extensions`。
3. 在 `Upload Package File` 标签页中，拖入 ZIP 文件。

安装程序会检查 Joomla 和 PHP 版本，安装安装包的所有组件，并启用插件。确认消息中包含指向插件设置的链接。

## 更新

该安装包会注册 FastComments 更新服务器。新版本会显示在 `System > Update > Extensions` 下，并像其他 Joomla 更新一样进行安装。设置会在更新过程中保留。

<sup>注意！</sup> 该扩展仅依赖 Joomla 核心。无需安装其他扩展或库。