#### 更新

该插件通过替换仓库中的插件目录来更新。在一个新分支中：

[inline-code-attrs-start title = '更新 FastComments 插件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

像首次安装一样推送分支并创建拉取请求。部署后，插件会在第一次 WordPress 请求时检测到新版本，并在需要时更新其数据库表。与 FastComments 的连接以及插件设置都会保留。

VIP Dashboard 的 `Plugins` 面板列出了已部署插件的可用更新（[Codebase Manager](https://docs.wpvip.com/codebase-manager/)）。

#### 移除

停用插件会从 WordPress 数据库中移除连接令牌，并取消同步事件的计划。此代码仅在插件于 `Plugins` 页面上被停用时运行。从 `plugin-loader.php` 中删除该行不会运行它，令牌和计划事件仍会保留在数据库中。

要移除一个通过代码激活的插件：

1. 从 `/client-mu-plugins/plugin-loader.php` 中删除 `wpcom_vip_load_plugin()` 行并部署。保留 `plugins/fastcomments` 目录。
2. 在 `Plugins` 页面上，如果插件处于未激活状态，请点击 FastComments 下方的 `Activate`，然后点击 `Deactivate`。
3. 从仓库中删除 `plugins/fastcomments` 目录并部署。

已同步到 WordPress 的评论仍保留在 WordPress 数据库中，主题的评论区会重新显示。您 FastComments 账户中的评论不会被删除。若要先将最近的评论复制到 WordPress，请在移除插件之前运行 `Manually Sync`。