将代码粘贴到 Custom Code 块后，点击 Softr Studio 中的 `Preview` 查看结果。

新建的 Classic 应用首先发布到 Staging 环境，使用一个只有您能看到的随机子域名。在 Studio 顶栏的 `Publish` 弹窗中将其发布到 Live 环境，即可让访客访问。在 Custom Code 块中修改代码后需要重新发布。

在静态页面上，评论线程由页面 URL 标识。在 Staging 子域名上发布的评论与在 Live 域名上发布的评论属于不同的线程。

在条目详情页面上，线程由记录 ID 标识。在 Staging 中某条记录上发布的评论也会出现在 Live 环境中的该记录上。