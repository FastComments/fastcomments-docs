在 WordPress VIP 上，插件无法通过 WordPress 后台进行安装、更新或删除。插件是通过将其文件提交到应用程序的 wpcomvip GitHub 仓库的 `/plugins` 目录来添加的（[添加插件](https://docs.wpvip.com/plugins/installing-plugins/)）。WordPress VIP 要求每个插件使用单独的 pull request。

每个环境都从仓库的一个分支进行部署。该分支显示在 VIP Dashboard 中所选环境的 `Code > Repository Management` 下。在以下命令中，将 `<repository>` 替换为仓库名称，将 `<non-production-branch>` 替换为部署到非生产环境的分支：

[inline-code-attrs-start title = '添加 FastComments 插件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

该压缩包是来自 [wordpress.org](https://wordpress.org/plugins/fastcomments/) 的当前版本。它解压到 `plugins/fastcomments`，插件的主文件是 `plugins/fastcomments/fastcomments-wordpress-plugin.php`。

从 `add/fastcomments` 分支向非生产分支发起一个 pull request。合并后，代码将部署到该环境。测试完成后，再从 `add/fastcomments` 分支向部署到生产环境的分支发起第二个 pull request。

这些步骤适用于使用 Default Deployment 的环境。使用 Custom Deployment 的环境从另一个仓库部署代码。在这种情况下，请将插件添加到该仓库的 `/plugins` 目录中。

#### 文件系统

WordPress VIP 上的应用程序容器是只读的，向本地文件系统写入文件的插件如果不做修改就无法工作（[插件不兼容性](https://docs.wpvip.com/plugins/incompatibilities/)）。FastComments 插件不会写入文件。它将设置存储为 WordPress options，并将同步状态存储在两个数据库表 `fastcomments_comment_ids` 和 `fastcomments_event_ids` 中，并使用站点的表前缀。

#### 出站请求

插件与 FastComments 之间的所有通信都是通过 WordPress HTTP API 从 WordPress 服务器向 `fastcomments.com`（欧盟账户为 `eu.fastcomments.com`）发起的出站 HTTPS 请求。FastComments 不会向站点发起入站连接。

插件在设置过程中、同步运行时、管理员使用插件的同步和 SSO 设置时，以及在启用 SSO 的情况下创建或修改 WordPress 用户时，会发送这些请求。在渲染文章时，它不会向 FastComments 发送请求。评论由访问者的浏览器加载。